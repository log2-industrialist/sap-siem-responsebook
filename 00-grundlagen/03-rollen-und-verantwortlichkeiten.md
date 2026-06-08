> [!IMPORTANT]
> **SAP SIEM Responsebook — Test- / Entwurfsdokument**
> **Version 0.9** · **Stand: 08.06.2026** · **Autor: Holger Stumm, log(2)**
>
> Dieses Dokument ist ein **Test- bzw. Entwurfsdokument** und dient als **Diskussionsbeitrag
> für den DSAG-Arbeitskreis SIEM**. Alle Inhalte sind vorläufig, nicht final und können sich
> im Zuge der Community-Diskussion ändern.
> Lizenz: CC BY-SA 4.0.

# 3. Rollen und Verantwortlichkeiten im Security Operations Center (SOC)

| SOC-Ebene | Schwerpunkt | Befugnisse |
| --- | --- | --- |
| **SOC L1** | Überwachung und Triage | Keine Systemänderungen |
| **SOC L2** | Untersuchung & Analyse | Maßnahmen empfehlen |
| **SOC L3** | Reaktion auf Vorfälle und Behebung | Eindämmungsmaßnahmen durchführen |

Dieses Kapitel definiert die Verantwortlichkeiten, erforderlichen Kompetenzen und
erwarteten Maßnahmen für jede **Ebene des Security Operations Center (SOC)**, die an der
Überwachung und Reaktion auf SAP-Sicherheitsereignisse beteiligt ist. Eine klare
Aufgabentrennung zwischen den SOC-Ebenen 1–3 gewährleistet eine effiziente Triage, genaue
Untersuchungen und eine wirksame Eindämmung von Sicherheitsvorfällen.

> Eine klare Rollendefinition ist entscheidend für die Verkürzung der Reaktionszeit und die
> Reduzierung des Audit-Risikos.

> **Hinweis zur Nutzung:** Die Felder *Position / Rolle*, *Funktion bei `<ORGANISATION>`*
> und Kontaktangaben sind organisationsspezifisch auszufüllen. In dieser Vorlage sind sie
> als Platzhalter angelegt.

---

## 3.1 SOC-Ebene 1 (SOC L1) – Überwachung und Triage

**Position / Rolle**

- SOC-Analyst – Stufe 1
- 24/7-Überwachungsanalyst (sofern zutreffend)
- Funktion bei `<ORGANISATION>`: `<noch zu definieren>`
- Kontakt: `<noch zu definieren>`

**Hauptziel**

Überwachung, Validierung und Triage von Sicherheitswarnungen, um sicherzustellen, dass
relevante SAP-Sicherheitsereignisse umgehend identifiziert und eskaliert werden.

**Erforderliche Fähigkeiten**

- Grundlegendes Verständnis von SIEM-Konzepten und der Alarmbearbeitung
- Fähigkeit, SAP-Sicherheitswarnungen zu lesen und zu interpretieren (nicht-technisch)
- Vertrautheit mit:
  - SAP-Benutzer-IDs
  - Systemumgebungen (Produktion vs. Nicht-Produktion)
  - Zeitpunkt, Quelle und grundlegendem Kontext von Warnmeldungen
- Hohe Verfahrensdisziplin
- Fähigkeit, dokumentierte Playbooks und SOPs zu befolgen

> *Fundierte technische SAP-Kenntnisse sind auf dieser Ebene **nicht erforderlich**.*

**Erwartete Maßnahmen**

Von SOC-Level-1-Analysten wird erwartet, dass sie:

- SIEM- und Plattform-Warnmeldungen kontinuierlich überwachen
- die Vollständigkeit von Warnmeldungen prüfen (System, Benutzer, Zeitstempel, Ereignistyp)
- grundlegende Anreicherung durchführen (Umgebung, Wiederholung, Zeitpunkt)
- offensichtliche Fehlalarme anhand der Playbook-Anleitungen identifizieren
- Ergebnisse klar im Ticket-System dokumentieren
- **bestätigte oder unklare Warnmeldungen an SOC Level 2 eskalieren**
- **niemals** Konfigurationsänderungen oder Änderungen an Benutzerzugriffen vornehmen

**Wichtige Ergebnisse**

- Genaue Triage von Warnmeldungen
- Ordnungsgemäße Ticketerstellung und Dokumentation
- Rechtzeitige Eskalation gemäß SLA

---

## 3.2 SOC-Ebene 2 (SOC L2) – Untersuchung und Analyse

**Position / Rolle**

- SOC-Analyst – Level 2
- Sicherheitsanalyst / Incident-Analyst
- Funktion bei `<ORGANISATION>`: `<noch zu definieren>`

**Hauptziel**

Untersuchung von SAP-Sicherheitsereignissen, Ermittlung der Auswirkungen und der Absicht
sowie Entscheidung, ob Eindämmungsmaßnahmen oder eine Reaktion auf den Vorfall erforderlich
sind.

**Erforderliche Fähigkeiten**

- Fundierte Kenntnisse in:
  - SAP-Sicherheitskonzepten (Benutzer, Rollen, Berechtigungen)
  - häufigen SAP-Angriffs- und Missbrauchsszenarien
- Fähigkeit, mehrere Ereignisse über Zeiträume und Systeme hinweg zu korrelieren
- Erfahrung im Umgang mit:
  - SIEM-Untersuchungen
  - Analyse des Benutzerverhaltens
- Ausgeprägte analytische und kommunikative Fähigkeiten
- Fähigkeit, SAP-Basis-, SAP-Sicherheits- oder IAM-Teams einzubinden

**Erwartete Aufgaben**

Von SOC-Level-2-Analysten wird erwartet, dass sie:

- detaillierte Untersuchungen eskalierter Warnmeldungen durchführen
- SAP-Ereignisse mit anderen Sicherheitsdatenquellen abgleichen
- die geschäftliche Rechtfertigung für verdächtige Aktivitäten validieren
- Risiko, Umfang und potenzielle geschäftliche Auswirkungen bewerten
- Maßnahmen zur Eindämmung oder Eskalation an SOC Level 3 empfehlen
- Tickets mit Untersuchungsergebnissen und Schlussfolgerungen aktualisieren

> SOC Level 2 führt in der Regel **keine** direkten Eindämmungsmaßnahmen durch, es sei denn,
> dies wurde ausdrücklich genehmigt.

**Wichtige Ergebnisse**

- Zusammenfassung der Untersuchung und Risikobewertung
- Klare Empfehlung (schließen, überwachen oder eskalieren)
- Kommunikation und Koordination mit den Beteiligten

---

## 3.3 SOC-Ebene 3 (SOC L3) – Reaktion auf Vorfälle und Behebung

**Position / Rolle**

- SOC-Analyst – Level 3
- Incident Responder
- SAP-Sicherheits-/IAM-/Basis-Spezialist (falls zutreffend)
- Funktion bei `<ORGANISATION>`: `<noch zu definieren>`

**Hauptziel**

Eindämmung, Behebung und Wiederherstellung nach bestätigten Sicherheitsvorfällen unter
Gewährleistung der Systemintegrität und der Einhaltung gesetzlicher Vorschriften.

**Erforderliche Fähigkeiten**

- Fundierte technische Fachkenntnisse in:
  - SAP-Sicherheits- und Berechtigungskonzepten
  - Verfahren zur Reaktion auf Vorfälle
- Fundierte Kenntnisse in:
  - geschäftlichen Auswirkungen und Risikomanagement
  - Compliance- und Audit-Anforderungen
- Erfahrung mit:
  - Entzug von Benutzerzugriffen
  - Einschränkung von Berechtigungen
  - Beweissicherung und Forensik
- Fähigkeit, Maßnahmen zur Reaktion auf Vorfälle zu leiten und Entscheidungen zu treffen

**Erwartete Maßnahmen**

Von SOC-Level-3-Analysten wird erwartet, dass sie:

- Eindämmungsmaßnahmen durchführen (z. B. Benutzersperre, Entzug von Rollen)
- Sicherheitskontrollen wieder aktivieren oder wiederherstellen, falls diese deaktiviert wurden
- formelle Incident-Response-Prozesse einleiten und verwalten
- Protokolle und Beweismittel für Audits oder forensische Untersuchungen aufbewahren
- sich mit SAP, Rechtsabteilung, Compliance und Geschäftsleitung abstimmen
- Maßnahmen zur Behebung und Wiederherstellung vorantreiben
- Nachbetrachtungen leiten und Lehren aus dem Vorfall erarbeiten

**Wichtige Ergebnisse**

- Eindämmung und Lösung von Vorfällen
- Ursachenanalyse
- Empfehlungen zur Behebung und Verbesserung
- Abschließender Vorfallbericht
