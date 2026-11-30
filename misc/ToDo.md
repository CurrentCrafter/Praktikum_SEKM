# SEKM-Praktikum: Projekt-To-do und Nachweisplanung

Diese Checkliste unterstützt die Planung und Nachverfolgung des SEKM-Praktikums. Sie unterscheidet zwischen Anforderungen aus dem Praktikumsblatt und ergänzenden Vorschlägen für die Teamorganisation. Ein offener Punkt gilt erst dann als erledigt, wenn ein Ergebnis oder ein nachvollziehbarer Nachweis vorliegt.

## 1. Projektorganisation

- [ ] Aufgabenverständnis im Team abstimmen und offene Fragen für die Lehrperson sammeln.
- [ ] Widerspruch zur Teamgröße klären: Praktikumsblatt nennt 4–8 Personen, der Zeitplan höchstens 6 Personen.
- [ ] Eine koordinierende Person bestimmen (Vorgabe des Praktikumsblatts).
- [ ] Verantwortlichkeiten festlegen und dokumentieren:
  - **Product Owner:** verantwortet Produktziel, Backlog-Inhalt und Reihenfolge.
  - **Scrum Master / Moderation:** unterstützt den Prozess und hilft, Hindernisse sichtbar zu machen.
  - **Developers / Umsetzungsteam:** plant und erstellt das Inkrement einschließlich Entwurf, Implementierung, Tests und Dokumentation.
  - Die Aufgabenstellung verlangt eine koordinierende Person, aber keine formalen Scrum-Rollen. Festlegen, ob Koordination mit einer Scrum-Rolle verbunden wird.
- [ ] Entscheiden, welche Scrum-Elemente das Team tatsächlich nutzt und wie sie an den Praktikumsrahmen angepasst werden.
- [ ] Sprintlänge, Sprintkadenz und Umgang mit Feiertagen bzw. Kursmeilensteinen festlegen.
- [ ] Kommunikationskanal, Ablageort, Review-Regeln und Umgang mit blockierten Aufgaben festlegen.
- [ ] Praktikums- und Zeitplandokument als maßgebliche Quellen für Fristen und organisatorische Angaben verlinken.
- [ ] Bei Planung und Retrospektive die Scrum-Werte Commitment, Fokus, Offenheit, Respekt und Mut als gemeinsame Reflexionsgrundlage berücksichtigen.

### Scrum-Artefakte und zugehörige Commitments

- [ ] **Product Goal:** angestrebten Produktnutzen und Projektziel knapp festhalten.
- [ ] **Product Backlog:** priorisierte, geordnete Anforderungen und Arbeiten; DIR-Tags bleiben erhalten.
- [ ] **Sprint Goal:** konkretes Ergebnis formulieren, das im Sprint erreicht werden soll.
- [ ] **Sprint Backlog:** ausgewählte Backlog-Elemente, Umsetzungsplan und zugehörige Prüfaufgaben für den Sprint pflegen.
- [ ] **Increment:** integrierten Produktstand am Sprintende erstellen; der Praktikumsrahmen verlangt einen möglichst lauffähigen Prototyp.
- [ ] **Definition of Done:** gemeinsame Qualitätskriterien für ein fertiges Inkrement festlegen und auf alle Backlog-Elemente anwenden.
- [ ] **Empirischer Ablauf:** Transparenz über Stand und Hindernisse schaffen, Ergebnisse regelmäßig prüfen und Plan/Backlog bei neuen Erkenntnissen anpassen.

## 2. Produkt-Backlog und Anforderungsnachverfolgung

- [ ] Alle 33 DIR-Tags unverändert in das Backlog übernehmen.
- [ ] Für jedes Backlog-Element DIR-Tag(s), Priorität, Kurzbeschreibung, Akzeptanzkriterium, Abhängigkeiten und verantwortliche Person erfassen.
- [ ] P1 zuerst ordnen; P2 und P3 getrennt priorisieren und Verschiebungen begründen.
- [ ] Aus DIRs abgeleitete technische Aufgaben von zusätzlichen Teamentscheidungen unterscheiden.
- [ ] Backlog regelmäßig verfeinern: Aufgaben klein genug für einen Sprint schneiden, Abhängigkeiten klären und offene Fragen dokumentieren.
- [ ] Verknüpfung `DIR → Designentscheidung → Arbeitspaket → Code/Modell → Testnachweis` für jedes DIR pflegen.
- [ ] Sprintdokumentation führen; das Praktikumsblatt empfiehlt dafür eine stichwortartige Dokumentation und verweist auf ein Kurs-Template.

## 3. Scrum-inspirierter Sprintablauf

Das Praktikumsblatt verlangt mehrere SCRUM-inspirierte Sprints, einen möglichst jederzeit lauffähigen Prototyp, ein aktuelles Backlog, Peer-Reviews mit wechselnden Personenkonstellationen sowie Integration und Test am Sprintende. Die folgenden Ereignisse konkretisieren diese Vorgaben; zusätzliche Scrum-Termine sind Teamentscheidungen.

### Vor dem ersten Sprint

- [ ] Produktziel und vorläufige Architektur festhalten.
- [ ] Grobdesign erstellen und zentrale Designentscheidungen dokumentieren.
- [ ] Musterwahl und Begründungen im Design dokumentieren.
- [ ] Definition of Done (DoD) festlegen: Mindestkriterien für getestete, integrierte und dokumentierte Arbeit.
- [ ] Ersten Backlog-Schnitt und messbares Sprintziel erstellen.

### Für jeden Sprint

- [ ] **Sprintplanung:** Sprintziel festlegen; verfügbare Kapazität, Abhängigkeiten und Akzeptanzkriterien prüfen; Backlog-Elemente in umsetzbare Arbeitspakete aufteilen.
- [ ] **Umsetzung:** Arbeitsfortschritt und Blockaden transparent halten. Kurze tägliche Abstimmungen nur durchführen, wenn das Team sie als hilfreich vereinbart.
- [ ] **Backlog-Verfeinerung:** neue Erkenntnisse, Risiken und Aufwandsänderungen zeitnah einarbeiten.
- [ ] **Peer-Review:** Review-Konstellation gegenüber vorherigen Reviews wechseln; Review-Ergebnis und gefundene Punkte dokumentieren.
- [ ] **Integration und Test:** Änderungen integrieren und die vereinbarten Tests ausführen; Konflikte und Fehler vor Sprintabschluss bearbeiten.
- [ ] **Sprintreview:** lauffähigen Produktstand demonstrieren und anhand der Akzeptanzkriterien bewerten.
- [ ] **Retrospektive:** Zusammenarbeit und Prozess prüfen; wenige konkrete Verbesserungsmaßnahmen mit Verantwortlichen festlegen.
- [ ] **Sprintabschluss:** Sprintdokumentation aktualisieren und Backlog für den nächsten Sprint neu ordnen.

### Definition of Done – zur Teamentscheidung

- [ ] Akzeptanzkriterium des Backlog-Elements erfüllt.
- [ ] Zugeordnete DIRs sind im Traceability-Nachweis aktualisiert.
- [ ] Code bzw. Modell ist überprüft und in den integrierten Stand übernommen.
- [ ] Relevante automatisierte oder manuelle Tests sind ausgeführt und Ergebnisse festgehalten.
- [ ] Einschränkungen, offene Punkte und gegebenenfalls KI-Unterstützung sind dokumentiert.
- [ ] Der integrierte Produktstand bleibt lauffähig, soweit der jeweilige Sprintstand dies ermöglicht.

## 4. Vorgeschlagene Arbeitspakete

Die Arbeitspakete sind ein Planungsgerüst, keine zusätzlichen DIRs. Das Team kann sie anhand des Backlogs umschneiden.

| ID | Arbeitspaket | Schwerpunkt | Erledigt, wenn … |
|---|---|---|---|
| WP1 | Domäne und Konfiguration | KID, Kanalparameter, Textdatei, Validierung, Initialisierung | Gültige Konfiguration wird eingerichtet; ungültige Eingaben und doppelte KIDs werden nachvollziehbar behandelt. |
| WP2 | Connect und Kanal-Lebenszyklus | Rollen-Handles, Owner, KID-Auflösung, C2a, C2b, Closing/Drain/Destroy | Zugriffsrechte und Kanalzustände sind spezifiziert und durch Tests abgedeckt. |
| WP3 | P1-Message-Queue | FIFO, SlotCount, SlotLen, NOWAIT, Send-/Receive-Ergebnisse | Queue-Grenzfälle, FIFO und Trunkierung sind geprüft; Tests decken die P1-Grenzen ab. |
| WP4 | Nachrichtenverarbeitung | Empfangszeit, Transportformat, Empfängerformat, Konvertierungsfehler | Eingangs- und Ausgabeformate sind festgelegt und die Konvertierung ist getestet. |
| WP5 | RTOS-Synchronisation und Performance | Parallelität, WAIT, Kanalisolation, S1-Benchmark | Plattformverhalten ist dokumentiert; Last- und Latenzmessung ist reproduzierbar. |
| WP6 | Protokollierung | R2a, R2b und gegebenenfalls R2c | Größenbegrenzung, Überschreiben bzw. Rotation sind implementiert und geprüft oder begründet zurückgestellt. |
| WP7 | P2-/P3-Erweiterungen | Multicast, variable Slotlänge, Authentisierung, Austausch | Umfang, Priorität, Ressourcenbedarf und Prüfnachweise jeder übernommenen Erweiterung sind festgehalten. |
| WP8 | Integration und Nachweis | Traceability, Review, Tests, Projektdokumentation | Alle DIRs haben einen Status, ein Arbeitspaket und einen Verifikationsnachweis oder eine begründete Einschränkung. |

## 5. Verifikationsplan

**Verifikation** beantwortet: „Wurde das System entsprechend den spezifizierten Anforderungen und dem Entwurf umgesetzt?“ Für jeden Nachweis sind mindestens DIR, Test-/Prüfmethode, Eingaben, erwartetes Ergebnis, Umgebung, Ergebnis, Datum und verantwortliche Person festzuhalten.

### Prüfmethoden

- [ ] Anforderungs- und Designreviews durchführen; DIR-Wortlaut und Prioritäten unverändert halten.
- [ ] UML-Modelle gegen die Designentscheidungen und DIR-Nachverfolgung prüfen.
- [ ] Unit-Tests für Konfiguration, Queue, Trunkierung, Zustände und Fehlercodes erstellen.
- [ ] Integrationstests für Connect, Send, Receive, Konvertierung und Zerstörung erstellen.
- [ ] Nebenläufigkeits- und Kanalisolationstests für mehrere Sender, Empfänger und Kanäle planen.
- [ ] Fehlerfälle prüfen: Queue voll/leer, ungültige Konfiguration, unbekannte KID, Ressourcenmangel, Closing und Trunkierung.
- [ ] Desktop-Tests von Prüfungen auf dem Ziel-RTOS trennen und beide Umgebungen dokumentieren.
- [ ] Für jedes P2-/P3-DIR festhalten, ob es umgesetzt, konzeptionell vorbereitet oder begründet zurückgestellt ist.

### Mindestnachweise für P1

| DIR-Gruppe | Geplanter Verifikationsnachweis |
|---|---|
| S1 | Benchmark mit dokumentiertem Zielsystem, Build, Nachrichtenlänge, Lastprofil und Messmethode. Mindestens 1000 Nachrichten/s und durchschnittliche Verarbeitung durch den Empfänger innerhalb 1 ms nach dem Senden nachweisen; keine Konformitätsbehauptung ohne Messung. |
| S2, S5a | Nebenläufigkeitstest bis zu den verfügbaren Systemressourcen; einen ausgelasteten Kanal parallel zu einem unabhängigen Kanal prüfen. |
| S3a, S4a, S4b | Eine produktive MPK-Instanz; getrennte Queue pro Kanal; eindeutige KID und Ablehnung von Duplikaten prüfen. |
| S5b, S7a | Zerstörungsrechte und Übergang `Active → Closing → Destroyed` prüfen; keine Enqueues nach Request; Drain vor Freigabe; genau ein registrierter Unicast-Empfänger. |
| I1, I3 | Initialisierung und Reinitialisierung mit gültiger, ungültiger und unvollständiger Textkonfiguration prüfen. |
| C1, C2a | Verbindungsrechte nach Rolle prüfen; Anfrage auf nicht initialisierte KID im P1-Standard ablehnen. |
| R1, R3a, R3b, R4a, R5, R6 | Zeitstempel und Konvertierung; FIFO-Senden/-Empfangen; NOWAIT; Queue voll/leer; sender- und empfangsseitige Trunkierung prüfen. |
| M1, M2a, M2b | FIFO, einmalige Entnahme, keine Rückgabe in den Slot und konfigurierte SlotCount-/SlotLen-Grenzen prüfen. |

## 6. Validierungsplan

**Validierung** beantwortet: „Löst der Prototyp das vorgesehene Problem für das Automatisierungssystem?“ Sie ergänzt die Verifikation durch repräsentative Nutzungsszenarien und Rückmeldung der vorgesehenen Nutzer bzw. des Projektteams.

- [ ] Mindestens ein Automatisierungsszenario mit Sendern, Empfänger, Kanälen und Fehlerfällen beschreiben.
- [ ] Szenario mit den tatsächlichen Nutzerabläufen durchspielen: konfigurieren, verbinden, senden, empfangen und Kanal geordnet schließen.
- [ ] Prüfen, ob Statusmeldungen zu Queue voll/leer und Trunkierung für aufrufende Anwendungen verständlich und ausreichend sind.
- [ ] Leistungsziel unter einem repräsentativen Nachrichten- und Nebenläufigkeitsprofil bewerten.
- [ ] Annahmen zu Transportformat, KID, Kanalkonfiguration, Empfängerformat und Ziel-RTOS mit dem Team klären.
- [ ] Review-Rückmeldungen und daraus resultierende Änderungen am Backlog dokumentieren.
- [ ] Im Sprintreview anhand eines lauffähigen Inkrements beurteilen, ob das Szenario erfüllt wird.

## 7. Entwurfsmuster und Singleton-Prüfung

Entwurfsmuster sind laut Praktikumsblatt zu kennzeichnen, im Architekturkontext zu erläutern und zu begründen. Für jedes eingesetzte Muster ist eine kurze Entscheidung mit Problem, Kontext, Konsequenzen, DIR-Bezug und Prüfnachweis festzuhalten.

- [ ] Für jedes vorgeschlagene Muster Anwendungsfall, Alternative und Konsequenzen dokumentieren.
- [ ] Facade, Abstract Factory und Scoped Locking nur übernehmen, wenn sie im konkreten Entwurf einen klaren Zweck erfüllen.
- [ ] Plattformadapter als Architekturmechanismus begründen und nicht ohne Prüfung als im Kurs behandeltes Muster ausgeben.
- [ ] Musterzuordnung mit Architekturdiagramm, Arbeitspaket und Tests verknüpfen.

### Singleton: Entscheidung ausdrücklich validieren

**S3a fordert genau eine MPK pro Softwaresystem. Singleton ist dafür ein möglicher Entwurf, aber selbst keine DIR.** Die Alternative – eine vom Anwendungskompositionspunkt besessene einzelne `MpkHost`-Instanz – ist ebenfalls zu prüfen.

- [ ] Nachweisen, wo und wie die Produktivintegration genau eine aktive MPK-Instanz sicherstellt.
- [ ] Globalen Singleton mit explizitem Instanzbesitz vergleichen: Testbarkeit, Initialisierungsreihenfolge, Fehlerbehandlung, Lebensdauer und Ressourcenkontrolle bewerten.
- [ ] S3b berücksichtigen: prüfen, ob der gewählte Ansatz einen geordneten Austausch im laufenden Betrieb ermöglicht, ohne Nachrichten unkontrolliert zu verlieren.
- [ ] Teststrategie festlegen: isolierte Tests sollen MPK-Instanzen aufbauen können, ohne einen globalen Zustand zurücksetzen zu müssen.
- [ ] Entscheidung dokumentieren: Singleton verwenden oder begründet verwerfen; keine Nutzung allein aufgrund des Musternamens.
- [ ] Bei Verwendung eines Singletons Thread-Sicherheit, Initialisierung, Herunterfahren, Fehlerzustände und Austausch explizit testen.

## 8. Dokumentation und Abschluss

- [ ] Sprintdokumentation aktuell halten.
- [ ] UML-Modelle und Begründungen im Designdokument synchron zum implementierten Stand halten.
- [ ] KI-Unterstützung nachvollziehbar dokumentieren: relevante Prompts und Ergebnisse, Nutzung, manuelle Änderungen und Funktionsprüfung.
- [ ] Finalen Produktstand anhand der DIR-Traceability bewerten; nicht nachgewiesene Anforderungen als Einschränkung benennen.
- [ ] Abschlussvortrag planen und Teambeiträge abstimmen. Vortragsspanne und Slot gemäß den widersprüchlichen Kursunterlagen mit der Lehrperson klären.

## Quellen und Abgrenzung

- `sekm-praktikum2026.pdf`, PDF-Seiten 1–6: Praktikumsanforderungen, Vorgehen und Abgabe.
- `Termine-SEKM-202627-20261003.pdf`, PDF-Seite 1: Zeitplan und organisatorische Angaben.
- Diese Checkliste ergänzt die Projektplanung. Empfehlungen und Teamentscheidungen sind keine zusätzlichen DIRs.
