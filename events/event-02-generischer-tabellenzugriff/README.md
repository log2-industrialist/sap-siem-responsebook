> [!IMPORTANT]
> **SAP SIEM Responsebook — Test- / Entwurfsdokument**
> **Version 0.9** · **Stand: 08.06.2026** · **Autor: Holger Stumm, log(2)**
>
> Dieses Dokument ist ein **Test- bzw. Entwurfsdokument** und dient als **Diskussionsbeitrag
> für den DSAG-Arbeitskreis SIEM**. Alle Inhalte sind vorläufig, nicht final und können sich
> im Zuge der Community-Diskussion ändern.
> Lizenz: CC BY-SA 4.0.

# Ereignis 02 – Generischer Tabellenzugriff – Aktivität 02 / 03

| Feld | Wert |
| --- | --- |
| **Schweregrad** | Mittel (Hoch, wenn kritische Tabellen oder Produktionssysteme betroffen sind) |
| **Bedrohungskategorie** | Zugriff auf sensible Daten / unbefugte Datenänderung / Missbrauch von Berechtigungen |
| **Betroffene Umgebung** | SAP-Systeme (Produktion, Vorproduktion) |
| **Erkennungsplattform** | SAP-Sicherheitsplattform / SIEM (siehe [Produkt-Mapping](../../siem-produkt-mapping/)) |

**Zusatzartefakte:** [MITRE-ATT&CK-Mapping](mitre-attack-mapping.md) · [CVSS-Template](cvss-template.md)

## Ereignisbeschreibung

Dieses Ereignis erkennt **generische Tabellenzugriffsaufrufe** in SAP, bei denen ein
Benutzer versucht, Datenbanktabellen mithilfe der Berechtigungsaktivitäten **03 (Anzeigen)**
oder **02 (Ändern)** zu lesen oder zu modifizieren.

## Relevante SAP-Objekte

SAP-Berechtigungsobjekte steuern den Zugriff auf Datenbanktabellen. Am häufigsten betroffen
sind **`S_TABU_DIS`** und **`S_TABU_NAM`**, die den Zugriff auf Tabelleninhalte regeln.

Aktivitätscodes:

| Aktivität | Bedeutung |
| --- | --- |
| `03` | Daten anzeigen / lesen |
| `02` | Daten ändern / modifizieren |

Kontextabhängige Kritikalität nach Umgebung:

| Umgebung | Kritikalität |
| --- | --- |
| Produktion | Kritisch |
| Q/A | Mittel |
| DEV | Niedrig |

Solche Aktivitäten können stattfinden über:

- `SE16` / `SE16N` – Datenbrowser
- `SM30` – Tabellenpflege
- `SE11` – Data Dictionary
- benutzerdefinierte Berichte oder Programme, die auf Tabellen zugreifen

Die Überwachung hilft, Folgendes zu erkennen:

- unbefugten Zugriff auf sensible SAP-Tabellen
- direkte Änderung von Konfigurations- oder Geschäftsdaten
- Versuche, Anwendungskontrollen zu umgehen
- Missbrauch von Berechtigungen oder Erkundungsaktivitäten

Sowohl **erfolgreiche** (Autorisierung erteilt) als auch **fehlgeschlagene** (Autorisierung
verweigert) Versuche sind relevant:

- **Erfolgreich:** weist auf tatsächlichen Datenzugriff oder -änderung hin
- **Abgelehnt:** kann auf Sondierungsversuche oder unzureichende Berechtigungen hinweisen

## Typische Indikatoren

- Zugriff auf sensible oder sicherheitsrelevante Tabellen, z. B.:
  - `USR02` – Benutzeranmeldedaten
  - `AGR_USERS` – Rollenzuweisungen
  - `AGR_1251` – Berechtigungsobjekte
  - `T000` – Mandantenkonfiguration
  - Finanztabellen (`BKPF`, `BSEG`)
- wiederholte abgelehnte Autorisierungsversuche
- Versuche, Tabellen mit **Aktivität 02** zu ändern
- Zugriff durch Nicht-Basis- oder Nicht-Sicherheitsbenutzer
- hochfrequente Tabellenabfragen
- Zugriffe außerhalb der normalen Betriebszeiten

## Hinweise zu Fehlalarmen

Legitime Szenarien können sein:

- autorisierte SAP-Basis-Administrationsaktivitäten
- genehmigte Konfigurationspflege
- Audit- oder Compliance-Prüfungen
- Finanz- oder Berichtsverfahren mit Zugriff auf Finanztabellen
- geplante Systemjobs oder automatisierte Programme

Ereignisse mit verweigerter Autorisierung können auch im Normalbetrieb auftreten, wenn:

- Benutzer auf Tabellen außerhalb ihres Berechtigungsbereichs zugreifen
- Anwendungen interne Berechtigungsprüfungen durchführen

**Überprüfungsfragen:**

- Ist die aufgerufene Tabelle als kritisch oder sensibel eingestuft?
- Ist der Benutzer berechtigt, Aktivität 02 oder 03 für die Tabelle auszuführen?
- Entspricht die Aktivität der Rolle des Benutzers?
- Gibt es einen zugehörigen Änderungsantrag, eine Auditaufgabe oder ein Ticket?
- Gab es innerhalb kurzer Zeit mehrere abgelehnte Versuche?

> Erscheint eine Aktivität **ungewöhnlich** oder betrifft sie **sensible Tabellen**, ist der
> Fall zur Untersuchung weiterzuleiten.

## SOC-Reaktionsmaßnahmen

### SOC Level 1 – Triage

- Details der Plattform-Warnmeldung überprüfen, identifizieren:
  - SAP-System und Mandant
  - Benutzer-ID
  - aufgerufene Tabelle
  - Aktivitätstyp (02 oder 03)
  - Autorisierungsergebnis (Erlaubt / Verweigert)
- feststellen, ob die Tabelle kritisch oder sicherheitsrelevant ist
- prüfen, ob der Benutzer zu SAP Basis, SAP Security oder Funktionssupport-Teams gehört
- SIEM nach entsprechenden Alerts desselben Benutzers durchsuchen
- an Level 2 eskalieren, wenn:
  - auf sensible Tabellen zugegriffen wurde
  - Änderungsaktivitäten stattfanden (Aktivität 02)
  - mehrere abgelehnte Versuche erkannt wurden

### SOC Level 2 – Untersuchung

- dem Benutzer zugewiesene Rollen und Berechtigungen überprüfen
- SAP-Protokolle und Aktivitätsaufzeichnungen prüfen:
  - Sicherheits-Audit-Protokoll (`SM20`)
  - Tabellenänderungsprotokolle (`SCU3`)
  - Benutzeraktivitätsberichte (`SUIM`)
- identifizieren:
  - ob Daten tatsächlich geändert wurden (Aktivität 02)
  - ob auf sensible Daten zugegriffen oder diese exportiert wurden
- prüfen, ob die Aktivität in Verbindung stand mit:
  - Change-Management-Anfragen
  - Aufgaben zur Behebung von Vorfällen
  - Wartungs- oder Supportaktivitäten
- weitere Aktivitäten des Benutzers im gleichen Zeitraum prüfen

### SOC Level 3 – Eindämmung und Behebung

Wenn verdächtige oder unbefugte Aktivitäten bestätigt werden:

- Benutzerkonto vorübergehend einschränken oder sperren
- unnötige Zugriffsrechte auf Tabellen entfernen
- an Tabellen vorgenommene Änderungen identifizieren und überprüfen
- geänderte Daten bei Bedarf wiederherstellen
- Protokolle und Beweismittel für die forensische Analyse aufbewahren
- Koordination mit SAP Security, SAP Basis, CSRM

## Eskalation und Kommunikation

Eskalation erforderlich, wenn:

- sensible Tabellen geändert oder aufgerufen wurden
- die Aktivität in **Produktionssystemen** auftritt
- wiederholte Autorisierungsfehler auf Erkundung hindeuten

Benachrichtigung (falls erforderlich): SAP-Basis-Team, SAP-Sicherheitsteam, SOC-Manager, CSRM

**Maßnahmen:**

- Ticket für einen Sicherheitsvorfall eröffnen, wenn die Aktivität nicht autorisiert ist
- Schweregrad erhöhen, wenn Verdacht auf Datenänderung oder -offenlegung besteht

## Behebung und Wiederherstellung

- Prinzip der geringsten Berechtigungen überprüfen und durchsetzen
- direkten Zugriff auf kritische Tabellen einschränken
- Überwachung von Tabellenzugriffsaktivitäten verstärken
- historische Tabellenzugriffsmuster überprüfen
- bei Bedarf zusätzliche Protokollierung für sensible Tabellen implementieren
- Analyse nach dem Vorfall durchführen

## Compliance-Zuordnung

| Rahmenwerk | Bezug |
| --- | --- |
| **SOX** | Schutz von Finanzdaten und Integrität von Finanzsystemen |
| **ISO/IEC 27001** | A.9 – Zugriffskontrolle · A.12 – Protokollierung und Überwachung · A.14 – Systemsicherheit |
| **NIST 800-53** | AC-6 – Prinzip der geringsten Berechtigungen · AU-6 – Auditprüfung · SI-4 – Systemüberwachung |
| **COBIT** | DSS05 – Verwaltung von Sicherheitsdiensten |

**Interne Richtlinien:** SAP-Richtlinie zur Zugriffskontrolle · SAP-Datenschutzrichtlinie ·
SAP-Richtlinie für Änderungsmanagement und Produktionssteuerung · Richtlinie zur
Aufgabentrennung (SoD)

## Referenzen

- Dokumentation zum SAP-Sicherheitsprotokoll (`SM20`)
- Dokumentation zur SAP-Tabellenprotokollierung (`SCU3`)
- Dokumentation zu SAP-Berechtigungsobjekten (`S_TABU_DIS`, `S_TABU_NAM`)
- Dokumentation der SAP-Sicherheitsplattform zur SAP-Überwachung
- SAP-Leitfaden für Sicherheits-Best-Practices
