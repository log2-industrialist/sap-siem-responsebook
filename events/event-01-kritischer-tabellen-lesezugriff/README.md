> [!IMPORTANT]
> **SAP SIEM Responsebook — Test- / Entwurfsdokument**
> **Version 0.9** · **Stand: 08.06.2026** · **Autor: Holger Stumm, log(2)**
>
> Dieses Dokument ist ein **Test- bzw. Entwurfsdokument** und dient als **Diskussionsbeitrag
> für den DSAG-Arbeitskreis SIEM**. Alle Inhalte sind vorläufig, nicht final und können sich
> im Zuge der Community-Diskussion ändern.
> Lizenz: CC BY-SA 4.0.

# Ereignis 01 – Kritischer Lesezugriff auf SAP-Tabelle

> *SAP Critical Table Read*

| Feld | Wert |
| --- | --- |
| **Schweregrad** | Hoch (Mittel, wenn der Benutzer autorisiert ist und die Aktivität im erwarteten Betriebsumfang liegt) |
| **Bedrohungskategorie** | Zugriff auf sensible Daten / privilegierte Aktivität / potenzielle Datenexfiltration |
| **Betroffene Umgebung** | SAP-Systeme (Produktion, Vorproduktion) |
| **Erkennungsplattform** | SAP-Sicherheitsplattform / SIEM (siehe [Produkt-Mapping](../../siem-produkt-mapping/)) |

**Zusatzartefakte:** [MITRE-ATT&CK-Mapping](mitre-attack-mapping.md) · [CVSS-Template](cvss-template.md)

## Ereignisbeschreibung

Es wird eine Warnmeldung generiert, wenn ein Benutzer Daten aus kritischen oder sensiblen
SAP-Tabellen liest oder extrahiert, die Sicherheits-, Finanz- oder
Systemkonfigurationsdaten enthalten.

Beispiele für Zugriffswege:

- Tabellenbrowser
- direkter Datenbankzugriff
- benutzerdefinierte Berichte
- Dienstprogramme zur Datenextraktion

Dieses Ereignis kann hinweisen auf:

- unbefugten Zugriff auf sensible Geschäftsdaten
- Missbrauch von Berechtigungen
- versuchte Erkundung oder Datenexfiltration
- Zugriff auf Informationen zur Sicherheitskonfiguration

## Relevante SAP-Objekte

Kontextabhängige Kritikalität nach Umgebung:

| Umgebung | Kritikalität |
| --- | --- |
| Produktion | Kritisch |
| Q/A | Mittel |
| DEV | Niedrig |

**Kritische SAP-Tabellen (Beispiele):**

| Tabelle | Inhalt |
| --- | --- |
| `USR02` | Benutzeranmeldedaten und Passwort-Hashes |
| `AGR_USERS` | Rollenzuweisungen |
| `AGR_1251` | Berechtigungsobjekte innerhalb von Rollen |
| `T000` | Mandantenkonfiguration |
| `BKPF` / `BSEG` | Finanzbuchhaltungsbelege |

> Die organisationsspezifische Definition kritischer Tabellen ist zu verlinken/pflegen.

**Transaktionscodes für den Tabellenzugriff (Beispiele):**

- `SE16` / `SE16N` – Datenbrowser
- `SE11` – Data Dictionary
- `SA38` / `SE38` – Reportausführung

## Typische Indikatoren

- Tabellenleseaktivitäten, die sensible Sicherheits- oder Finanztabellen betreffen
- Extraktion großer Datenmengen
- Zugriff außerhalb der normalen Betriebszeiten
- Zugriff durch Nicht-SAP-Basis-Benutzer oder nicht autorisierte Benutzer
- wiederholte Versuche, auf Tabellen zuzugreifen

## Hinweise zu Fehlalarmen

Legitime Szenarien können sein:

- autorisierte Fehlerbehebung durch SAP-Basis
- genehmigte Audit- oder Compliance-Prüfungen
- Datenanalyse des Finanzteams an Finanztabellen
- Sicherheitsuntersuchungen durch SAP-Sicherheitsadministratoren
- geplante Datenabgleichs- oder Berichtsjobs

**Überprüfungsfragen:**

- Ist der Benutzer zum Zugriff auf die jeweilige Tabelle berechtigt?
- Gibt es ein genehmigtes Änderungs-, Audit- oder Untersuchungs-Ticket?
- Entspricht die Aktivität der üblichen Aufgabenstellung des Benutzers?
- Wurde die Aktivität während der normalen Geschäftszeiten durchgeführt?
- War das Volumen der abgerufenen Daten angemessen?

> Erscheint der Zugriff **ungewöhnlich oder übermäßig**, ist er als potenzieller
> Sicherheitsvorfall zu behandeln.

## SOC-Reaktionsmaßnahmen

### SOC Level 1 – Triage

- Details der Plattform-Warnmeldung überprüfen, identifizieren:
  - SAP-System
  - Benutzer-ID
  - aufgerufene Tabelle
  - verwendete Transaktion
  - Zeitstempel
- prüfen, ob die Tabelle als kritisch oder sensibel eingestuft ist
- prüfen, ob der Benutzer zu SAP Basis, SAP Security, Finanzen oder Audit-Team gehört
- im SIEM nach entsprechenden Warnmeldungen suchen; prüfen auf:
  - mehrfaches Lesen von Tabellen
  - Datenexportaktivitäten
  - Änderungen an Berechtigungen
- an Level 2 eskalieren, wenn die Aktivität verdächtig oder ungeklärt ist

### SOC Level 2 – Untersuchung

- Benutzerrolle und Berechtigung überprüfen:
  - zugewiesene SAP-Rollen
  - aktuelle Änderungen der Berechtigungen
  - sonstige Systemaktivitäten des Benutzers
- prüfen: Change-Management-Tickets, Audit-Anfragen, Incident-Tickets
- feststellen, ob auf große Datenmengen zugegriffen oder sensible Daten exportiert wurden
- weitere SAP-Protokolle prüfen:
  - Sicherheits-Audit-Protokoll (`SM20`)
  - Tabellenprotokollierung (`SCU3`)
  - Auslastungsstatistik (`ST03N`)
- Aktivität mit anderen verdächtigen Ereignissen korrelieren

### SOC Level 3 – Eindämmung und Behebung

Wenn eine unbefugte Aktivität bestätigt wird:

- Benutzerkonto vorübergehend sperren oder beschränken
- übermäßige oder unnötige Berechtigungen entfernen
- feststellen, ob sensible Daten extrahiert wurden
- Protokolle und Beweismittel für die forensische Analyse sichern
- Koordination mit SAP Security, SAP Basis, CSRM
- potenzielle Auswirkungen einer Datenverletzung bewerten

## Eskalation und Kommunikation

- Sofortige Eskalation für **Produktionssysteme** erforderlich
- Benachrichtigung (falls erforderlich): SAP-Basis-Team, SAP-Sicherheitsteam, SOC-Manager, CSRM

**Maßnahmen:**

- Ticket für einen Sicherheitsvorfall eröffnen, wenn die Aktivität nicht genehmigt ist
- Schweregrad erhöhen, wenn der Verdacht auf Offenlegung sensibler Daten besteht
- Untersuchungsergebnisse im Vorfallprotokoll dokumentieren

## Behebung und Wiederherstellung

- unbefugte Zugriffsrechte entfernen
- rollenbasierte Zugriffskontrolle (RBAC) überprüfen und stärken
- Überwachung des Tabellenzugriffs implementieren oder verbessern
- Prinzip der geringsten Berechtigungen durchsetzen
- andere kritische Tabellen auf ähnliche Aktivitäten überprüfen
- bei Datenpanne: Verfahren zur Reaktion auf Datenschutzverletzungen befolgen,
  ggf. Compliance-Teams benachrichtigen
- Nachbetrachtung des Vorfalls durchführen

## Compliance-Zuordnung

| Rahmenwerk | Bezug |
| --- | --- |
| **SOX** | Schutz von Finanzdaten und Zugriffskontrolle über Finanzsysteme |
| **ISO/IEC 27001** | A.9 – Zugriffskontrolle · A.12 – Protokollierung und Überwachung · A.13 – Informationsübertragung |
| **NIST 800-53** | AC-6 – Prinzip der geringsten Berechtigungen · AU-6 – Auditprüfung · SI-4 – Systemüberwachung |
| **DSGVO** | Schutz personenbezogener und sensibler Daten |

**Interne Richtlinien:** SAP-Richtlinie zur Zugriffskontrolle · SAP-Richtlinie zur
Sicherheitsüberwachung · Richtlinie zum Datenschutz und zur Privatsphäre · SAP-Richtlinie
zum Änderungsmanagement und zur Produktionskontrolle

## Referenzen

- Dokumentation zum SAP-Sicherheitsprotokoll (`SM20`)
- Konfiguration der SAP-Tabellenprotokollierung (`SCU3`)
- Dokumentation der SAP-Sicherheitsplattform zur SAP-Überwachung
- SAP-Berechtigungskonzept und Rollenverwaltung
- SAP-Leitfaden für Sicherheits-Best-Practices
