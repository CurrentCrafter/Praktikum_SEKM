# MPK: Singleton und Fassade

## Status und Geltungsbereich

**Entwurfsentscheidung:** Die MPK wird als Singleton bereitgestellt. Ihre öffentliche Schnittstelle wird zugleich als Fassade gestaltet. Dieses Dokument konkretisiert Instanzzugriff, externe Schnittstelle und Datenverträge; es ersetzt weder das formale UML-Modell in Visual Paradigm Enterprise noch die Implementierungs- und Testnachweise.

Singleton und Fassade erfüllen unterschiedliche Aufgaben:

- **Singleton** stellt für das Softwaresystem genau eine MPK-Instanz bereit (Bezug zu S3a).
- **Fassade** bietet den aufrufenden Komponenten wenige stabile Operationen und verbirgt Registry, Kanäle, Queues und Plattformdetails.

Die Muster können in derselben Klasse zusammenwirken. Die MPK-Fassade wird nicht mit ihren internen Modulen gleichgesetzt.

## Öffentliche Schnittstelle

Externe Komponenten sollen **Operationen, Werte und Ergebnisse** erhalten, nicht die internen MPK-Objekte. Insbesondere werden weder Queue-Referenzen noch veränderbare Kanalobjekte oder Registry-Zugriffe herausgegeben.

| Operation | Eingaben | Ergebnis / Sichtbarkeit |
|---|---|---|
| `instance()` | keine | Referenz auf die zentrale MPK-Fassade; erzeugt keine zweite MPK |
| `initialize(...)` | Konfiguration bzw. Konfigurationsquelle | Initialisierungsergebnis; Fehler und ungültige Konfiguration explizit melden |
| `connect(kid, role)` | KID und gewünschte Sender-/Empfängerrolle | opakes, rollenbeschränktes `ConnectionHandle` oder Verbindungsfehler |
| `send(handle, data, length)` | Sender-Handle und Transportdaten | Annahme-, Queue-voll- und Trunkierungsstatus gemäß R5 |
| `receive(handle, output, capacity)` | Empfänger-Handle und Ausgabepuffer | Nachrichtendaten und Status gemäß R6; NOWAIT liefert bei leerer Queue unmittelbar zurück |
| `requestDestroy(handle)` | berechtigter Empfänger-Handle oder MPK-interner Aufruf | Anforderung zum Schließen; tatsächliche Freigabe erst nach dem vorgeschriebenen Drain (S5b) |

Die Namen und konkreten Typen sind ein Entwurfsvorschlag, keine festgelegte Implementierungssignatur. Für Embedded-Portabilität kann die Nachrichtenschnittstelle mit Pufferzeiger und Länge statt einer Abhängigkeit von neueren Bibliothekstypen formuliert werden.

### Was Aufrufer sehen dürfen

- **KID** als symbolische Kanaladresse sowie die angeforderte Rolle.
- Ein **opakes Verbindungshandle**, über das die erteilten Rechte durchgesetzt werden.
- **Ergebniswerte** wie `QueueFull`, `Empty`, `AcceptedTruncated`, `ReceivedTruncated` und Fehler bei ungültigem Handle oder unbekannter KID.
- Bei Empfang die für den Aufrufer bestimmten Nutzdaten und die vereinbarten Empfangsmetadaten, etwa Empfangszeit und Trunkierungsstatus.

Das Handle ist kein direkter Zeiger auf einen Kanal. Es darf intern auf KID, Rolle und gegebenenfalls eine Generation verweisen; diese Repräsentation bleibt verborgen. Der konkrete Umgang mit Identität und Autorisierung nach C3 ist eine gesonderte offene Entscheidung, da C3 Priorität 3 hat.

## Grafische Übersicht

Das erste Diagramm zeigt die Schnittstellengrenze: Aufrufer sehen die Singleton-Fassade und Handles; Registry, Kanäle und Queues bleiben intern. Die Darstellung ist ein Architektur-Arbeitsentwurf, kein Ersatz für das formale UML-Modell.

```mermaid
flowchart LR
    subgraph Clients["Aufrufende Komponenten"]
        InitClient["Initialisierungsgeber"]
        Sender["Sender"]
        Receiver["Empfänger"]
    end

    subgraph MPK["MPK-Systemgrenze"]
        Facade["MpkFacade<br/>Singleton + öffentliche Fassade"]
        Registry["KID-Registry"]
        Generation["Aktive MPK-Generation"]
        ChannelA["Kanal A"]
        QueueA["FIFO-Queue A"]
        ChannelB["Kanal B"]
        QueueB["FIFO-Queue B"]
        Converter["Formatkonverter"]
        Logger["Protokollierung"]
        Sync["RTOS-Synchronisation<br/>pro Kanal"]

        Facade --> Generation
        Generation --> Registry
        Registry --> ChannelA
        Registry --> ChannelB
        ChannelA --> QueueA
        ChannelB --> QueueB
        ChannelA -.-> Converter
        ChannelA -.-> Logger
        ChannelA -.-> Sync
        ChannelB -.-> Sync
    end

    InitClient -->|initialize mit Konfiguration| Facade
    Sender -->|connect mit KID und Senderrolle| Facade
    Receiver -->|connect mit KID und Empfängerrolle| Facade
    Facade -->|opakes Handle| Sender
    Facade -->|opakes Handle| Receiver
    Sender -->|send mit Handle und Nachricht| Facade
    Receiver -->|receive mit Handle| Facade
```

Das zweite Diagramm zeigt einen typischen Nachrichtenweg. Das Handle wird bei `connect` ausgegeben und bei jedem Aufruf geprüft; die Aufrufer greifen nicht direkt auf Kanal oder Queue zu.

```mermaid
sequenceDiagram
    participant S as Sender
    participant F as Singleton-Fassade
    participant R as KID-Registry
    participant C as Kanal
    participant Q as FIFO-Queue
    participant E as Empfänger

    S->>F: connect(KID, Sender)
    F->>R: Kanal für KID auflösen
    R-->>F: Kanalreferenz intern
    F-->>S: opakes Sender-Handle
    E->>F: connect(KID, Empfänger)
    F->>R: Kanal und Owner-Status prüfen
    R-->>F: Kanalreferenz intern
    F-->>E: opakes Empfänger-Handle

    S->>F: send(handle, Daten, Länge)
    F->>F: Handle und Senderrolle prüfen
    F->>C: Nachricht kanalbezogen einstellen
    C->>C: Empfangszeit im Nachrichtenumschlag setzen (R1)
    C->>Q: Enqueue
    Q-->>C: Annahme- / Trunkierungsstatus
    C-->>F: Sende-Ergebnis
    F-->>S: SendResult (R5)

    E->>F: receive(handle, Puffer, Kapazität)
    F->>F: Handle und Empfängerrolle prüfen
    F->>C: NOWAIT-Empfang anfordern
    C->>Q: älteste Nachricht entnehmen
    alt Nachricht vorhanden
        Q-->>C: Nachricht und Metadaten
        C->>C: In Empfängerformat konvertieren (R1)
        C-->>F: Nutzdaten und Empfangsstatus
        F-->>E: ReceiveResult (R6)
    else Queue leer
        Q-->>C: Empty
        C-->>F: Empty
        F-->>E: sofortiges ReceiveResult (NOWAIT)
    end
```

## Initialisierung und Lebenszyklus

1. Der Anwendungseinstieg ruft `MPK::instance()` auf und erhält die eine Fassade.
2. Die Anwendung initialisiert diese Instanz mit der Konfiguration. `instance()` selbst lädt keine Konfiguration und führt keine RTOS-abhängigen Arbeitsschritte aus.
3. Die Fassade validiert die Konfiguration und veröffentlicht Kanäle erst, wenn deren Queues erfolgreich vorbereitet wurden. Fehler werden als Ergebnis zurückgegeben; halbfertige Kanäle werden nicht extern sichtbar.
4. Sender und Empfänger verbinden sich über KID und Rolle. Die Fassade prüft, ob der Kanal initialisiert ist und ob die angeforderte Rolle zulässig ist (C1, C2a, S7a).
5. Senden und Empfangen erfolgen ausschließlich über das Handle. Kanal- und Queue-Synchronisation bleiben intern und kanalbezogen.
6. Reinitialisierung und Herunterfahren müssen den Zustand der Handles und noch gepufferter Nachrichten explizit behandeln. Sie dürfen nicht durch ein stilles Löschen des Singleton-Zustands erfolgen.

Die Konstruktion beziehungsweise Initialisierung des Singleton muss für den gewählten C++-Compiler und das RTOS threadsicher sein. Die konkrete Technik – etwa statische Instanz oder kontrollierte Einmalinitialisierung – bleibt bis zur Festlegung der Zielplattform offen. Der Konstruktor bleibt für normale Aufrufer unzugänglich; Tests erhalten keine zusätzliche produktive MPK-Instanz.

## Geordneter Austausch und Handles

S3b verlangt eine geordnete Austauschbarkeit der MPK im Betrieb (Priorität 3). Dafür bleibt die **öffentliche Singleton-Fassade stabil**, während intern eine aktive MPK-Generation beziehungsweise ein konsistenter Satz aus Registry, Kanälen und Queues verwaltet wird. Ein Austausch ist kein zweites öffentliches Singleton.

Vorgeschlagener Ablauf:

1. Neue Konfiguration und Ressourcen vollständig vorbereiten.
2. Den Übergang koordinieren, sodass kein Kanal nach Beginn seines Schließens neue Nachrichten annimmt.
3. Für betroffene Kanäle Nachrichten gemäß der festgelegten Drain-Policy abarbeiten und Verbindungen kontrolliert erneuern oder als veraltet zurückweisen.
4. Die vorbereitete Generation konsistent aktivieren und erst danach nicht mehr benötigte Ressourcen freigeben.

Ein Generationstoken im opaken Handle kann verhindern, dass ein Handle aus einer alten Konfiguration versehentlich auf einen neuen Kanal mit derselben KID zugreift. Ob der Austausch für alle Kanäle atomar oder kanalweise erfolgt und welche Verfügbarkeit währenddessen garantiert wird, ist noch als Teamentscheidung zu dokumentieren. Das Praktikumsblatt präzisiert diese Semantik nicht.

## C++-Skizze

Die Skizze verdeutlicht die Schnittstellengrenze; sie ist kein implementierter oder getesteter Code:

```cpp
class MpkFacade {
public:
    static MpkFacade& instance();

    InitResult initialize(const MpkConfig& config);
    ConnectResult connect(KID kid, Role role);
    SendResult send(ConnectionHandle handle,
                    const unsigned char* data,
                    unsigned int length);
    ReceiveResult receive(ConnectionHandle handle,
                          unsigned char* output,
                          unsigned int capacity);
    DestroyResult requestDestroy(ConnectionHandle handle);

private:
    MpkFacade();
    MpkFacade(const MpkFacade&) = delete;
    MpkFacade& operator=(const MpkFacade&) = delete;

    // Registry, Kanäle, Queues und aktive Generation bleiben intern.
};
```

Kopieren und Zuweisen der Fassade sind ausgeschlossen, damit keine zweite Instanz durch Kopie entsteht. Die öffentliche Referenz erlaubt keinen Besitzwechsel. Für die tatsächliche C++-Version muss geprüft werden, welche Sprachmittel auf dem Ziel unterstützt werden.

## Entwurfsmuster und DIR-Bezug

| Muster / Entscheidung | Zweck | Bezug und Grenze |
|---|---|---|
| **Singleton** | Zentraler Zugriffspunkt auf genau eine MPK-Fassade | Unterstützt S3a; Singleton allein beweist keine Thread-Sicherheit und löst S3b nicht. |
| **Facade** | Einheitlicher, schmaler Vertrag für Init, Connect, Send, Receive und Zerstörungsanforderung | Bündelt die Schnittstelle; Zugriffsrechte und Queue-Verhalten müssen weiterhin durch Handles und Kanalimplementierung umgesetzt werden. |
| **Opaque Handle** (Schnittstellenentscheidung, kein hier behauptetes Kursmuster) | Rechtegebundener Zugriff, ohne interne Kanalobjekte freizugeben | C1, C2a, S7a und S5b; konkrete Identitätsprüfung für C3 bleibt offen. |
| **Interne Generation** | Kontrollierter Austausch hinter stabiler Fassade | Bereitet S3b konzeptionell vor; Verhalten bei laufenden Verbindungen ist noch festzulegen und zu testen. |

Die Fassade darf keine globale Sperre über Nachrichtenoperationen halten. Andernfalls könnten voneinander unabhängige Kanäle blockiert werden und S1/S5a gefährdet sein. Synchronisation und Warteschlangenverwaltung bleiben pro Kanal.

## Traceability und Nachweise

| DIR | Entwurfselement | Noch erforderlicher Prüf- oder Testnachweis |
|---|---|---|
| S3a (P1) | Eine nicht kopierbare Singleton-Fassade | Nebenläufige Zugriffe erzeugen keine zweite Instanz; Instanzzugriff und Initialisierungsfehler testen |
| C1, C2a (P1) | `connect(KID, Rolle)` mit rollenbeschränktem Handle | Unbekannte/nicht initialisierte KID und unzulässige Rolle werden abgelehnt |
| S7a (P1) | Empfängerregistrierung und Owner-Prüfung | Zweiter gleichzeitiger Unicast-Empfänger wird abgelehnt |
| R5, R6, M1 (P1) | Ergebnisobjekte der Fassade und interne FIFO-Queue | Queue voll/leer, FIFO, Entnahme und Sende-/Empfangstrunkierung testen |
| S5b (P1) | `requestDestroy` und interner Zustand `Closing` | Nach Close-Anforderung kein Enqueue; Freigabe erst nach Drain |
| S3b (P3) | Austausch einer internen Generation hinter stabiler Fassade | Austausch bei laufenden Verbindungen, Handle-Veraltung, Drain und Ressourcenaustausch gezielt testen |

**Quellen:** `sekm-praktikum2026.pdf`, DIRs S3a/S3b und S5b auf PDF p. 4, C1/C2a auf PDF p. 5, R5/R6 und M1 auf PDF p. 6. S7a steht auf PDF p. 4. Die DIRs begründen eine Instanzanforderung beziehungsweise Austauschbarkeit, schreiben aber nicht das Singleton-Muster oder die konkrete Fassade vor.
