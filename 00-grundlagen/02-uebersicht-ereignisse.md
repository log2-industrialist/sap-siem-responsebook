> [!IMPORTANT]
> **SAP SIEM Responsebook — Test- / Entwurfsdokument**
> **Version 0.9** · **Stand: 08.06.2026** · **Autor: Holger Stumm, log(2)**
>
> Dieses Dokument ist ein **Test- bzw. Entwurfsdokument** und dient als **Diskussionsbeitrag
> für den DSAG-Arbeitskreis SIEM**. Alle Inhalte sind vorläufig, nicht final und können sich
> im Zuge der Community-Diskussion ändern.
> Lizenz: CC BY-SA 4.0.

# 2. Übersicht über Ereignisse / Sprungseite

Diese Sprungseite listet alle im Playbook beschriebenen Ereignisse mit ihrer Kritikalität
und verweist auf das jeweilige Runbook-Verzeichnis. In dieser Diskussionsfassung sind die
ersten vier Ereignisse enthalten.

| # | Ereignis-ID / Ereignisname | Kritikalität | Runbook |
| --- | --- | --- | --- |
| 01 | Kritischer Lesezugriff auf SAP-Tabelle *(SAP Critical Table Read)* | Mittel bis Hoch | [→](../events/event-01-kritischer-tabellen-lesezugriff/) |
| 02 | Generischer Tabellenzugriff – Aktivität 02 / 03 | Mittel bis Hoch | [→](../events/event-02-generischer-tabellenzugriff/) |
| 03 | Zuweisung der Berechtigung SAP\_ALL an einen Benutzer | Hoch bis Kritisch | [→](../events/event-03-sap-all-zuweisung/) |
| 04 | Zuweisung kritischer SAP-Rollen an ein Benutzerkonto | Hoch bis Kritisch | [→](../events/event-04-kritische-rollen-zuweisung/) |

> **Hinweis:** Weitere Ereignisse werden von der Community ergänzt. Beim Hinzufügen eines
> Ereignisses bitte diese Tabelle, die Tabelle in [`../events/README.md`](../events/README.md)
> und die Wurzel-`README.md` aktualisieren (siehe [`CONTRIBUTING.md`](../CONTRIBUTING.md)).

## Kritikalitätsstufen

Die Kritikalität eines konkreten Alarms hängt vom Kontext ab — insbesondere von der
betroffenen Umgebung:

| Umgebung | Tendenz |
| --- | --- |
| Produktion (PROD) | Kritisch / Hoch |
| Qualitätssicherung (Q/A) | Mittel |
| Entwicklung (DEV) | Niedrig bis Mittel |

Die endgültige, kontextabhängige Bewertung erfolgt über die je Ereignis hinterlegten
CVSS-Vektoren (siehe `cvss-template.md` im jeweiligen Ereignis-Verzeichnis).
