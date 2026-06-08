> [!IMPORTANT]
> **SAP SIEM Responsebook — Test- / Entwurfsdokument**
> **Version 0.9** · **Stand: 08.06.2026** · **Autor: Holger Stumm, log(2)**
>
> Dieses Dokument ist ein **Test- bzw. Entwurfsdokument** und dient als **Diskussionsbeitrag
> für den DSAG-Arbeitskreis SIEM**. Alle Inhalte sind vorläufig, nicht final und können sich
> im Zuge der Community-Diskussion ändern.
> Lizenz: CC BY-SA 4.0.

# Ereignis 03 – Zuweisung der Berechtigung SAP_ALL an einen Benutzer

| Feld | Wert |
| --- | --- |
| **Schweregrad** | Hoch (kritisch, wenn in der Produktion) |
| **Bedrohungskategorie** | Rechteausweitung / unbefugter Zugriff / Verstoß gegen das Änderungsmanagement |
| **Betroffene Umgebung** | SAP-Systeme (Produktion, Vorproduktion) |
| **Erkennungsplattform** | SAP-Sicherheitsplattform / SIEM (siehe [Produkt-Mapping](../../siem-produkt-mapping/)) |

**Zusatzartefakte:** [MITRE-ATT&CK-Mapping](mitre-attack-mapping.md) · [CVSS-Template](cvss-template.md)

## Ereignisbeschreibung

Dieses Ereignis erkennt, wenn das Profil **`SAP_ALL`** einem Benutzerkonto innerhalb eines
SAP-Systems zugewiesen wird.

Das Berechtigungsprofil `SAP_ALL` gewährt **uneingeschränkten Zugriff auf alle
SAP-Transaktionen, Tabellen und Verwaltungsfunktionen** und ermöglicht damit die
vollständige Kontrolle über das System.

Die Zuweisung von `SAP_ALL` erhöht das Risiko erheblich für:

- unbefugte Änderungen an der Systemkonfiguration
- Missbrauch von Berechtigungen oder Insider-Bedrohungen
- Datenmanipulation oder Datenexfiltration
- Umgehung von Kontrollen zur Aufgabentrennung (SoD)
- Verstöße gegen Audit- und Compliance-Vorgaben

In sicheren SAP-Umgebungen sollte `SAP_ALL` **nur vorübergehend**, im Rahmen strenger
Genehmigungsverfahren und in der Regel nur an SAP-Basis- oder Sicherheitsadministratoren für
Notfall- oder Wartungszwecke vergeben werden. Jede Zuweisung – insbesondere in
**Produktionssystemen** – muss sorgfältig überwacht und validiert werden.

Auslösend ist:

- Zuweisung des Berechtigungsprofils `SAP_ALL` zu einem Benutzerkonto, **oder**
- Rollenzuweisung, die das Profil `SAP_ALL` enthält

## Relevante SAP-Objekte

Kontextabhängige Kritikalität nach Umgebung:

| Umgebung | Kritikalität |
| --- | --- |
| Produktion | Kritisch |
| Q/A | Mittel |
| DEV | Mittel |

- SAP-Profil: **`SAP_ALL`**
- Rollenzuweisungen, die `SAP_ALL` enthalten
- SAP-Benutzer, der die Berechtigung erhält
- SAP-Administrator, der die Änderung vornimmt

## Typische Indikatoren

- `SAP_ALL` ist Nicht-Basis- oder Nicht-Sicherheitsbenutzern zugewiesen
- Zuweisung in Produktivsystemen
- Zuweisung außerhalb genehmigter Wartungs- oder Änderungsfenster
- kein entsprechender Änderungsantrag oder Genehmigungsbeleg
- mehrere Berechtigungsänderungen durch denselben Administrator

## Hinweise zu Fehlalarmen

Legitime Szenarien können sein:

- vorübergehende Zuweisung zur Fehlerbehebung in SAP Basis
- Notfallzugriffsverfahren (Firefighter-Zugriff)
- genehmigte Systemwartung oder -upgrades
- autorisierte Sicherheits- oder Audit-Untersuchungen

> In ausgereiften SAP-Umgebungen sollte eine direkte `SAP_ALL`-Zuweisung selten vorkommen;
> Notfallzugriff wird normalerweise über kontrollierte Tools (z. B. Firefighter-Zugriff)
> verwaltet.

**Überprüfungsfragen:**

- Gibt es einen genehmigten Änderungsantrag oder ein Incident-Ticket?
- Gehört der Benutzer zum SAP-Basis- oder SAP-Sicherheitsteam?
- Wurde der Zugriff vorübergehend gewährt und dokumentiert?
- Gibt es einen festgelegten Ablauf- oder Entfernungsplan?
- Fällt die Aktivität in ein genehmigtes Wartungsfenster?

> Kann die Genehmigung nicht überprüft werden, ist die Warnmeldung als potenzieller
> Sicherheitsvorfall zu behandeln.

## SOC-Reaktionsmaßnahmen

### SOC Level 1 – Triage

- Details der Plattform-Warnmeldung überprüfen:
  - SAP-System und -Umgebung
  - Benutzer mit der Berechtigung `SAP_ALL`
  - Administrator, der die Zuweisung vornimmt
  - Zeitstempel der Änderung
- prüfen, ob der Benutzer zu SAP-Basis-Team, SAP-Sicherheitsteam oder Systemadministrationsgruppe gehört
- SIEM nach entsprechenden Ereignissen durchsuchen:
  - Rollenzuweisungen
  - Benutzeranlage
  - Debug-Zugriff
  - Lesen sensibler Tabellen
- prüfen, ob ein Änderungsantrag oder ein Vorfallsticket vorliegt
- an Level 2 eskalieren, wenn die Begründung unklar ist

### SOC Level 2 – Untersuchung

- Rolle und Zuständigkeiten des Benutzers überprüfen
- SAP-Protokolle und Rollenzuweisungen prüfen:
  - Change-Management-Aufzeichnungen
  - Wartungsaktivitäten
  - Störungs- oder Notfalltickets
- feststellen, ob:
  - die Berechtigungszuweisung vorübergehend oder dauerhaft war
  - das Konto nach Erhalt von `SAP_ALL` verdächtige Aktivitäten durchgeführt hat
- weitere SAP-Protokolle prüfen:
  - Sicherheits-Audit-Protokoll (`SM20`)
  - Benutzeränderungsprotokolle (`SUIM` / Änderungsbelege)
  - Verlauf der Rollenzuweisungen
  - Auslastungsstatistik (`ST03N`)
- mögliche Konflikte bei der Aufgabentrennung (SoD) bewerten

### SOC Level 3 – Eindämmung und Behebung

Wenn ein unbefugter Zugriff bestätigt wird:

- die Berechtigung `SAP_ALL` unverzüglich entfernen
- Benutzerkonto bei Bedarf vorübergehend sperren
- alle Aktivitäten überprüfen, die der Benutzer während des privilegierten Zugriffs durchgeführt hat
- potenzielle Auswirkungen identifizieren:
  - unbefugte Konfigurationsänderungen
  - Datenmanipulation oder -extraktion
  - Rollenänderungen
- Protokolle und Beweismittel für die Untersuchung sichern
- Koordination mit SAP Security, SAP Basis, CSRM

## Eskalation und Kommunikation

> **Sofortige Eskalation erforderlich, wenn das Ereignis in der Produktion auftritt.**

Benachrichtigung (obligatorisch): SAP-Basis-Team, SAP-Sicherheitsteam, SOC-Manager, CSRM

**Maßnahmen:**

- Ticket für einen Sicherheitsvorfall eröffnen, wenn die Genehmigung nicht überprüft werden kann
- Schweregrad erhöhen, wenn Missbrauch von Berechtigungen oder unbefugte Aktivität festgestellt wird
- Vorgesetzte der betroffenen Benutzer und zuständige interne Stellen informieren

> **Policy-Hinweis (organisationsspezifisch anzupassen):** Direkte `SAP_ALL`-Zuweisungen
> können organisationsweit untersagt und durch konforme, dokumentierte Verfahren zur
> Zugriffsgewährung ersetzt werden.

## Behebung und Wiederherstellung

- unbefugte `SAP_ALL`-Berechtigungen entfernen
- Zugriffskontrollen nach dem Prinzip der geringsten Berechtigungen überprüfen und durchsetzen
- strengere Verfahren für Privileged Access Management (PAM) implementieren
- Verwendung kontrollierter Notfallzugriffsmechanismen durchsetzen (z. B. Firefighter-Zugriff)
- historische `SAP_ALL`-Zuweisungen in der gesamten Umgebung überprüfen
- Sicherheitsüberprüfung nach dem Vorfall durchführen

## Compliance-Zuordnung

> **Reaktionszeitrahmen (Richtwert):** maximal 24 Stunden.

| Rahmenwerk | Bezug |
| --- | --- |
| **SOX** | Schutz von Finanzsystemen und Aufgabentrennung; wirksame ICFR-Kontrollen |
| **ISO/IEC 27001** | A.9 – Zugriffskontrolle · A.12 – Protokollierung und Überwachung · A.6 – Aufgabentrennung |
| **NIST 800-53** | AC-2 – Kontoverwaltung · AC-6 – Prinzip der geringsten Berechtigungen · AU-6 – Auditprüfung |
| **COBIT** | DSS05 – Verwaltung von Sicherheitsdiensten |

**Interne Richtlinien:** SAP-Richtlinie zur Zugriffskontrolle · SAP-Richtlinie zum
Privileged Access Management · SAP-Richtlinie zum Änderungsmanagement und zur
Produktionskontrolle · Richtlinie zur Aufgabentrennung (SoD)

## Referenzen

- Dokumentation zum SAP-Sicherheitsprotokoll (`SM20`)
- Dokumentation zum SAP-Benutzer- und Berechtigungsmanagement
- Dokumentation der SAP-Sicherheitsplattform zur Zugriffsüberwachung
- SAP-Berechtigungskonzept und Best Practices
- Richtlinien zur SAP-Rollen- und Profilverwaltung
