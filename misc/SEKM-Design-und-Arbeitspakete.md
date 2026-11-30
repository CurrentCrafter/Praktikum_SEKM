# SEKM-MPK: Architekturentwurf, Arbeitspakete und DIR-Validierung

## Entwurfszusammenfassung

Die MPK stellt eine zentrale Fassade bereit und verwaltet voneinander unabhängige Kanäle. Jeder Kanal besitzt eine vorallokierte FIFO-Queue. Zugriffe erfolgen über rollenbeschränkte Verbindungs-Handles; RTOS-Funktionen werden über Adapter eingebunden. Die Umsetzung priorisiert zunächst P1 und ergänzt P2/P3 anschließend.

> **Status:** Architekturentwurf ohne Implementierung. Die Validierung ist ein systematischer Abgleich mit den DIRs, jedoch kein Nachweis durch Laufzeit- oder Performance-Tests.

## Architekturentscheidungen im Überblick

| Bereich | Entwurfsentscheidung |
|---|---|
| Einstieg | `MpkFacade`: schmale öffentliche Schnittstelle für Init, Connect, Send, Receive und Destroy |
| Instanz | Eine zentrale MPK-Fassade als Singleton; Details zu Lebenszyklus, Datenvertrag und Handles siehe [Singleton- und Fassadenentwurf](../Architektur/MPK-Singleton-und-Fassade.md) |
| Kanal | Eindeutige KID, eigener Zustand, eigene Queue und eigene Synchronisation |
| Queue | FIFO-Ring; Queue-Speicher bei Initialisierung reservieren, nicht während des Nachrichtenpfads allozieren |
| Zugriff | Typisierte Verbindungs-Handles mit Sender-/Empfängerrolle; Owner-Registrierung für Unicast |
| Plattform | Kleine Adapter-Interfaces für RTOS-Synchronisation, Uhr und Dateizugriff; Host-Fakes für Tests |
| Erweiterungen | Multicast, WAIT, Logging, beliebige Slotlänge, Authentisierung und geordneter Austausch als getrennte Erweiterungspakete |

## Iterativer Entwurfsprozess

### Runde 1 – Anforderungen und Entwurfszwänge

**Aus DIRs abgeleitet:** pro Kanal eigene Queue (S4a), Kanalisolation (S5a), FIFO und Abholregeln (M1), begrenzte Slotgrößen (M2a, M2b), mindestens 1000 Nachrichten/s (S1) und RTOS-Portabilität. P1 hat Vorrang vor P2/P3.

**Erste Hypothese:** eine gemeinsame zentrale Queue und ein globaler Mutex könnten die Implementierung vereinfachen.

**DIR-Prüfung:** verworfen. Eine gemeinsame Queue widerspricht S4a; ein globaler Hot-Path-Lock kann S5a verletzen und S1 gefährden.

### Runde 2 – Kanal- und Queue-Architektur

**Überarbeitet:** `ChannelRegistry` ordnet KIDs Kanälen zu; jeder Kanal besitzt genau eine Queue und eine eigene Synchronisation. Queue-Slots werden bei Kanalinitialisierung reserviert.

**DIR-Prüfung:** unterstützt S4a, S4b, S5a, M2a und M2b. Die Send-/Empfangspfade benötigen keine Queue-Speicherallokation pro Nachricht. Die Zielrate S1 bleibt bis zum Benchmark eine offene Verifikationsaufgabe.

### Runde 3 – Lebenszyklus und Fehlerbehandlung

**Überarbeitet:** Kanalzustände `Active → Closing → Destroyed`; die Übergänge werden gegen Enqueue serialisiert. Nach `Closing` lehnt der Kanal neue Send-Aufträge ab; bestehende Nachrichten werden geleert, bevor Queue und Kanal freigegeben werden. Send-/Receive-Ergebnisse transportieren Trunkierung und Leere-/Voll-Fehler explizit.

**DIR-Prüfung:** adressiert S5b, R5 und R6. Multicast wird nicht in den P1-Pfad hineingemischt; für P2 erhält es eine eigene Empfangsfortschrittsverwaltung.

### Runde 4 – RTOS-Portabilität und Testbarkeit

**Überarbeitet:** keine Abhängigkeit von einem bestimmten Desktop-Threading- oder Dateisystem-Framework. Die MPK verwendet kleine Interfaces; RTOS-Adapter und Test-Fakes implementieren dieselben Interfaces.

**DIR-Prüfung:** passt zur RTOS-Rahmenbedingung. WAIT wird über ein blockierendes OS-Ereignis/Semaphor umgesetzt, nicht durch Polling. Portabilität muss auf dem gewählten Ziel-RTOS noch geprüft werden.

### Runde 5 – Vollständigkeitsprüfung

Alle 33 DIR-Tags sind in der Traceability-Tabelle auf Design, Arbeitspaket und Prüfkriterium abgebildet. Nicht spezifizierte Multicast-, Reinitialisierungs- und Formatdetails sind als offene Entscheidungen markiert, nicht als Kursanforderungen ausgegeben.

## Use-Case-Diagramm

**Diagrammquelle:** [`../Architektur/MPK-Use-Cases.md`](../Architektur/MPK-Use-Cases.md). Dies ist ein detaillierter Use-Case-Arbeitsentwurf in Mermaid-Flowchart-Notation. Er bildet die MPK als Systemgrenze ab; das formale UML-Modell ist in Visual Paradigm Enterprise nachzuziehen. Anforderungsgrundlage: `sekm-praktikum2026.pdf`, PDF-Seiten 3–6.

### Iterative Prüfung

1. **Akteure von internen Modulen getrennt:** Externe Rollen sind Initialisierungsgeber, Sender, Empfänger und unterstützende RTOS-/Dateisystem- bzw. Berechtigungsquelle. `ChannelRegistry`, Queue und MPK-Lifecycle sind keine Akteure – sie liegen innerhalb der MPK-Systemgrenze.
2. **Pflichtverhalten von Varianten getrennt:** `<<include>>` steht für stets notwendige Teilabläufe (z. B. Sendestatus); `<<extend>>` markiert bedingte P2/P3-Varianten (WAIT, Multicast, C2b, C3, Logging, Austausch). C2a bleibt als P1-Standard sichtbar.
3. **DIR-Prüfung:** Alle P1-Funktionsgruppen I1, I3, C1, C2a, R1, R3a, R3b, R4a, R5, R6, S4a, S4b, S5b, S7a, M1, M2a und M2b sind im Diagramm vertreten. S1, S2, S5a und S6 sind als systemweite Qualitätsbedingungen notiert, nicht als Akteursziele.
4. **Erste Korrekturen:** Reinitialisierung ist nicht als „lösche alles und starte neu“ dargestellt; Zerstörung enthält Sperren neuer Enqueues und Drain vor Freigabe; NOWAIT ist der P1-Empfangspfad, WAIT nur eine P2-Erweiterung.

### Akteure und Umfang

| Akteur | Bedeutung / geprüfte Rechte |
|---|---|
| **System / Initialisierungsgeber** | Externes Softwaresystem, das Init, Reinit oder eine Konfigurationsänderung anfordert. Es ist kein menschlicher Administrator vorausgesetzt. |
| **Sender** | Verbindet sich mit KID und sendet; erhält Annahme-/Trunkierungsstatus. |
| **Empfänger** | Verbindet sich, empfängt und kann Kanalzerstörung beantragen. |
| **Kanal-Owner (Unicast)** | Spezialisierung des Empfängers; macht S7a sichtbar. Der konkrete Identitäts-/Autorisierungsmechanismus ist nicht festgelegt. |
| **RTOS / Dateisystem** | Unterstützender Akteur für Textdatei, Zeitstempel und blockierendes WAIT. |
| **Berechtigungsquelle** | Optionaler unterstützender Akteur für C3 (P3); keine konkrete Sicherheitslösung wird behauptet. |

### Vorläufige DIR-Abdeckung

| Use-Case-Gruppe | DIRs |
|---|---|
| Init, Konfiguration, Kanäle/Queues anlegen | I1, I3, I2a, I2b, S4a, M2a, M2b, M2c |
| Verbinden, KID-Auflösung, Rolle/Owner, Init-Policy | C1, C2a, C2b, C3, S4b, S7a |
| Senden und Queue-Status | R4a, R5, M1 |
| Empfangen, Zeit, Konvertierung, Status, WAIT | R1, R3a, R3b, R3c, R6, M1 |
| Logging und Rotation | R2a, R2b, R2c |
| Multicast | S7b, M1 |
| Zerstören / Austausch | S5b, S3b |
| Systemweite Randbedingungen | S1, S2, S5a, S6 |

### Offene Modellierungsentscheidungen

- Ist **„System / Initialisierungsgeber“** die richtige externe Rolle für den tatsächlichen Aufrufer von `InitUnit`, oder gibt es einen separaten Konfigurationsgeber?
- Soll der Use Case „Kanalzerstörung anfordern“ jedem registrierten Empfänger oder nur dem Kanal-Owner zugänglich sein? Die DIRs nennen Empfänger bzw. MPK, präzisieren die Rechte bei Multicast aber nicht.
- Bei Multicast: bekommen neu registrierte Empfänger bereits gepufferte Nachrichten oder nur künftige? Das bleibt offen und wird durch das Diagramm nicht vorweggenommen.

**Validierungsgrenze:** Diagramm und Abdeckung wurden gegen die DIR-Liste geprüft; Implementierungstests liegen nicht vor. Eine weitere Modellierungsiteration sollte zunächst die offenen Fragen zu Akteursrollen, Zugriffsrechten und Multicast klären.

## UML-Klassendiagramm: vorgeschlagene Softwaremodule

Das folgende Mermaid-Klassendiagramm ist der **prüfbare UML-Arbeitsentwurf in Markdown**. Für das formale Designdokument muss das Team das Modell in **Visual Paradigm Enterprise** nachziehen und dort mit Erläuterungen abgeben.

```mermaid
classDiagram
direction LR

class MpkFacade {
  +instance() MpkFacade
  +initialize(configPath)
  +connect(kid, role, identity)
  +send(handle, payload)
  +receive(handle, output, mode)
  +requestDestroy(handle)
}
class MpkGeneration {
  +generationId
  +state
}
class ConfigLoader {
  +load(path) MpkConfig
  +validate(config)
}
class ChannelRegistry {
  +find(kid) Channel
  +publish(channel)
  +removeWhenDrained(kid)
}
class ChannelFactory {
  +create(config) Channel
}
class Channel {
  +kid
  +state
  +send(payload) SendResult
  +receive(output, mode) ReceiveResult
  +beginClose()
}
class MessageQueue {
  +tryPush(envelope) SendResult
  +tryPop(receiver, output) ReceiveResult
  +isDrained() bool
}
class ConnectionHandle {
  +kid
  +role
  +identity
}
class MessageEnvelope {
  +transportBytes
  +length
  +receivedAt
  +senderTruncated
}
class IPlatformSync {
  <<interface>>
  +lock()
  +unlock()
  +waitForMessage()
  +signalMessage()
}
class IClock {
  <<interface>>
  +now()
}
class IFileAccess {
  <<interface>>
  +readText(path)
  +appendOrRotate(record)
}
class IMessageConverter {
  <<interface>>
  +convert(input, output)
}
class IMessageLogger {
  <<interface>>
  +record(envelope, outcome)
}
class RtosSyncAdapter
class HostTestSyncFake
class RtosFileAdapter
class HostTestFileFake

MpkFacade *-- "1" MpkGeneration : active generation
MpkFacade --> ConfigLoader
MpkFacade --> ChannelRegistry
MpkFacade --> ChannelFactory
ConfigLoader ..> IFileAccess
ChannelFactory ..> IPlatformSync : creates per-channel queue
ChannelRegistry o-- "0..*" Channel
Channel *-- "1" MessageQueue
Channel *-- "0..*" ConnectionHandle : registered access
MessageQueue *-- "0..*" MessageEnvelope
MessageQueue ..> IPlatformSync
Channel ..> IClock
Channel ..> IMessageConverter
Channel ..> IMessageLogger
IPlatformSync <|.. RtosSyncAdapter
IPlatformSync <|.. HostTestSyncFake
IFileAccess <|.. RtosFileAdapter
IFileAccess <|.. HostTestFileFake
```

### UML lesen

- `MpkFacade` stellt als Singleton die eine produktive MPK-Instanz bereit (S3a). Die öffentliche Fassade bleibt stabil; eine interne Generation kann für einen geordneten Austausch vorbereitet werden. Tests müssen den globalen Zustand kontrolliert isolieren.
- `ChannelRegistry` ist nur für KID-Suche und Lebenszyklus zuständig. Die Queue-Verarbeitung einer Nachricht läuft danach in der **jeweiligen Kanalinstanz**.
- `MessageQueue` besitzt ihre Slots. `MessageEnvelope` speichert Transportbytes, Empfangszeit und Trunkierungsmetadaten.
- `IPlatformSync`, `IClock` und `IFileAccess` sind Nähte zu Plattformfunktionen. Die konkrete RTOS-Implementierung ist ein Adapter, keine zusätzliche Drittanbieter-Abhängigkeit.
- `waitForMessage()` muss die Queue-Sperre atomar freigeben und beim Aufwachen erneut erwerben; die konkrete Adapter-Schnittstelle muss diese Bedingung abbilden, damit kein Wake-up zwischen Leerprüfung und Warten verloren geht.
- Converter und Logger sind interne Erweiterungspunkte; ihre konkreten Formate/Dateipolitiken müssen konfiguriert und getestet werden.

## Designentscheidungen

| ID | Entscheidung | Begründung / betroffene DIRs |
|---|---|---|
| **D1 – Singleton und Fassade** | `MpkFacade` ist die zentrale, nicht kopierbare Singleton-Instanz; sie bietet Init, Connect, Send, Receive und Zerstörungsanforderung. Kanäle und Queues bleiben verborgen. | Unterstützt S3a und kapselt interne Module. Für S3b bleibt die Fassade stabil und tauscht intern kontrolliert eine vorbereitete Generation aus. Testisolation und Thread-sicherer Lebenszyklus sind explizit zu prüfen. Details: [Singleton- und Fassadenentwurf](../Architektur/MPK-Singleton-und-Fassade.md). |
| **D2 – Registry und Kanalisolation** | Systemweite KID-Registry; jeder Kanal hat eigene Queue und eigene Queue-Synchronisation. Registry-Sperre nur für Finden/Veröffentlichen/Entfernen, nicht für Nachrichtentransfer. | Eindeutige IDs, Kanalisolation, kein kanalübergreifender Queue-Lock. S2, S4a, S4b, S5a. |
| **D3 – Handles und Zustandsautomat** | Connect gibt rollenbeschränkte Handles aus. Sender darf senden; registrierter Empfänger darf empfangen; Empfänger oder MPK dürfen Zerstörung anfordern. `Active → Closing → Destroyed`. | Zugriffskontrolle und Drain vor Freigabe. C1, C2a, S5b, S7a. Autorisierung wird als P3-Policy vorbereitet (C3). |
| **D4 – Vorallokierte FIFO pro Kanal** | Ringpuffer mit `SlotCount` Slots à `SlotLen`; Slots bei Initialisierung reservieren. Send kopiert höchstens `SlotLen` Transportbytes; keine Allokation im normalen Send-/Empfangspfad. | P1-Slotbereich 1 Byte–1 kByte; Queue voll wird explizit gemeldet. S1, S4a, S6, R3a, R3b, R4a, R5, R6, M1, M2a, M2b. |
| **D5 – Verarbeitung, Zeit und Logging** | Empfangszeit und Trunkierungsmetadaten im Envelope; Konverter wird über Kanalconfig gewählt. Logger ist separat und darf Queue-Sperren nicht halten. | Formatwandlung und Zeitstempel; Logging planbar ergänzen, ohne alle Kanäle zu serialisieren. R1, R2a, R2b, R2c, R6. |
| **D6 – Initialisierung als Transaktion** | Konfiguration lesen und vollständig validieren, Ressourcen/Queues vorbereiten, dann Registry veröffentlichen. Fehler lassen den bisherigen Zustand unverändert. C2a ist Standard; C2b pro Kanal aktivierbar. | Verhindert halbfertige Kanäle und doppelte KIDs. I1, I3, I2a, I2b, C2a, C2b, S4b. Reinitialisierung mit noch gefüllten/verbundenen Kanälen braucht eine Drain-Policy. |
| **D7 – Plattformnaht** | RTOS-Synchronisation, Uhr und Dateizugriff hinter kleinen Interfaces; Host-Test-Doubles implementieren dieselben Interfaces. | Portierbarkeit, deterministische Tests, WAIT ohne CPU-Polling. S1, S2, R3c, I3, R2a, R2b, R2c. |
| **D8 – P2/P3 getrennt ergänzen** | Multicast über Sequenz-/Empfangsfortschritt je registriertem Empfänger; WAIT über blockierendes Ereignis; konfigurierbare Autorisierungsrichtlinie; Logging-Rotation und geordneter Generationstausch separat. | Erweiterbarkeit ohne Komplexität in den P1-Sendepfad zu zwingen. S3b, S7b, C3, I2a, I2b, C2b, R2b, R2c, R3c, M2c. |

### Fehler- und Empfangsverträge

- **Senden:** `QueueFull` = nicht angenommen. `Accepted` oder `AcceptedTruncated` meldet, ob der Inhalt in voller Länge in den Slot passte (R5). Keine stille Kürzung.
- **Empfangen:** NOWAIT liefert sofort `Empty`, wenn nichts bereitsteht (R3b, R6). Empfang liefert außerdem Metadaten, falls die Nachricht bereits beim Sender gekürzt war oder in den Empfängerpuffer gekürzt werden musste (R6).
- **Entnahme:** Eine Nachricht wird pro Empfänger genau einmal konsumiert und nicht in ihren Slot zurückgelegt (M1). Bei Unicast gibt es einen registrierten Empfänger (S7a).
- **Schließen:** Der Übergang nach `Closing` und Enqueue werden pro Kanal synchronisiert. Nach erfolgreichem Close-Request wird kein neues Enqueue akzeptiert; Queue wird bis `isDrained()` geleert, dann Ressourcen freigeben (S5b).
- **Ressourcenmangel:** Initialisierung/Connect meldet einen Ressourcenfehler statt stiller Überallokation. Keine künstliche feste Kanalzahl; die effektive Grenze kommt aus dem verfügbaren RTOS-Speicher (S2).

## Arbeitspakete

Keine Zeit- oder Aufwandswerte sind geschätzt. Die Pakete sind eine mögliche Reihenfolge; Sprintzuschnitt entscheidet das Team.

| WP | Inhalt | DIR-Fokus | Abnahmekriterium |
|---|---|---|---|
| **WP1 – Domäne und Konfiguration** | KID, Kanalparameter, Textdatei, Validierung, initiale MPK-Instanz. | I1, I3, S3a, S4b; danach I2a, I2b | Gültige Datei erzeugt konfigurierte Kanäle; ungültige Datei liefert Fehler ohne halb veröffentlichte Konfiguration; doppelte KID wird abgelehnt. |
| **WP2 – Connect und Kanalzustand** | `ChannelRegistry`, Rollen-Handles, Owner-Registrierung, C2a-Policy, Closing/Drain/Destroy. | C1, C2a, S2, S4b, S5a, S5b, S7a; Erweiterungen C2b, C3 | Nicht initialisierte KID wird abgelehnt; Sender-/Empfängerrollen werden geprüft; Closing blockiert Enqueue; Kanal wird erst nach Drain entfernt; volle Queue eines Kanals blockiert einen anderen nicht. |
| **WP3 – P1-Message-Queue** | Vorallokierter Ringpuffer, FIFO, `SlotCount`/`SlotLen`, NOWAIT, Send-/Receive-Ergebnisse. | S4a, R3a, R3b, R4a, R5, R6, M1, M2a, M2b | FIFO-Test; Queue voll/leer korrekt; Sende- und Empfangstrunkierung sichtbar; entnommene Nachricht kommt nicht wieder; Grenzwerte 1 Byte und 1 kByte getestet. |
| **WP4 – Nachrichtenverarbeitung und Konvertierung** | Empfangszeit, Transportformat, Empfängerformat-Konverter und Längen-/Fehlervertrag. | R1, R5, R6 | Zeitstempel wird beim Empfang gesetzt; konfigurierte Konvertierung wird verwendet; Ausgangspuffer zu klein ergibt eindeutigen Trunkierungsstatus. |
| **WP5 – RTOS-Synchronisation und Performance** | RTOS-Adapter, Sperre und Ereignis pro Kanal, blockierendes WAIT, Parallelitäts- und Benchmarkläufe. | S1, S2, S5a, R3b, R3c | NOWAIT pollt nicht intern; WAIT blockiert bis Nachricht; Stresstest mehrerer Kanäle; reproduzierbarer Benchmark misst Durchsatz und mittlere Latenz gegen S1. |
| **WP6 – Protokollierung** | Empfangsprotokoll mit Zeit, Originalbytes und Fehlern; begrenzter Textspeicher und Dateischreiber. | R2a, R2b; R2c als Erweiterung | Bei Erreichen des Limits wird der älteste Eintrag gemäß konfigurierter Vorgabe überschrieben; Protokollierung blockiert keine Queue-Sperren; Rotation und Löschen der ältesten Datei für R2c separat testen. |
| **WP7 – P2-/P3-Erweiterungen** | Multicast-Empfangsfortschritt, variable Slotlänge, verzögerte Initialisierung, Authentisierungsadapter, sichere Reinitialisierung und Generationstausch. | S3b, S7b, I2a, I2b, C2b, C3, R2b, R2c, R3c, M2c | Für jede aktivierte Erweiterung eigener Test; keine Erfüllung vor Test und dokumentierter Grenze behaupten. Multicast-Join-/Leave-Semantik vor Implementierung festlegen. |
| **WP8 – Traceability & Systemnachweis** | DIR→Entscheidung→Code→Test-Matrix, Integration, Peer-Review, Ziel-RTOS- und Desktop-Prüfung. | alle DIRs | Kein DIR als erfüllt markieren ohne zugeordneten Test oder begründete Einschränkung; S1-Bericht enthält Zielhardware/Build, Nachrichtengröße, Lastprofil, Mittelwert und Messmethode. |

## DIR-Validierung: Anforderung, Design, Arbeitspaket und Prüfkriterium

Die Prüfkriterien sind **geplante Tests**, keine bereits bestandenen Tests. `D#` verweist auf die Designentscheidungen; `WP#` auf die Pakete oben.

| DIR | Design | WP | Geplante Validierung |
|---|---|---|---|
| S1 | D4, D7 | WP5, WP8 | Benchmark: ≥1000 msg/s und mittlere Verarbeitungslatenz ≤1 ms; Messumgebung dokumentiert. |
| S2 | D2, D7 | WP2, WP5 | Lasttest mit vielen parallelen Sendern/Empfängern bis Ressourcenlimit; keine künstliche feste Teilnehmerzahl. |
| S3a | D1 | WP1, WP8 | Produktiv-Kompositionspunkt stellt genau einen aktiven MPK-Host bereit. |
| S3b | D1, D8 | WP7 | Geordneter Austausch unter Last; keine verlorenen/duplizierten Nachrichten nach definierter Drain-Policy. |
| S4a | D2, D4 | WP2, WP3 | Zwei Kanäle haben getrennte Queue-Instanzen und unabhängige FIFO-Inhalte. |
| S4b | D2, D6 | WP1, WP2 | KID-Lookup eindeutig; doppelte KID bei Anlage wird abgewiesen. |
| S5a | D2, D7 | WP2, WP5 | Kanal A füllen/blockieren und parallel auf Kanal B senden/empfangen. |
| S5b | D3 | WP2 | Zerstörung vor Drain abgelehnt/aufgeschoben; nach Request kein Enqueue; Entfernen erst nach letzter Entnahme. |
| S6 | D4 | WP3 | Ressourcen nach Destroy freigegeben; Kapazitäts-/Allokationsfehler messbar; keine Queue-Slots dauerhaft ungenutzt reserviert. |
| S7a | D3 | WP2 | Zweiter Receiver-Connect für Unicast wird abgelehnt; nur Owner kann empfangen/Destroy anfordern. |
| S7b | D8 | WP7 | Zwei registrierte Receiver erhalten gleiche Nachrichten je einmal; Reclaim erst nach beiden; Join/Leave-Regel vorher festgelegt. |
| I1 | D1, D6 | WP1 | Initialisierung und Wiederinitialisierung mit gültiger/ungültiger Konfiguration testen. |
| I2a | D6 | WP1, WP7 | Kanal-Initialisierungsanfrage setzt Konfiguration um; Persistenz nur soweit implementiert dokumentieren. |
| I2b | D6 | WP1, WP7 | Neue Konfiguration wird gespeichert und kontrolliert aktiv; Altkanäle werden nicht mit Nachrichten zerstört. |
| I3 | D6, D7 | WP1 | Textdatei auf Zielplattform lesen; Parserfälle gültig, unvollständig und fehlerhaft testen. |
| C1 | D3 | WP2 | Sender-/Receiver-Verbindungen ergeben nur die je Rolle erlaubten Funktionen. |
| C2a | D3, D6 | WP2 | Anfrage auf nicht initialisierte KID wird abgelehnt. |
| C2b | D6, D8 | WP7 | Konfigurierte lazy-init erzeugt initialisierbaren Kanal; nicht initialisierbarer Kanal wird abgelehnt. |
| C3 | D3, D8 | WP7 | Autorisierungs-Policy verweigert nicht berechtigte Identität; P3-Umfang dokumentiert. |
| R1 | D5 | WP4 | Empfangszeit vorhanden; Transport→Receiver-Konvertierung gemäß Kanalconfig geprüft. |
| R2a | D5 | WP6 | Originalbytes, Empfangszeit und Fehlerfall im Log auffindbar. |
| R2b | D5 | WP6 | Begrenzte Textlogs: bei Grenzerreichung ältester Eintrag überschrieben. |
| R2c | D5, D8 | WP6, WP7 | JSON/XML-Rotation und Löschen der ältesten Datei bei Gesamtspeicherlimit. |
| R3a | D4 | WP3 | Empfang entnimmt Queue-Nachricht und übergibt sie an den Aufrufer. |
| R3b | D4 | WP3 | NOWAIT auf leerer Queue kehrt sofort mit `Empty` zurück. |
| R3c | D7, D8 | WP5, WP7 | WAIT-Thread blockiert ohne Polling und wird bei Enqueue geweckt. |
| R4a | D4 | WP3 | Gültiges Send wird in die Queue eingestellt und später FIFO-gerecht geliefert. |
| R5 | D4 | WP3 | Queue voll = nicht angenommen; Payload > SlotLen = angenommen mit Trunkierungsstatus. |
| R6 | D4, D5 | WP3, WP4 | Leerstatus, Sendertrunkierung und Empfängerpuffertrunkierung unterscheidbar. |
| M1 | D4, D8 | WP3, WP7 | FIFO, einmalige Entnahme, keine Rückgabe in den Slot; Multicast-Reclaim nach letztem Receiver. |
| M2a | D4 | WP1, WP3 | Unterschiedliche Kanäle starten mit unabhängig konfiguriertem SlotCount/SlotLen. |
| M2b | D4 | WP3 | SlotLen-Grenzen 1 Byte und 1 kByte sowie ungültige Werte testen. |
| M2c | D4, D8 | WP7 | Größere SlotLen akzeptiert, soweit verfügbare Systemressourcen reichen; Grenzfehler explizit. |

## Offene Entscheidungen vor der Implementierung

1. **Transportformat und Konvertierung:** konkrete Bytelayouts, Versionierung und Empfängerformate sind in den DIRs nicht definiert. `IMessageConverter` ist die Naht; Formate müssen vom Team festgelegt werden.
2. **Konfigurationsgrammatik:** I3 verlangt eine Textdatei, nicht ein konkretes Format. Vorschlag: kleines dokumentiertes `key=value`-Format, ohne externe Parser-Abhängigkeit. Bestätigen, bevor Konfigurationsdateien stabilisiert werden.
3. **Multicast-An- und -Abmeldung:** Erhalten neu registrierte Empfänger bereits gepufferte Nachrichten? Was passiert mit nicht abgeholten Nachrichten beim Abmelden? Für S7b und M1 vor WP7 festlegen.
4. **Reinitialisierung mit laufenden Kanälen:** Drain, Beibehaltung unveränderter Kanäle und KID-Wiederverwendung sind nicht genauer spezifiziert. Sichere Voreinstellung: alte Konfiguration nicht zerstören, solange sie nicht drainbar ist.
5. **Berechtigung (C3):** Identitätsquelle/Policy ist offen; P3-Schnittstelle vorsehen, aber keine Sicherheitswirkung behaupten, bevor sie umgesetzt und geprüft ist.
6. **Ziel-RTOS und Timing:** konkreter RTOS-Port, Prioritäten, Uhrauflösung und Messhardware fehlen. Daher kann S1 erst auf festgelegter Zielplattform belastbar beurteilt werden.

## Entwurfsmuster und Architekturmechanismen

| Muster oder Element | Einsatz | Begründung |
|---|---|---|
| **Facade** | `MpkFacade` | Verbirgt Registry, Queue und Plattformdetails hinter wenigen stabilen Operationen. |
| **Abstract Factory** | `ChannelFactory` | Erzeugt Queue/Channel passend zur Konfiguration und zum verfügbaren Ressourcenspeicher. |
| **Scoped Locking** | Registry und pro-Kanal-Queue | Sperren werden RAII-basiert gelöst; Fehlerpfade lassen Locks nicht versehentlich offen. |
| Plattformadapter (Architekturmechanismus) | RTOS-Synchronisation, Uhr und Dateizugriff | Plattformabhängige Funktionen bleiben austauschbar und mit Test-Doubles prüfbar. Diese Naht wird nicht ohne weitere Begründung als im Kurs behandeltes Entwurfsmuster klassifiziert. |

**Singleton-Entscheidung:** Das Team hat sich für eine Singleton-Fassade entschieden. Singleton ist eine Entwurfsentscheidung, keine zusätzliche DIR. Thread-sichere Initialisierung, kontrollierte Testisolation und Austausch einer internen Generation für S3b bleiben Implementierungs- und Prüfpunkte; Details stehen in [MPK-Singleton-und-Fassade.md](../Architektur/MPK-Singleton-und-Fassade.md).

**Active Object:** Ein Thread pro Kanal wird im Entwurf zunächst vermieden, da dadurch zusätzliche RTOS-Ressourcen gebunden würden. WAIT soll stattdessen mit einer blockierenden Betriebssystemfunktion ohne Polling realisiert werden.

## Quellen und Geltungsbereich

- `sekm-praktikum2026.pdf`, PDF-Seiten **1–6**: Aufgabe, Rahmenbedingungen und Abgabe; DIRs **S/I auf PDF p. 4**, **C/R auf PDF pp. 5–6**, **M auf PDF p. 6**.
- `AGENTS.md`, Abschnitte 5 und 10: Arbeitskontext, P1/P2/P3-Lesart und Vorgaben für Änderungen im Praktikumsordner.
- Dieses Dokument ist ein **Entwurfsvorschlag**. Es ergänzt keine DIRs und behauptet keine bereits erreichte Konformität.
- Bekannte Widersprüche bleiben offen: Teamgröße **4–8** im Praktikumsblatt vs. **höchstens 6** im Zeitplan; Abschlussvortrag **20–30 min inkl. Diskussion** vs. Zeitplan-Slot **15 + 10 min**. Praktikumsblatt: `sekm-praktikum2026.pdf`, PDF p. 1; Zeitplan: `Termine-SEKM-202627-20261003.pdf`, PDF p. 1. Vor Planung mit der Lehrperson klären.
