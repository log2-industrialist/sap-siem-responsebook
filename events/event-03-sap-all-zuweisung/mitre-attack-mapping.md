> [!IMPORTANT]
> **SAP SIEM Responsebook — Test- / Entwurfsdokument**
> **Version 0.9** · **Stand: 08.06.2026** · **Autor: Holger Stumm, log(2)**
>
> Dieses Dokument ist ein **Test- bzw. Entwurfsdokument** und dient als **Diskussionsbeitrag
> für den DSAG-Arbeitskreis SIEM**. Alle Inhalte sind vorläufig, nicht final und können sich
> im Zuge der Community-Diskussion ändern.
> Lizenz: CC BY-SA 4.0.

# MITRE ATT&CK Mapping – Ereignis 03: Zuweisung der Berechtigung SAP_ALL an einen Benutzer

> **Hinweis:** Es existiert keine offizielle SAP-spezifische ATT&CK-Matrix. Die folgenden
> Zuordnungen sind interpretative Best-Fit-Mappings auf *MITRE ATT&CK for Enterprise*
> (aktuelle Version prüfen unter <https://attack.mitre.org/>). Beiträge zur Schärfung sind
> willkommen — siehe [`CONTRIBUTING.md`](../../CONTRIBUTING.md).

## Primäre Zuordnung

| Taktik (ID) | Technik (ID) | Technik-Name | SAP-Bezug / Begründung |
| --- | --- | --- | --- |
| Privilege Escalation (TA0004) | **T1098** | Account Manipulation | Zuweisung des Profils `SAP_ALL` zu einem Konto = Manipulation der Kontoberechtigungen zur Rechteausweitung. |
| Persistence (TA0003) | **T1098** | Account Manipulation | Dauerhaft gewährtes `SAP_ALL` schafft persistenten privilegierten Zugang. |
| Privilege Escalation (TA0004) | **T1548** | Abuse Elevation Control Mechanism | Umgehung kontrollierter Privilegierungswege (z. B. Firefighter) durch direkte Vollprofilzuweisung. |

## Sekundäre / kontextabhängige Zuordnung

| Taktik (ID) | Technik (ID) | Technik-Name | SAP-Bezug / Begründung |
| --- | --- | --- | --- |
| Defense Evasion (TA0005) / Persistence | **T1078** | Valid Accounts | Nutzung eines legitimen Kontos mit nun überhöhten Rechten zur unauffälligen Aktivität. |
| Persistence (TA0003) | **T1136** | Create Account | Nur relevant, wenn `SAP_ALL` im Zuge einer Neuanlage eines Kontos vergeben wird. |

## Hinweise zur Verwendung

- **T1098 Account Manipulation** ist der Kern: Die Zuweisung verändert die Berechtigungen
  eines bestehenden Kontos. T1098 ist sowohl *Privilege Escalation* als auch *Persistence*
  zugeordnet — beide Taktiken sind je nach Dauerhaftigkeit relevant.
- **T1548** greift, wenn der reguläre, kontrollierte Notfallzugriffsprozess umgangen wird.
- **T1136 Create Account** nur bei Neuanlage; bei Zuweisung an bestehende Konten entfällt es.
- Detektionsempfehlung: Korrelation der Zuweisung mit nachfolgenden privilegierten Aktionen
  des Kontos (z. B. Tabellenänderungen, Rollenvergaben) zur Bewertung der tatsächlichen Wirkung.
