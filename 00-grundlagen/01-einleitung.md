> [!IMPORTANT]
> **SAP SIEM Responsebook — Test- / Entwurfsdokument**
> **Version 0.9** · **Stand: 08.06.2026** · **Autor: Holger Stumm, log(2)**
>
> Dieses Dokument ist ein **Test- bzw. Entwurfsdokument** und dient als **Diskussionsbeitrag
> für den DSAG-Arbeitskreis SIEM**. Alle Inhalte sind vorläufig, nicht final und können sich
> im Zuge der Community-Diskussion ändern.
> Lizenz: CC BY-SA 4.0.

# 1. Einleitung

Dieses SAP-SIEM-Playbook definiert standardisierte Prozesse und Verfahren zur Überwachung,
Erkennung, Analyse und Reaktion auf Sicherheitsereignisse innerhalb der SAP-Landschaft von
`<ORGANISATION>`. Das Playbook nutzt eine **SAP-native Sicherheitsplattform**, die in die
unternehmensweite **Security-Information-and-Event-Management(SIEM)-Lösung** integriert ist,
um umfassende Transparenz, zeitnahe Erkennung und eine effektive Reaktion auf Vorfälle zu
gewährleisten.

> Die konkrete Zuordnung der Erkennungsfähigkeiten zu einzelnen Produkten
> (z. B. SecurityBridge, Pathlock, SAP Enterprise Threat Detection) findet sich im Kapitel
> [SIEM-Produkt-Mapping](../siem-produkt-mapping/).

Ziel dieses Playbooks ist es, konsistente, wiederholbare und überprüfbare
Sicherheitsabläufe über alle SAP-Systeme hinweg zu ermöglichen, indem Anwendungsfälle,
Workflows zur Alarmbearbeitung, Eskalationspfade und Reaktionsmaßnahmen beschrieben werden.
Es verbindet die von der SAP-Sicherheitsplattform bereitgestellten SAP-spezifischen
Sicherheitsinformationen mit den übergeordneten SOC-Prozessen und stellt sicher, dass
SAP-Bedrohungen mit derselben Strenge behandelt werden wie Nicht-SAP-Sicherheitsereignisse.

Dieses Dokument richtet sich an SAP-Basis-Administratoren, SAP-Sicherheitsteams,
SOC-Analysten und Incident Responder, die an der Absicherung der SAP-Umgebung von
`<ORGANISATION>` beteiligt sind. Durch die Befolgung dieses Playbooks lassen sich
Erkennungsfähigkeiten verbessern, die durchschnittliche Reaktionszeit (MTTR) verkürzen und
die Einhaltung interner Sicherheitsrichtlinien sowie gesetzlicher Anforderungen
gewährleisten.

## 1.1 Ziel und Umfang des SAP-SIEM-Playbooks

Ziel dieses SAP-SIEM-Playbooks ist es, einen klaren, einheitlichen und wiederholbaren
Ansatz für die Überwachung, Erkennung, Analyse und Reaktion auf sicherheitsrelevante
Ereignisse innerhalb der SAP-Landschaft zu etablieren. Das Playbook dient als operativer
Leitfaden für das Security Operations Center (SOC), SAP Security und die SAP-Basis-Teams und
stellt sicher, dass SAP-spezifische Sicherheitsereignisse mit derselben Sorgfalt,
Nachverfolgbarkeit und Verantwortlichkeit behandelt werden wie
Nicht-SAP-Sicherheitsvorfälle. Durch die Definition standardisierter Erkennungsszenarien,
Reaktionsworkflows, Eskalationspfade und Abhilfemaßnahmen zielt das Playbook darauf ab,
Reaktionszeiten zu verkürzen, Sicherheitsrisiken zu minimieren und die allgemeine
Sicherheitslage von SAP-Systemen zu verbessern.

Der Geltungsbereich dieses Playbooks umfasst alle betroffenen SAP-Systeme, einschließlich
Produktions-, Vorproduktions- und Nicht-Produktionsumgebungen, und gilt für alle
Sicherheitsereignisse, die von SAP generiert und über die SAP-native
Sicherheitsüberwachung in das unternehmensweite SIEM integriert werden. Dazu gehören unter
anderem:

- Authentifizierungsanomalien
- Missbrauch privilegierter Zugriffe
- Verstöße gegen das Konfigurations- und Änderungsmanagement
- Umgehung von Audit- und Protokollierungskontrollen
- Indikatoren für Datenzugriff und Datenexfiltration
- verdächtiges Benutzer- oder Systemverhalten

Das Playbook konzentriert sich auf operative Sicherheitsüberwachung und Maßnahmen zur
Reaktion auf Vorfälle. Es ersetzt **keine** formellen Änderungsmanagement-,
Zugriffsbereitstellungs- oder Compliance-Prozesse; vielmehr ergänzt es diese Kontrollen
durch Anleitungen zur Erkennung und Reaktion in Echtzeit.

## 1.2 Zielgruppe

Dieses Dokument richtet sich an SOC-Analysten der Stufen 1–3 sowie an SAP-Sicherheits-,
SAP-Basis- und Compliance-Verantwortliche. Es soll regulatorische, Audit- und interne
Kontrollanforderungen unterstützen und gleichzeitig einen effektiven täglichen
Sicherheitsbetrieb ermöglichen.
