
# SEKM-Praktikum: Überblick

> **Aufgabe:** Entwicklung einer C++-Message-Passing-Komponente (MPK) für ein Embedded-System mit RTOS. Sender übermitteln Nachrichten über Kanäle mit eigener FIFO-Queue an registrierte Empfänger. Alle P1-Anforderungen sind verpflichtend; das Leistungsziel beträgt mindestens 1000 Nachrichten pro Sekunde.

## Architekturübersicht

```mermaid
flowchart LR
    S1[Sender 1] --> C[MPK / ConnectUnit]
    S2[Sender n] --> C
    C --> CH[Kanal · eindeutige KID]
    CH --> Q[(Eigene FIFO-Queue<br/>SlotCount × SlotLen)]
    Q --> R[Empfänger]
    CH -. Empfangszeit / optionales Logging .-> LOG[Log]
    INIT[InitUnit<br/>Konfiguration] --> C
```

**Begriffe:** MPK steht für *Message Passing Komponente*; KID bezeichnet die systemweit eindeutige *Kanal-ID*.

## Use-Case-Diagramme

Die Diagramme liegen getrennt im Unterordner [`../Architektur/`](../Architektur/):

- [Detaillierter UML-Arbeitsentwurf in Mermaid](../Architektur/MPK-Use-Cases.md)
- [Vollständige Mermaid-Übersicht](../Architektur/SEKM-Use-Cases-Mermaid.md)
- [P1-only-Mermaid-Diagramm](../Architektur/SEKM-Use-Cases-P1.md)

> **Hinweis:** Die folgende Tabelle fasst die DIRs zusammen und ersetzt nicht deren vollständigen Wortlaut. Tags und Prioritäten sind beibehalten. Quelle: `sekm-praktikum2026.pdf`, PDF-Seiten 3–6.

## Prioritäten

| Priorität | Bedeutung |
|:---:|---|
| **P1** | Muss umgesetzt werden |
| **P2** | Soll umgesetzt werden, soweit es der Zeitrahmen erlaubt |
| **P3** | Mindestens konzeptionell vorbereiten; möglichst umsetzen |

## DIR-Übersicht

### System

| Tag | Prio | Kurzfassung |
|---|:---:|---|
| **S1** | 1 | Durchsatz so hoch wie möglich; mindestens **1000 Nachrichten/s**; der Empfänger kann eine Nachricht im Mittel innerhalb von **1 ms nach dem Senden** verarbeiten. |
| **S2** | 1 | Beliebig viele nebenläufige Sender und Empfänger, nur durch Systemressourcen begrenzt. |
| **S3a** | 1 | Eine MPK pro Softwaresystem. |
| **S3b** | 3 | MPK im laufenden 24/7-Betrieb geordnet ersetzbar. |
| **S4a** | 1 | Jeder Kanal besitzt eine eigene Message Queue. |
| **S4b** | 1 | Systemweit eindeutige symbolische KID, beim Anlegen an den physischen Kanal gebunden. |
| **S5a** | 1 | Ein verstopfter Kanal darf Senden und Empfangen anderer Kanäle nicht beeinträchtigen. |
| **S5b** | 1 | Kanal erst nach Entnahme der letzten Nachricht zerstören; Zerstörung nur durch Empfänger oder MPK anfordern; nach Anforderung keine neuen Nachrichten einreihen. |
| **S6** | 2 | Speicherbedarf minimieren und ungenutzte Ressourcen früh freigeben; sukzessive Freigabe bevorzugen. |
| **S7a** | 1 | Unicast: genau ein nebenläufiger Empfänger pro Kanal, sofern als Besitzer registriert. |
| **S7b** | 2 | Multicast: mehrere registrierte Empfänger erhalten dieselben Nachrichten. |

### InitUnit

| Tag | Prio | Kurzfassung |
|---|:---:|---|
| **I1** | 1 | MPK initialisieren und reinitialisieren. |
| **I2a** | 2 | Kanal-Initialisierungsanfragen annehmen; Konfiguration optional speichern; Kanäle daraus einrichten. |
| **I2b** | 3 | Kanal-Reinitialisierungen annehmen, neue Konfiguration speichern und Kanäle neu einrichten. |
| **I3** | 1 | Initialisierungsdaten aus einer Textdatei lesen (z. B. XML, JSON oder Klartext). |

### ConnectUnit

| Tag | Prio | Kurzfassung |
|---|:---:|---|
| **C1** | 1 | Verbindungsanfragen von Sendern und Empfängern annehmen und passende, beschränkte Kanalzugriffe vergeben. |
| **C2a** | 1 | Nicht initialisierte Kanäle ablehnen. Pro Kanal ist **C2a oder C2b** konfigurierbar. |
| **C2b** | 2 | Nicht initialisierte Kanäle auf Anfrage initialisieren; nicht initialisierbare Kanäle ablehnen. Pro Kanal ist **C2a oder C2b** konfigurierbar. |
| **C3** | 3 | Nur berechtigte Sender und Empfänger verbinden. |

### RecvUnit (= Kanal)

| Tag | Prio | Kurzfassung |
|---|:---:|---|
| **R1** | 1 | Nachrichten annehmen, Empfangszeit ergänzen und das Transportformat konfigurationsabhängig ins Empfängerformat umsetzen. |
| **R2a** | 2 | Ursprüngliche Nachricht mit Empfangszeit und Ausnahmen protokollieren. |
| **R2b** | 2 | Textprotokoll begrenzen und konfigurieren; bei Erreichen des Limits den ältesten Eintrag überschreiben. |
| **R2c** | 3 | XML-/JSON-Dateiprotokoll mit konfigurierter Dateigröße; Dateien rotieren und bei Speicherlimit die älteste Logdatei löschen. |
| **R3a** | 1 | Nachrichten aus der Kanal-Queue entnehmen und dem Empfänger übergeben. |
| **R3b** | 1 | **NOWAIT/Polling:** älteste Nachricht holen; bei leerer Queue sofort weiterarbeiten. |
| **R3c** | 2 | **WAIT:** ohne CPU-Verbrauch auf die nächste Nachricht warten. |
| **R4a** | 1 | Nachrichten in die Kanal-Queue einstellen (Senden). |
| **R5** | 1 | Sender über die Übernahme informieren: mindestens Queue voll/nicht angenommen oder angenommen, aber auf *n* Bytes gekürzt. |
| **R6** | 1 | Empfänger über Vollständigkeit informieren: mindestens Queue leer, sendeseitig auf *n* oder empfangsseitig auf *m* Bytes gekürzt. |

### Message Queue

| Tag | Prio | Kurzfassung |
|---|:---:|---|
| **M1** | 1 | FIFO; nur Empfänger entnehmen; Nachricht löschen, wenn der letzte registrierte Empfänger sie erhalten hat; entnommene Nachricht nicht in ihren Slot zurücklegen. |
| **M2a** | 1 | `SlotCount` und `SlotLen` für jede Queue individuell konfigurierbar. |
| **M2b** | 1 | `SlotLen` von **1 Byte bis 1 kByte** konfigurierbar. |
| **M2c** | 2 | `SlotLen` beliebiger, nicht begrenzter Maximallänge konfigurierbar. |

## Rahmenbedingungen und Abgabe

### Technische Rahmenbedingungen

- **Ziel:** eingebetteter Computer mit RTOS und Multithreading.
- **Zulässige Grundlage:** übliche C/C++-Laufzeitbibliotheken und Betriebssystemfunktionen, die typischerweise in einem RTOS verfügbar sind. Desktop-Implementierung und -Tests sind erlaubt.
- **UML:** Entwurfswerkzeug laut Aufgabenstellung: Visual Paradigm **Enterprise**.
- **C++:** Entwicklung mit Visual Studio 20XX oder Visual Studio Code.
- Vorkonfigurierte Kanäle beim Initialisieren anlegen; Kanäle im laufenden Betrieb (re)konfigurieren, anlegen oder zerstören können.
- Nachrichten kommen im universellen Transportformat an; sie werden beim Empfang protokolliert, in der Queue gespeichert und beim Abruf ins Empfängerformat umgewandelt.

### Projektmappe

1. Stichwortartige **Sprint-Dokumentation**.
2. **UML-Modelle** der Softwarearchitektur samt Erläuterungen (Designdokument).
3. **Lauffähiger Prototyp**; Qualität vor Quantität.
4. **KI-Einsatz dokumentieren:** relevante Prompts und Ergebnisse, Verwendung und manuelle Änderungen sowie Nachweis der Funktionsprüfung.
5. **Abschlussvortrag:** ungefähr 20–30 Minuten einschließlich Diskussion; alle Teammitglieder stellen das Produkt vor, begründen und bewerten es.

### Vorgehen

- Erster Sprint: Grobdesign und kurze Dokumentation wesentlicher Designaspekte.
- Entwurfsmuster sichtbar kennzeichnen, im Architekturkontext erläutern und begründen.
- Feinentwurf, Implementierung und Test SCRUM-inspiriert in Sprints; Prototyp lauffähig und Backlog aktuell halten.
- Regelmäßige Peer-Reviews mit wechselnden Personenkonstellationen; am Sprintende Code integrieren und testen.

**Muster aus der Vorlesung als mögliche Kandidaten, keine zusätzlichen DIRs:** Facade, Broker, Publisher-Subscriber, Active Object, Scoped Locking, Singleton, Abstract Factory.

## Vor der Planung zu klärende Angaben

| Thema | Praktikumsblatt | Zeitplan | Umgang |
|---|---|---|---|
| Teamgröße | 4–8 Personen | höchstens 6 Personen | Lehrperson fragen; nicht selbst auflösen. |
| Abschlussvortrag | ca. 20–30 min inkl. Diskussion | 15 + 10 min Slot | Inhalt und Zeitslot unterscheiden; vor Planung bestätigen. |

Quellen: `sekm-praktikum2026.pdf`, PDF p. 1; `Termine-SEKM-202627-20261003.pdf`, PDF p. 1.

## Quelle

`sekm-praktikum2026.pdf`, PDF-Seiten **1–6**. Diese Seite ist eine visuelle Kurzfassung; bei Auslegung und Wortlaut gilt das Original. Die Zuordnung der Logikmodule zu separaten Softwaremodulen bleibt laut Aufgabenstellung der gewählten Architektur überlassen.
