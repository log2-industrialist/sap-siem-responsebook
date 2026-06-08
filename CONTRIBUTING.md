> [!IMPORTANT]
> **SAP SIEM Responsebook — Test- / Entwurfsdokument**
> **Version 0.9** · **Stand: 08.06.2026** · **Autor: Holger Stumm, log(2)**
>
> Dieses Dokument ist ein **Test- bzw. Entwurfsdokument** und dient als **Diskussionsbeitrag
> für den DSAG-Arbeitskreis SIEM**. Alle Inhalte sind vorläufig, nicht final und können sich
> im Zuge der Community-Diskussion ändern.
> Lizenz: CC BY-SA 4.0.

# Mitwirken am SAP SIEM Responsebook

Danke für dein Interesse, dieses Open-Source-Reaktionshandbuch mitzugestalten. Dieses
Dokument beschreibt, wie Beiträge eingebracht werden.

## Grundprinzipien

1. **Herstellerneutral in den Runbooks.** Die Ereignis-Runbooks (`events/*/README.md`)
   beschreiben Erkennung und Reaktion produktunabhängig. Produktspezifika gehören in
   `siem-produkt-mapping/`.
2. **Keine personenbezogenen oder kundenspezifischen Daten.** Keine echten Namen,
   E-Mail-Adressen, Hostnamen, Systemkennungen oder Mandantennummern. Platzhalter
   verwenden: `<ORGANISATION>`, `<SYSTEM>`, `<MANDANT>`, `<BENUTZER-ID>`.
3. **Quellen belegen.** SAP-Hinweise, Transaktionen, Tabellen und Berechtigungsobjekte
   möglichst mit Referenz.

## Ein neues Ereignis beitragen

1. Lege ein Verzeichnis `events/event-NN-<kurzname>/` an (fortlaufende Nummer, Kleinbuchstaben,
   Bindestriche).
2. Verwende die drei Standarddateien:
   - `README.md` – das Runbook (Struktur an bestehenden Ereignissen orientieren)
   - `mitre-attack-mapping.md` – MITRE-ATT&CK-Zuordnung
   - `cvss-template.md` – Kopie des CVSS-3.1-Templates
3. Trage das Ereignis in die Sprungseite ein:
   - `events/README.md`
   - `00-grundlagen/02-uebersicht-ereignisse.md`
   - die Tabelle im Wurzel-`README.md`
4. Ergänze das Ereignis in `siem-produkt-mapping/README.md`.

## Eine MITRE-Zuordnung schärfen

Die Zuordnungen sind Best-Fit-Mappings auf *ATT&CK for Enterprise*. Verbesserungen
(präzisere Technik-IDs, Sub-Techniken, Begründungen) sind ausdrücklich erwünscht. Bitte die
Technik-ID (`TXXXX[.XXX]`), den offiziellen Technik-Namen und eine kurze SAP-bezogene
Begründung angeben.

## Eine CVSS-Bewertung ausfüllen

Die CVSS-Templates sind bewusst leer. Wenn du eine Bewertung beiträgst:

- Begründe jede Metrik kurz (warum z. B. `PR:H` statt `PR:L`).
- Gib den vollständigen Vektor-String an.
- Mache transparent, von welchem Bedrohungsszenario / welcher Umgebung du ausgehst
  (Base ist kontextfrei, Environmental ist organisationsspezifisch).

## Pull-Request-Prozess

- Ein Thema pro Pull Request.
- Aussagekräftige Commit-Nachrichten.
- Markdown valide halten; Tabellen ausgerichtet.
- Diskussion erfolgt im PR; fachliche Kontroversen sind willkommen — das Repo ist eine
  Diskussionsgrundlage.

## Lizenz der Beiträge

Mit dem Einreichen eines Beitrags stimmst du zu, dass dieser unter **CC BY-SA 4.0**
veröffentlicht wird.
