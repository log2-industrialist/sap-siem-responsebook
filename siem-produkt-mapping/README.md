> [!IMPORTANT]
> **SAP SIEM Responsebook — Test- / Entwurfsdokument**
> **Version 0.9** · **Stand: 08.06.2026** · **Autor: Holger Stumm, log(2)**
>
> Dieses Dokument ist ein **Test- bzw. Entwurfsdokument** und dient als **Diskussionsbeitrag
> für den DSAG-Arbeitskreis SIEM**. Alle Inhalte sind vorläufig, nicht final und können sich
> im Zuge der Community-Diskussion ändern.
> Lizenz: CC BY-SA 4.0.

# SIEM-Produkt-Mapping

Dieses Kapitel ordnet die Ereignisse des Responsebooks auf konkrete SIEM- bzw. SAP-native
Sicherheitsprodukte zu. Ziel ist es, die **herstellerneutralen Runbooks** in
[`../events/`](../events/) mit den **produktspezifischen Erkennungsfähigkeiten** zu
verbinden, ohne die Runbooks selbst an ein Produkt zu binden.

> **Status:** Gerüst / Diskussionsgrundlage. Die produktspezifischen Spalten sind bewusst als
> Platzhalter (`<…>`) angelegt und von der Community bzw. den Herstellern/Anwendern mit
> konkreten Standard-Inhalten zu füllen (z. B. Name der mitgelieferten Erkennungsregel,
> Pattern-/Use-Case-ID, benötigte Logquelle). Es werden hier **keine** Regelnamen erfunden.

## Erfasste Produkte (erweiterbar)

| Kürzel | Produkt | Kategorie |
| --- | --- | --- |
| `SB` | SecurityBridge | SAP-native Security-Plattform |
| `PL` | Pathlock | SAP Access Governance / Monitoring |
| `ETD` | SAP Enterprise Threat Detection (SAP ETD) | SAP-natives SIEM/Threat Detection |
| `SPL` | Splunk (z. B. mit SAP-Anbindung) | generisches SIEM |
| `SENT` | Microsoft Sentinel | generisches SIEM |

> Weitere Produkte (z. B. Onapsis, Logpoint, IBM QRadar, Google SecOps) können als
> zusätzliche Spalten/Tabellen ergänzt werden.

## Benötigte SAP-Logquellen (gemeinsame Grundlage)

Unabhängig vom Produkt stützen sich die vier Ereignisse im Wesentlichen auf folgende
SAP-Logquellen. Die Spalte „Mapping" gibt an, in welchen Ereignissen die Quelle primär
relevant ist.

| Logquelle | Beschreibung | Relevante Ereignisse |
| --- | --- | --- |
| Security Audit Log (`SM19`/`SM20` / `RSAU_*`) | sicherheitsrelevante Aktivitäten, Anmeldungen, kritische Transaktionen | 01, 02, 03, 04 |
| Tabellenprotokollierung (`SCU3` / `DBTABLOG`) | Änderungen an protokollierten Tabellen | 01, 02 |
| Änderungsbelege (`SUIM` / Change Documents) | Benutzer-, Rollen- und Profiländerungen | 03, 04 |
| Read Access Logging (RAL) | lesender Zugriff auf sensible Felder/Tabellen | 01, 02 |
| Auslastungs-/Workload-Statistik (`ST03N`) | Transaktions-/Reportnutzung, Volumen | 01, 02 |

## Mapping-Matrix: Ereignis → Produkt

Pro Ereignis ist je Produkt einzutragen, **wie** das Ereignis erkannt wird (mitgelieferte
Erkennung, eigener Use Case, o. Ä.) und **was** dafür benötigt wird. Empfohlenes Schema je
Zelle: `Erkennung: <Standard-/Custom-Use-Case-Name oder -ID> | Logquelle: <…> | Hinweis: <…>`.

### Ereignis 01 – Kritischer Lesezugriff auf SAP-Tabelle

| Produkt | Erkennung / Use Case | Benötigte Logquelle(n) | Hinweise |
| --- | --- | --- | --- |
| SecurityBridge (`SB`) | `<…>` | `<…>` | `<…>` |
| Pathlock (`PL`) | `<…>` | `<…>` | `<…>` |
| SAP ETD (`ETD`) | `<…>` | `<…>` | `<…>` |
| Splunk (`SPL`) | `<…>` | `<…>` | `<…>` |
| Microsoft Sentinel (`SENT`) | `<…>` | `<…>` | `<…>` |

### Ereignis 02 – Generischer Tabellenzugriff – Aktivität 02 / 03

| Produkt | Erkennung / Use Case | Benötigte Logquelle(n) | Hinweise |
| --- | --- | --- | --- |
| SecurityBridge (`SB`) | `<…>` | `<…>` | `<…>` |
| Pathlock (`PL`) | `<…>` | `<…>` | `<…>` |
| SAP ETD (`ETD`) | `<…>` | `<…>` | `<…>` |
| Splunk (`SPL`) | `<…>` | `<…>` | `<…>` |
| Microsoft Sentinel (`SENT`) | `<…>` | `<…>` | `<…>` |

### Ereignis 03 – Zuweisung der Berechtigung SAP_ALL an einen Benutzer

| Produkt | Erkennung / Use Case | Benötigte Logquelle(n) | Hinweise |
| --- | --- | --- | --- |
| SecurityBridge (`SB`) | `<…>` | `<…>` | `<…>` |
| Pathlock (`PL`) | `<…>` | `<…>` | `<…>` |
| SAP ETD (`ETD`) | `<…>` | `<…>` | `<…>` |
| Splunk (`SPL`) | `<…>` | `<…>` | `<…>` |
| Microsoft Sentinel (`SENT`) | `<…>` | `<…>` | `<…>` |

### Ereignis 04 – Zuweisung kritischer SAP-Rollen an ein Benutzerkonto

| Produkt | Erkennung / Use Case | Benötigte Logquelle(n) | Hinweise |
| --- | --- | --- | --- |
| SecurityBridge (`SB`) | `<…>` | `<…>` | `<…>` |
| Pathlock (`PL`) | `<…>` | `<…>` | `<…>` |
| SAP ETD (`ETD`) | `<…>` | `<…>` | `<…>` |
| Splunk (`SPL`) | `<…>` | `<…>` | `<…>` |
| Microsoft Sentinel (`SENT`) | `<…>` | `<…>` | `<…>` |

## Hinweise zur Pflege

- Ein Ereignis kann je Produkt durch eine **mitgelieferte** Erkennung und/oder einen
  **eigenen** Use Case abgedeckt sein — beides kenntlich machen.
- Wo ein Produkt ein Ereignis **nicht** abdeckt, dies explizit vermerken (`nicht abgedeckt`),
  statt die Zelle leer zu lassen.
- Beim Hinzufügen neuer Ereignisse (siehe [`CONTRIBUTING.md`](../CONTRIBUTING.md)) jeweils
  einen neuen Abschnitt nach demselben Schema ergänzen.
- Produktbezeichnungen und Marken gehören den jeweiligen Herstellern; die Nennung dient
  ausschließlich der Zuordnung von Erkennungsfähigkeiten.
