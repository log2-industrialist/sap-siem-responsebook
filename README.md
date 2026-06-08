> [!IMPORTANT]
> **SAP SIEM Responsebook — Test- / Entwurfsdokument**
> **Version 0.9** · **Stand: 08.06.2026** · **Autor: Holger Stumm, log(2)**
>
> Dieses Dokument ist ein **Test- bzw. Entwurfsdokument** und dient als **Diskussionsbeitrag
> für den DSAG-Arbeitskreis SIEM**. Alle Inhalte sind vorläufig, nicht final und können sich
> im Zuge der Community-Diskussion ändern.
> Lizenz: CC BY-SA 4.0.

# SAP SIEM Responsebook (Open Source / DSAG)

> **Status:** Entwurf / Diskussionsgrundlage – Version 0.9
> **Initiator:** Holger Stumm, log(2) — für die DSAG-Community
> **Lizenz:** [CC BY-SA 4.0](LICENSE) (siehe Hinweis unten)

Ein herstellerneutrales, community-getriebenes **Reaktionshandbuch (Response Playbook)**
für SAP-spezifische Sicherheitsereignisse, die über SIEM- bzw. SAP-native
Sicherheitsplattformen erkannt werden. Ziel ist ein offener, versionierbarer und
nachnutzbarer Standard für SOC-Teams, SAP-Security und SAP-Basis.

Dieses Repository veröffentlicht zur Diskussion die **ersten vier Ereignisse** sowie die
Grundlagenkapitel. Die Community ist eingeladen, weitere Ereignisse beizutragen, die
MITRE-ATT&CK-Zuordnungen zu schärfen und die CVSS-Bewertungen auszufüllen.

## Inhaltsverzeichnis

| Verzeichnis | Inhalt |
| --- | --- |
| [`00-grundlagen/`](00-grundlagen/) | Einleitung, Ereignisübersicht (Sprungseite), Rollen & Verantwortlichkeiten im SOC |
| [`events/`](events/) | Die einzelnen Ereignisse – je Ereignis ein Verzeichnis mit Runbook, MITRE-Mapping und CVSS-Template |
| [`siem-produkt-mapping/`](siem-produkt-mapping/) | Zuordnung der Ereignisse auf SIEM- bzw. SAP-Sicherheitsprodukte (SecurityBridge, Pathlock, SAP ETD u. a.) |

### Die ersten vier Ereignisse

| # | Ereignis | Kritikalität | Verzeichnis |
| --- | --- | --- | --- |
| 01 | Kritischer Lesezugriff auf SAP-Tabelle | Mittel bis Hoch | [`events/event-01-kritischer-tabellen-lesezugriff/`](events/event-01-kritischer-tabellen-lesezugriff/) |
| 02 | Generischer Tabellenzugriff – Aktivität 02 / 03 | Mittel bis Hoch | [`events/event-02-generischer-tabellenzugriff/`](events/event-02-generischer-tabellenzugriff/) |
| 03 | Zuweisung der Berechtigung SAP\_ALL an einen Benutzer | Hoch bis Kritisch | [`events/event-03-sap-all-zuweisung/`](events/event-03-sap-all-zuweisung/) |
| 04 | Zuweisung kritischer SAP-Rollen an ein Benutzerkonto | Hoch bis Kritisch | [`events/event-04-kritische-rollen-zuweisung/`](events/event-04-kritische-rollen-zuweisung/) |

## Aufbau eines Ereignis-Verzeichnisses

Jedes Ereignis folgt derselben Struktur:

```
events/event-NN-<kurzname>/
├── README.md                  # Das eigentliche Runbook (Beschreibung, Indikatoren, SOC-Reaktion, Compliance)
├── mitre-attack-mapping.md    # Explizite Zuordnung auf MITRE ATT&CK (Taktiken/Techniken)
└── cvss-template.md           # Leeres CVSS-3.1-Full-Vector-Template – von der Community auszufüllen
```

## Konventionen

- **Herstellerneutralität:** In den Ereignis-Runbooks ist von einer generischen
  *SAP-Sicherheitsplattform / SIEM* die Rede. Produktspezifische Details (z. B. Pathlock,
  SecurityBridge, SAP ETD) sind im Verzeichnis [`siem-produkt-mapping/`](siem-produkt-mapping/)
  gebündelt.
- **Platzhalter:** `<ORGANISATION>` steht für die jeweils einsetzende Organisation.
- **CVSS:** Als Standard wird **CVSS v3.1 (vollständiger Vektor)** verwendet. Die Bewertung
  selbst ist bewusst leer und wird von der Community je Kontext gefüllt. Ein Hinweis zu
  CVSS v4.0 ist in jedem Template enthalten.
- **MITRE ATT&CK:** Es existiert keine offizielle SAP-spezifische ATT&CK-Matrix. Die
  Zuordnungen sind interpretative Best-Fit-Mappings auf *ATT&CK for Enterprise* und sollen
  durch die Community verfeinert werden.

## Mitwirken

Siehe [`CONTRIBUTING.md`](CONTRIBUTING.md). Beiträge erfolgen per Pull Request – neue
Ereignisse, geschärfte MITRE-Zuordnungen, ausgefüllte CVSS-Vektoren oder ergänzte
Produkt-Mappings sind willkommen.

## Lizenz

Inhalte stehen unter **Creative Commons Attribution-ShareAlike 4.0 International
(CC BY-SA 4.0)**. Bei der Nutzung ist die Quelle zu nennen; abgeleitete Werke sind unter
derselben Lizenz weiterzugeben. Details in [`LICENSE`](LICENSE).

> **Hinweis:** Dieses Playbook ist eine generische Vorlage und ersetzt keine
> organisationsspezifische Risikobewertung, kein formelles Change-/Access-Management und
> keine rechtliche Beratung.
