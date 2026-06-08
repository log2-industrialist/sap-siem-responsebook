> [!IMPORTANT]
> **SAP SIEM Responsebook — Test- / Entwurfsdokument**
> **Version 0.9** · **Stand: 08.06.2026** · **Autor: Holger Stumm, log(2)**
>
> Dieses Dokument ist ein **Test- bzw. Entwurfsdokument** und dient als **Diskussionsbeitrag
> für den DSAG-Arbeitskreis SIEM**. Alle Inhalte sind vorläufig, nicht final und können sich
> im Zuge der Community-Diskussion ändern.
> Lizenz: CC BY-SA 4.0.

# MITRE ATT&CK Mapping – Ereignis 02: Generischer Tabellenzugriff – Aktivität 02 / 03

> **Hinweis:** Es existiert keine offizielle SAP-spezifische ATT&CK-Matrix. Die folgenden
> Zuordnungen sind interpretative Best-Fit-Mappings auf *MITRE ATT&CK for Enterprise*
> (aktuelle Version prüfen unter <https://attack.mitre.org/>). Beiträge zur Schärfung sind
> willkommen — siehe [`CONTRIBUTING.md`](../../CONTRIBUTING.md).

## Primäre Zuordnung

| Taktik (ID) | Technik (ID) | Technik-Name | SAP-Bezug / Begründung |
| --- | --- | --- | --- |
| Collection (TA0009) | **T1213** | Data from Information Repositories | Lesen von Tabelleninhalten (Aktivität 03) über `S_TABU_DIS`/`S_TABU_NAM` mittels `SE16`/`SE16N`/`SM30`. |
| Impact (TA0040) | **T1565.001** | Data Manipulation: Stored Data Manipulation | Ändern von Tabelleninhalten (Aktivität 02) — direkte Modifikation gespeicherter Konfigurations-/Geschäftsdaten. |
| Collection (TA0009) | **T1005** | Data from Local System | Extraktion bzw. Auslesen von Daten aus dem SAP-System. |

## Sekundäre / kontextabhängige Zuordnung

| Taktik (ID) | Technik (ID) | Technik-Name | SAP-Bezug / Begründung |
| --- | --- | --- | --- |
| Discovery (TA0007) | **T1069** | Permission Groups Discovery | Wiederholte abgelehnte Autorisierungsversuche als Hinweis auf Erkundung von Berechtigungsgrenzen. |
| Discovery (TA0007) | **T1087** | Account Discovery | Zugriff auf `USR02`/`AGR_USERS` zur Erkundung von Konten und Rollenzuordnungen. |
| Defense Evasion (TA0005) | **T1562** | Impair Defenses | Nur relevant, wenn über generischen Tabellenzugriff Kontroll-/Konfigurationstabellen manipuliert werden, um Schutzmechanismen zu schwächen. |

## Hinweise zur Verwendung

- Die Zuordnung **trennt bewusst nach Aktivität:** Aktivität 03 (Lesen) → *Collection*;
  Aktivität 02 (Ändern) → *Impact / Data Manipulation*.
- Häufungen **abgelehnter** Versuche sind stärker im Bereich *Discovery* zu verorten als
  ein einzelner erfolgreicher Zugriff.
- `T1562 Impair Defenses` nur ansetzen, wenn die geänderte Tabelle tatsächlich eine
  Sicherheits-/Kontrollfunktion betrifft.
