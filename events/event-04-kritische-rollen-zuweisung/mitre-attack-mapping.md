> [!IMPORTANT]
> **SAP SIEM Responsebook — Test- / Entwurfsdokument**
> **Version 0.9** · **Stand: 08.06.2026** · **Autor: Holger Stumm, log(2)**
>
> Dieses Dokument ist ein **Test- bzw. Entwurfsdokument** und dient als **Diskussionsbeitrag
> für den DSAG-Arbeitskreis SIEM**. Alle Inhalte sind vorläufig, nicht final und können sich
> im Zuge der Community-Diskussion ändern.
> Lizenz: CC BY-SA 4.0.

# MITRE ATT&CK Mapping – Ereignis 04: Zuweisung kritischer SAP-Rollen an ein Benutzerkonto

> **Hinweis:** Es existiert keine offizielle SAP-spezifische ATT&CK-Matrix. Die folgenden
> Zuordnungen sind interpretative Best-Fit-Mappings auf *MITRE ATT&CK for Enterprise*
> (aktuelle Version prüfen unter <https://attack.mitre.org/>). Beiträge zur Schärfung sind
> willkommen — siehe [`CONTRIBUTING.md`](../../CONTRIBUTING.md).

## Primäre Zuordnung

| Taktik (ID) | Technik (ID) | Technik-Name | SAP-Bezug / Begründung |
| --- | --- | --- | --- |
| Privilege Escalation (TA0004) | **T1098** | Account Manipulation | Zuweisung kritischer Rollen erweitert die Berechtigungen eines bestehenden Kontos. |
| Persistence (TA0003) | **T1098** | Account Manipulation | Dauerhafte Rollenzuweisung schafft persistenten privilegierten Zugang. |
| Privilege Escalation (TA0004) | **T1548** | Abuse Elevation Control Mechanism | Umgehung formeller Genehmigungs-/Bereitstellungs-Workflows zur Rechteausweitung. |

## Sekundäre / kontextabhängige Zuordnung

| Taktik (ID) | Technik (ID) | Technik-Name | SAP-Bezug / Begründung |
| --- | --- | --- | --- |
| Defense Evasion (TA0005) / Persistence | **T1078** | Valid Accounts | Legitimes Konto mit überhöhten Rechten ermöglicht unauffällige privilegierte Aktivität. |
| Persistence (TA0003) | **T1136** | Create Account | Nur relevant, wenn die kritische Rolle bei der Neuanlage eines Kontos vergeben wird. |
| Privilege Escalation (TA0004) | **T1484** *(analog)* | Domain or Tenant Policy Modification | Konzeptuelles Analogon: Veränderung der Berechtigungs-Governance über `PFCG`-Rollen. *Kein direktes Domain-Äquivalent — als Diskussionsvorschlag markiert.* |

## Hinweise zur Verwendung

- **Abgrenzung zu Ereignis 03 (`SAP_ALL`):** Beide nutzen `T1098`. Unterschied ist der
  Umfang: `SAP_ALL` = Vollzugriff; kritische Rolle = gezielte, oft SoD-relevante Teilmenge
  privilegierter Funktionen.
- **SoD-Konflikte** lassen sich in ATT&CK nicht als eigene Technik abbilden; sie sind als
  *Privilege Escalation*-Wirkung über `T1098`/`T1548` zu interpretieren.
- **T1484** ist bewusst als *analoge*, diskussionswürdige Zuordnung markiert — die Community
  möge entscheiden, ob sie für PFCG-Rollen-Governance tragfähig ist.
- Detektionsempfehlung: Korrelation der Rollenzuweisung mit nachfolgenden privilegierten
  Aktionen und mit dem Vorhandensein eines genehmigten Antrags.
