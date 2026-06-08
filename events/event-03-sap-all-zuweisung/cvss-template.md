> [!IMPORTANT]
> **SAP SIEM Responsebook — Test- / Entwurfsdokument**
> **Version 0.9** · **Stand: 08.06.2026** · **Autor: Holger Stumm, log(2)**
>
> Dieses Dokument ist ein **Test- bzw. Entwurfsdokument** und dient als **Diskussionsbeitrag
> für den DSAG-Arbeitskreis SIEM**. Alle Inhalte sind vorläufig, nicht final und können sich
> im Zuge der Community-Diskussion ändern.
> Lizenz: CC BY-SA 4.0.

# CVSS-Bewertung (Template) – Ereignis 03: Zuweisung der Berechtigung SAP_ALL an einen Benutzer

> **Standard:** CVSS v3.1 – vollständiger Vektor (Base + Temporal + Environmental).
> **Status:** *nicht ausgefüllt* — von der Community je Kontext zu bewerten.
> Offizieller Rechner: <https://www.first.org/cvss/calculator/3.1>
> Spezifikation: <https://www.first.org/cvss/v3.1/specification-document>
>
> **Wichtig:** *Base* ist kontextfrei (Eigenschaft der Schwachstelle/des Ereignisses),
> *Environmental* ist organisationsspezifisch. Bitte jede gewählte Metrik kurz begründen.

## 1. Base Metrics (Basismetriken)

| Metrik | Code | Mögliche Werte | Auswahl | Begründung |
| --- | --- | --- | --- | --- |
| Attack Vector | `AV` | N (Network) / A (Adjacent) / L (Local) / P (Physical) | `____` | |
| Attack Complexity | `AC` | L (Low) / H (High) | `____` | |
| Privileges Required | `PR` | N (None) / L (Low) / H (High) | `____` | |
| User Interaction | `UI` | N (None) / R (Required) | `____` | |
| Scope | `S` | U (Unchanged) / C (Changed) | `____` | |
| Confidentiality | `C` | N (None) / L (Low) / H (High) | `____` | |
| Integrity | `I` | N (None) / L (Low) / H (High) | `____` | |
| Availability | `A` | N (None) / L (Low) / H (High) | `____` | |

## 2. Temporal Metrics (Zeitbezogene Metriken)

| Metrik | Code | Mögliche Werte | Auswahl | Begründung |
| --- | --- | --- | --- | --- |
| Exploit Code Maturity | `E` | X (Not Defined) / U (Unproven) / P (Proof-of-Concept) / F (Functional) / H (High) | `____` | |
| Remediation Level | `RL` | X (Not Defined) / O (Official Fix) / T (Temporary Fix) / W (Workaround) / U (Unavailable) | `____` | |
| Report Confidence | `RC` | X (Not Defined) / U (Unknown) / R (Reasonable) / C (Confirmed) | `____` | |

## 3. Environmental Metrics (Umgebungsmetriken)

### 3.1 Security Requirements

| Metrik | Code | Mögliche Werte | Auswahl | Begründung |
| --- | --- | --- | --- | --- |
| Confidentiality Requirement | `CR` | X (Not Defined) / L (Low) / M (Medium) / H (High) | `____` | |
| Integrity Requirement | `IR` | X (Not Defined) / L (Low) / M (Medium) / H (High) | `____` | |
| Availability Requirement | `AR` | X (Not Defined) / L (Low) / M (Medium) / H (High) | `____` | |

### 3.2 Modified Base Metrics (modifizierte Basismetriken)

| Metrik | Code | Mögliche Werte | Auswahl | Begründung |
| --- | --- | --- | --- | --- |
| Modified Attack Vector | `MAV` | X / N / A / L / P | `____` | |
| Modified Attack Complexity | `MAC` | X / L / H | `____` | |
| Modified Privileges Required | `MPR` | X / N / L / H | `____` | |
| Modified User Interaction | `MUI` | X / N / R | `____` | |
| Modified Scope | `MS` | X / U / C | `____` | |
| Modified Confidentiality | `MC` | X / N / L / H | `____` | |
| Modified Integrity | `MI` | X / N / L / H | `____` | |
| Modified Availability | `MA` | X / N / L / H | `____` | |

## 4. Vektor-String (auszufüllen)

```
CVSS:3.1/AV:_/AC:_/PR:_/UI:_/S:_/C:_/I:_/A:_/E:_/RL:_/RC:_/CR:_/IR:_/AR:_/MAV:_/MAC:_/MPR:_/MUI:_/MS:_/MC:_/MI:_/MA:_
```

## 5. Ergebnis

| Score-Typ | Wert (0.0–10.0) | Schweregrad |
| --- | --- | --- |
| Base Score | `____` | `____` |
| Temporal Score | `____` | `____` |
| Environmental Score | `____` | `____` |

Schweregrad-Skala: None 0.0 · Low 0.1–3.9 · Medium 4.0–6.9 · High 7.0–8.9 · Critical 9.0–10.0

---

> **Optional – CVSS v4.0:** Wer stattdessen oder zusätzlich nach CVSS v4.0 bewerten möchte,
> nutzt die Metrikgruppen Base (AV, AC, AT, PR, UI, VC, VI, VA, SC, SI, SA), Threat (E),
> Environmental sowie Supplemental. Rechner: <https://www.first.org/cvss/calculator/4.0>.
> Bitte die verwendete CVSS-Version klar kennzeichnen.
