> [!IMPORTANT]
> **SAP SIEM Responsebook — Test- / Entwurfsdokument**
> **Version 0.9** · **Stand: 08.06.2026** · **Autor: Holger Stumm, log(2)**
>
> Dieses Dokument ist ein **Test- bzw. Entwurfsdokument** und dient als **Diskussionsbeitrag
> für den DSAG-Arbeitskreis SIEM**. Alle Inhalte sind vorläufig, nicht final und können sich
> im Zuge der Community-Diskussion ändern.
> Lizenz: CC BY-SA 4.0.

# MITRE ATT&CK Mapping – Ereignis 01: Kritischer Lesezugriff auf SAP-Tabelle

> **Hinweis:** Es existiert keine offizielle SAP-spezifische ATT&CK-Matrix. Die folgenden
> Zuordnungen sind interpretative Best-Fit-Mappings auf *MITRE ATT&CK for Enterprise*
> (aktuelle Version prüfen unter <https://attack.mitre.org/>). Beiträge zur Schärfung sind
> willkommen — siehe [`CONTRIBUTING.md`](../../CONTRIBUTING.md).

## Primäre Zuordnung

| Taktik (ID) | Technik (ID) | Technik-Name | SAP-Bezug / Begründung |
| --- | --- | --- | --- |
| Collection (TA0009) | **T1213** | Data from Information Repositories | Auslesen sensibler SAP-Tabellen (z. B. `BKPF`/`BSEG`, `T000`) als zentralem Datenrepository über `SE16`/`SE16N`/`SE11`. |
| Collection (TA0009) | **T1005** | Data from Local System | Extraktion von Tabellendaten aus dem SAP-System (Download/Export über Datenbrowser oder Reports). |
| Collection (TA0009) | **T1119** | Automated Collection | Großvolumige bzw. wiederholte Extraktion über benutzerdefinierte Reports oder Extraktionswerkzeuge. |
| Credential Access (TA0006) | **T1003** | OS Credential Dumping | Lesen von `USR02` (Passwort-Hashes) als anwendungsnahes Äquivalent zum Abgriff von Anmeldedaten. *Konzeptuelle Zuordnung — keine OS-Ebene.* |

## Sekundäre / kontextabhängige Zuordnung

| Taktik (ID) | Technik (ID) | Technik-Name | SAP-Bezug / Begründung |
| --- | --- | --- | --- |
| Credential Access (TA0006) | **T1552** | Unsecured Credentials | Alternativ zu T1003: Zugriff auf in Tabellen gespeicherte Geheimnisse/Hashes. |
| Discovery (TA0007) | **T1069** | Permission Groups Discovery | Lesen von `AGR_USERS`/`AGR_1251` zur Erkundung von Rollen- und Berechtigungsstrukturen. |
| Exfiltration (TA0010) | **T1041** *(o. Ä.)* | Exfiltration Over C2 Channel / alternativer Kanal | Nur relevant, wenn extrahierte Daten anschließend aus der Umgebung abfließen. Konkreten Kanal kontextabhängig zuordnen. |

## Hinweise zur Verwendung

- **T1003** ist hier bewusst als *konzeptuelle* Zuordnung markiert: ATT&CK definiert
  Credential Dumping auf OS-Ebene; das Lesen von `USR02`-Hashes ist das SAP-Anwendungsäquivalent.
- Die **Discovery**- und **Exfiltration**-Zuordnungen greifen nur bei entsprechendem
  Kontext (Erkundungsmuster bzw. tatsächlicher Datenabfluss).
- Detektionsempfehlung: Korrelation von Tabellenleseaktivität mit nachgelagerten
  Download-/Export-Ereignissen erhöht die Aussagekraft der Zuordnung.
