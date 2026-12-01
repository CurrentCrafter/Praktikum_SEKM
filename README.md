# SEKM-Praktikum: Message Passing Komponente

**Projektgruppe 5**

## Projektziel

Entwicklung einer Message Passing Komponente (MPK) in C++ als Middleware für ein verteiltes Automatisierungssystem auf einem eingebetteten Rechner mit RTOS.

## Kurzprofil

| Bereich | Vorgabe |
|---|---|
| Programmiersprache | C++ |
| Zielplattform | Embedded Computer mit RTOS und Multithreading |
| Verbindliche Anforderungen | Alle DIRs mit Priorität 1 |
| Leistungsziel | Mindestens 1000 Nachrichten pro Sekunde; der Empfänger kann eine Nachricht im Mittel innerhalb von 1 ms nach dem Senden verarbeiten |
| Vorgehen | SCRUM-inspirierte Sprints, Peer-Reviews und Integration am Sprintende |
| Abgabe | Sprintdokumentation, UML-Designdokument, lauffähiger Prototyp, Dokumentation des KI-Einsatzes und Abschlussvortrag |

## Dokumentation

- [Agent-Anweisungen](AGENTS.md): Fork- und Branch-Workflow, Repository-Landkarte und Arbeitsregeln.
- [SEKM auf einen Blick](misc/SEKM-auf-einen-blick.md): Kurzüberblick und DIR-Index.
- [Design und Arbeitspakete](misc/SEKM-Design-und-Arbeitspakete.md): Architekturentwurf, Arbeitspakete und DIR-Validierung.
- [Projekt-Checkliste](misc/ToDo.md): Scrum-inspirierter Ablauf, Arbeitspakete, Verifikations- und Validierungsplan sowie Singleton-Verifikation.
- [Pattern-Beispiele](Jonathan/README.md): Abstrakte Fabrik, Scoped Locking und Broker mit MPK-Bezug.
- [Praktikumsanforderungen](misc/Praktikums.md): Markdown-Extraktion des Praktikumsblatts.
- [Architektur](Architektur/): [Singleton- und Fassadenentwurf](Architektur/MPK-Singleton-und-Fassade.md) sowie detaillierter, vollständiger und P1-only-Use-Case-Arbeitsentwurf in Mermaid.
- Originalquelle: `../AAA - Lesung/sekm-praktikum2026.pdf`, PDF-Seiten 1–6.

## Begriffsverzeichnis

| Begriff | Bedeutung |
|---|---|
| **MPK** | Message Passing Komponente; die Middleware für den Nachrichtenaustausch im Softwaresystem. |
| **KID** | Kanal-ID; systemweit eindeutige symbolische Kennung eines Kanals, z. B. `sensor.temperature`. |
| **DIR** | Design Input Requirement; eine im Praktikumsblatt festgelegte Designanforderung. |
| **Kanal** | Verbindung mit eigener Nachrichtenwarteschlange; im Grundmodell senden mehrere Sender an genau einen Empfänger. |
| **FIFO** | First In, First Out; Nachrichten werden in der Reihenfolge ihrer Annahme entnommen. |
| **SlotCount / SlotLen** | Anzahl der Nachrichtenplätze einer Queue / maximale Länge eines einzelnen Platzes. |
| **RTOS** | Echtzeitbetriebssystem (*Real-Time Operating System*), das auf dem eingebetteten Zielsystem eingesetzt wird. |
| **NOWAIT / WAIT** | Empfang ohne Warten (Polling) / blockierender Empfang bis eine Nachricht verfügbar ist. |
| **Singleton** | Entwurfsmuster für eine zentral zugängliche einzelne Instanz; im Projekt für die MPK gewählt. |
| **Fassade** | Vereinfachte öffentliche Schnittstelle, die interne Komponenten und Details verbirgt. |
| **ConnectionHandle** | Opakes Verbindungshandle, über das die MPK den rollenbeschränkten Zugriff auf einen Kanal prüft. |

## Repository-Workflow

`main` ist der gemeinsame, überprüfte Stand. Direkte Änderungen auf `main` sind technisch möglich, werden aber nicht empfohlen. Änderungen an der To-do-Liste und an den übrigen Dokumenten sollen auf einem eigenen Branch vorbereitet und vor der Integration geprüft werden.

Beispiel für eine Änderung an der To-do-Liste:

```sh
git switch main
git switch -c docs/update-todo
# misc/ToDo.md bearbeiten
git diff --check
git diff
git add misc/ToDo.md
git commit -m "docs: update project todo"
```

Branch-Namen sollen den Zweck erkennen lassen, zum Beispiel `docs/...`, `feature/...` oder `fix/...`. Änderungen nach Möglichkeit über einen Pull Request integrieren; falls kein gemeinsames Remote eingerichtet ist, den Branch vor einem lokalen Merge im Team prüfen. Die Branch-Regel ist eine Arbeitsvereinbarung und derzeit keine technische Sperre für `main`.

## Technische und methodische Vorgaben

- UML-Entwurf mit Visual Paradigm Enterprise.
- Implementierung mit C++ und Visual Studio oder Visual Studio Code.
- Auf dem Zielsystem ausschließlich übliche C/C++-Laufzeitbibliotheken und Betriebssystemfunktionen verwenden, die bei einem RTOS verfügbar sind. Entwicklung und Tests dürfen auf einem Desktop erfolgen.
- Im ersten Sprint ein Grobdesign erstellen und wesentliche Entwurfsentscheidungen dokumentieren. Entwurfsmuster kennzeichnen und ihren Einsatz begründen.
- Während der Entwicklung einen lauffähigen Prototyp und ein aktuelles Projekt-Backlog anstreben; Code am Sprintende integrieren und testen.
- KI-Unterstützung ist zulässig. Relevante Prompts und Ergebnisse, manuelle Änderungen sowie die Überprüfung der Funktionsfähigkeit nachvollziehbar dokumentieren.
- Der Abschlussvortrag dauert laut Praktikumsblatt etwa 20–30 Minuten einschließlich Diskussion. Alle Teammitglieder stellen das Produkt vor, begründen und bewerten es.

## Projektstatus

Das Repository enthält derzeit Dokumentation und Architekturentwürfe. Implementierung, Build-System und Tests sind noch nicht angelegt; daher gibt es noch keine Build- oder Testkommandos.

## Prioritäten und offene Angaben

P1-Anforderungen müssen umgesetzt werden. P2-Anforderungen sollen, soweit es der Zeitrahmen erlaubt, umgesetzt werden. P3-Anforderungen müssen mindestens konzeptionell vorbereitet werden. Bei Auslegungsfragen ist das Original-PDF maßgeblich.

> **Vor der Planung klären:** Das Praktikumsblatt nennt Teams mit 4–8 Personen; der Zeitplan nennt höchstens 6 Personen pro Team. Für den Abschlussvortrag nennt das Praktikumsblatt 20–30 Minuten einschließlich Diskussion, während der Zeitplan einen Slot von 15 + 10 Minuten aufführt. Diese Angaben nicht eigenmächtig gleichsetzen; mit der Lehrperson klären. Quellen: `sekm-praktikum2026.pdf`, PDF p. 1; `Termine-SEKM-202627-20261003.pdf`, PDF p. 1.

## Quellen

Die Praktikumsanforderungen stammen aus `sekm-praktikum2026.pdf`, PDF-Seiten 1–6. Die Markdown-Datei ist eine Extraktion und ersetzt nicht den Wortlaut des Originals.
