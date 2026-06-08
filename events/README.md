> [!IMPORTANT]
> **SAP SIEM Responsebook — Test- / Entwurfsdokument**
> **Version 0.9** · **Stand: 08.06.2026** · **Autor: Holger Stumm, log(2)**
>
> Dieses Dokument ist ein **Test- bzw. Entwurfsdokument** und dient als **Diskussionsbeitrag
> für den DSAG-Arbeitskreis SIEM**. Alle Inhalte sind vorläufig, nicht final und können sich
> im Zuge der Community-Diskussion ändern.
> Lizenz: CC BY-SA 4.0.

# Ereignisse (Events)

Jedes Ereignis liegt in einem eigenen Verzeichnis mit drei Dateien:

- `README.md` – das Runbook (Beschreibung, Indikatoren, Fehlalarm-Hinweise, SOC-Reaktion, Compliance, Referenzen)
- `mitre-attack-mapping.md` – explizite Zuordnung auf MITRE ATT&CK
- `cvss-template.md` – leeres CVSS-3.1-Full-Vector-Template (von der Community auszufüllen)

| # | Ereignis | Kritikalität | Verzeichnis |
| --- | --- | --- | --- |
| 01 | Kritischer Lesezugriff auf SAP-Tabelle | Mittel bis Hoch | [`event-01-kritischer-tabellen-lesezugriff/`](event-01-kritischer-tabellen-lesezugriff/) |
| 02 | Generischer Tabellenzugriff – Aktivität 02 / 03 | Mittel bis Hoch | [`event-02-generischer-tabellenzugriff/`](event-02-generischer-tabellenzugriff/) |
| 03 | Zuweisung der Berechtigung SAP\_ALL an einen Benutzer | Hoch bis Kritisch | [`event-03-sap-all-zuweisung/`](event-03-sap-all-zuweisung/) |
| 04 | Zuweisung kritischer SAP-Rollen an ein Benutzerkonto | Hoch bis Kritisch | [`event-04-kritische-rollen-zuweisung/`](event-04-kritische-rollen-zuweisung/) |

Siehe auch die Sprungseite in
[`../00-grundlagen/02-uebersicht-ereignisse.md`](../00-grundlagen/02-uebersicht-ereignisse.md)
und das [SIEM-Produkt-Mapping](../siem-produkt-mapping/).
