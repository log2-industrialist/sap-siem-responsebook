> [!IMPORTANT]
> **SAP SIEM Responsebook — Test- / Entwurfsdokument**
> **Version 0.9** · **Stand: 08.06.2026** · **Autor: Holger Stumm, log(2)**
>
> Dieses Dokument ist ein **Test- bzw. Entwurfsdokument** und dient als **Diskussionsbeitrag
> für den DSAG-Arbeitskreis SIEM**. Alle Inhalte sind vorläufig, nicht final und können sich
> im Zuge der Community-Diskussion ändern.
> Lizenz: CC BY-SA 4.0.

# Ereignis 04 – Zuweisung kritischer SAP-Rollen an ein Benutzerkonto

| Feld | Wert |
| --- | --- |
| **Schweregrad** | Hoch (kritisch, wenn in der Produktion) |
| **Bedrohungskategorie** | Rechteausweitung / unbefugter Zugriff / Verstoß gegen das Änderungsmanagement / SoD-Konflikt |
| **Betroffene Umgebung** | SAP-Systeme (Produktion, Vorproduktion) |
| **Erkennungsplattform** | SAP-Sicherheitsplattform / SIEM (siehe [Produkt-Mapping](../../siem-produkt-mapping/)) |

**Zusatzartefakte:** [MITRE-ATT&CK-Mapping](mitre-attack-mapping.md) · [CVSS-Template](cvss-template.md)

## Ereignisbeschreibung

Kritische Rollen gewähren **erweiterte Berechtigungen, administrative Funktionen oder
Zugriff auf sensible Geschäftsdaten**. Sie können Benutzern u. a. ermöglichen:

- Systemadministration
- Benutzer- und Berechtigungsverwaltung
- Bearbeitung von Finanzdaten
- Änderungen an der Systemkonfiguration
- Transport- oder Entwicklungsaktivitäten in der Produktion

Eine unsachgemäße oder unbefugte Zuweisung kritischer Rollen kann führen zu:

- Ausweitung von Berechtigungen
- unbefugten Änderungen an der Systemkonfiguration
- Konflikten bei der Aufgabentrennung (SoD)
- Datenmanipulation oder Betrug
- Umgehung interner Kontrollprozesse

> Solche Zuweisungen sollten ausschließlich über genehmigte Zugriffsverwaltungsprozesse und
> dokumentierte Änderungsanträge erfolgen — insbesondere in Produktionsumgebungen.

## Relevante SAP-Objekte

Kritische SAP-Rollen werden durch Governance-Richtlinien definiert. Beispiele sind Rollen
mit Berechtigungen für:

- Benutzerverwaltung (`SU01`)
- Rollenpflege (`PFCG`)
- Transportmanagement (`SE09` / `STMS`)
- Debugging-Rechte
- Finanztransaktionssteuerung

Weitere relevante Objekte:

- SAP-Benutzer, der die Rolle erhält
- Administrator, der die Rollenzuweisung vornimmt

## Typische Indikatoren

- Zuweisung kritischer Rollen an nicht-administrative Benutzer
- Rollenzuweisung in Produktionssystemen
- Rollenzuweisungen außerhalb der üblichen Änderungsfenster
- Fehlen eines genehmigten Zugriffsantrags oder Tickets
- mehrere kritische Rollen, die innerhalb eines kurzen Zeitraums zugewiesen wurden

## Hinweise zu Fehlalarmen

Legitime Szenarien können sein:

- genehmigte Anträge auf Benutzerbereitstellung
- vorübergehende Rollenzuweisungen für Systemwartung oder Fehlerbehebung
- autorisierte Notfallzugriffsverfahren
- Rollenzuweisungen für neue Administratoren oder Support-Mitarbeiter

> Kritische Rollen sollten jedoch nur nach formellen Zugriffsantrags- und
> Genehmigungsverfahren gewährt werden.

**Überprüfungsfragen:**

Kontextabhängige Kritikalität nach Umgebung:

| Umgebung | Kritikalität |
| --- | --- |
| Produktion | Kritisch |
| Q/A | Mittel |
| DEV | Mittel |

- Gibt es einen genehmigten Zugriffsantrag oder ein Änderungs-Ticket?
- Benötigt der Benutzer die Rolle aufgrund seiner beruflichen Funktion?
- Wurde die Rollenzuweisung von einem autorisierten Administrator vorgenommen?
- Ist die Rollenzuweisung vorübergehend oder dauerhaft?
- Führt die Rolle zu einem Konflikt bei der Aufgabentrennung?

> Kann die Genehmigung nicht überprüft werden, ist das Ereignis als potenzieller
> Sicherheitsvorfall zu behandeln.

## SOC-Reaktionsmaßnahmen

### SOC Level 1 – Triage

- bestätigen:
  - SAP-System und -Umgebung
  - Benutzer, der die Rolle erhält
  - Rollenname und Klassifizierung
  - Administrator, der die Zuweisung vornimmt
  - Zeitstempel der Änderung
- prüfen, ob die Rolle als kritisch oder privilegiert aufgeführt ist
- prüfen, ob der Benutzer zu SAP Basis, SAP Security oder Systemadministrationsteams gehört
- SIEM nach entsprechenden Ereignissen durchsuchen:
  - Erstellung von Benutzerkonten
  - zusätzliche Rollenzuweisungen
  - Zugriff auf sensible Daten
- an Level 2 eskalieren, wenn die Zuweisung unerwartet oder undokumentiert erscheint

### SOC Level 2 – Untersuchung

- prüfen, ob die Rollenzuweisung im Rahmen der Zugriffsverwaltung genehmigt wurde:
  - Change-Management-Aufzeichnungen
  - Genehmigungen von Zugriffsanfragen
  - IAM-Workflows
- SAP-Protokolle analysieren, um festzustellen:
  - ob der Benutzer nach Erhalt der Rolle privilegierte Aktivitäten durchgeführt hat
  - ob zusätzliche Rollen zugewiesen wurden
- potenzielle SoD-Konflikte bewerten
- weitere SAP-Protokolle prüfen, sofern verfügbar:
  - Sicherheits-Audit-Protokoll (`SM20`)
  - Benutzeränderungsprotokolle (`SUIM` / Änderungsbelege)

### SOC Level 3 – Eindämmung und Behebung

Wenn unautorisierte Aktivitäten bestätigt werden:

- die Zuweisung der kritischen Rolle unverzüglich entfernen
- betroffenes Benutzerkonto bei Bedarf vorübergehend sperren
- alle Aktivitäten überprüfen, die der Benutzer nach Erhalt der Rolle durchgeführt hat
- potenzielle Auswirkungen identifizieren:
  - unbefugte Konfigurationsänderungen
  - Datenmanipulation oder -zugriff
  - privilegierte administrative Aktionen
- Protokolle und Beweismittel für die Ermittlungen aufbewahren
- Koordination mit SAP Security, SAP Basis, CSRM

## Eskalation und Kommunikation

Eskalation erforderlich, wenn:

- kritische Rollen in **Produktionssystemen** zugewiesen werden
- die Rollenzuweisung nicht dokumentiert ist
- auf die Zuweisung privilegierte Aktivitäten folgen

Benachrichtigung (falls erforderlich): SAP-Basis-Team, SAP-Sicherheitsteam, SOC-Manager, CSRM

**Maßnahmen:**

- Ticket für einen Sicherheitsvorfall eröffnen, wenn die Zuweisung nicht autorisiert ist
- Schweregrad erhöhen, wenn Missbrauch von Berechtigungen festgestellt wird

## Behebung und Wiederherstellung

- nicht autorisierte Rollenzuweisungen entfernen
- rollenbasierte Zugriffskontrolle (RBAC) überprüfen und durchsetzen
- Analyse der Aufgabentrennung (SoD) durchführen
- Workflows für Zugangsgenehmigung und -bereitstellung stärken
- historische Zuweisungen kritischer Rollen überprüfen
- regelmäßige Prozesse zur Neuzertifizierung von Zugriffsrechten implementieren
- Nachbetrachtung nach dem Vorfall durchführen

## Compliance-Zuordnung

| Rahmenwerk | Bezug |
| --- | --- |
| **SOX** | Aufgabentrennung und Zugriffskontrolle für Finanzsysteme |
| **ISO/IEC 27001** | A.9 – Zugriffskontrolle · A.6 – Aufgabentrennung · A.12 – Protokollierung und Überwachung |
| **NIST 800-53** | AC-2 – Kontoverwaltung · AC-5 – Aufgabentrennung · AC-6 – Prinzip der geringsten Berechtigungen |
| **COBIT** | DSS05 – Verwaltung von Sicherheitsdiensten |

**Interne Richtlinien:** SAP-Richtlinie zur Zugriffskontrolle · SAP-Rollenmanagement-Richtlinie ·
Richtlinie zur Aufgabentrennung (SoD) · SAP-Richtlinie zum Änderungsmanagement und zur
Produktionssteuerung

## Referenzen

- Dokumentation zum SAP-Berechtigungskonzept
- SAP-Handbuch zur Benutzer- und Rollenverwaltung
- Dokumentation zum SAP-Sicherheitsprotokoll (`SM20`)
- Dokumentation der SAP-Sicherheitsplattform zu Access Governance und Monitoring
- SAP-Leitfaden zu Best Practices für die Sicherheit
