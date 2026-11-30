# MPK: UML-Use-Case-Arbeitsentwurf

Dieses Dokument enthält den detaillierten Use-Case-Arbeitsentwurf in Mermaid-Notation. Es bildet die MPK als Systemgrenze ab. Für das formale UML-Modell ist der Entwurf in Visual Paradigm Enterprise nachzuziehen.

```mermaid
flowchart LR
    Initializer["System / Initialisierungsgeber"]
    Sender["Sender"]
    Receiver["Empfänger"]
    Owner["Kanal-Owner (Unicast)"]
    Platform["RTOS / Dateisystem"]
    AuthProvider["Berechtigungsquelle"]
    Owner -.->|Spezialisierung| Receiver

    subgraph MPK["Systemgrenze: Message Passing Komponente (MPK)"]
        Init(("MPK initialisieren<br/>P1 · I1"))
        Reinit(("MPK reinitialisieren<br/>P1 · I1"))
        Config(("Textkonfiguration lesen und validieren<br/>P1 · I3"))
        Create(("Vorkonfigurierte Kanäle mit eigener Queue anlegen<br/>P1 · S4a, M2a, M2b"))
        LargeSlots(("SlotLen beliebiger Größe konfigurieren<br/>P2 · M2c"))
        ConfigChange(("Kanal-Konfiguration ändern / persistieren<br/>P2 · I2a; P3 · I2b"))
        Connect(("Mit KID verbinden und rollenbeschränkten Zugriff erhalten<br/>P1 · C1, C2a, S4b, S7a"))
        ResolveKID(("KID prüfen, Rollenrechte vergeben und nicht initialisierte KID ablehnen<br/>P1 · C1, C2a"))
        LazyInit(("Fehlenden Kanal bei Connect initialisieren<br/>P2 · C2b"))
        Authorize(("Berechtigung prüfen<br/>P3 · C3"))
        Send(("Nachricht senden<br/>P1 · R4a, R5"))
        Enqueue(("In kanal-eigene FIFO-Queue einstellen<br/>P1 · S4a, M1"))
        SendResult(("Sende-Ergebnis melden<br/>P1 · R5"))
        Log(("Eingang protokollieren<br/>P2 · R2a, R2b"))
        RotateLog(("Logdateien rotieren und Speicher begrenzen<br/>P3 · R2c"))
        Receive(("Nachricht empfangen (NOWAIT)<br/>P1 · R1, R3a, R3b, R6"))
        Deliver(("Zeitstempeln, FIFO-entnehmen, konvertieren und übergeben<br/>P1 · R1, R3a, M1"))
        ReceiveResult(("Empfangs-Ergebnis melden<br/>P1 · R6"))
        Wait(("Bei leerer Queue blockierend warten<br/>P2 · R3c"))
        Multicast(("Zusätzliche Empfänger für Multicast registrieren<br/>P2 · S7b"))
        DestroyRequest(("Kanalzerstörung anfordern<br/>P1 · S5b"))
        DrainDestroy(("Neue Enqueues sperren, Queue leeren und freigeben<br/>P1 · S5b"))
        Replace(("MPK geordnet im Betrieb ersetzen<br/>P3 · S3b"))
    end

    Initializer --> Init
    Initializer --> Reinit
    Initializer --> ConfigChange
    Sender --> Connect
    Receiver --> Connect
    Sender --> Send
    Receiver --> Receive
    Receiver --> Wait
    Receiver --> Multicast
    Receiver --> DestroyRequest
    Owner --> DestroyRequest
    Platform --> Config
    Platform --> Wait
    Platform --> Deliver
    Platform --> Log
    Platform --> RotateLog
    AuthProvider --> Authorize

    Init -.->|«include»| Config
    Init -.->|«include»| Create
    Reinit -.->|«include»| Config
    Reinit -.->|«include»| Create
    ConfigChange -.->|«extend»| Reinit
    Replace -.->|«extend» S3b| Reinit
    DrainDestroy -.->|«extend» bei entfallenden Kanälen| Reinit
    LargeSlots -.->|«extend» M2c| Create
    Connect -.->|«include»| ResolveKID
    LazyInit -.->|«extend» C2b| Connect
    LazyInit -.->|«include»| Create
    Authorize -.->|«extend» C3| Connect
    Multicast -.->|«extend» S7b| Connect
    Send -.->|«include»| Enqueue
    Send -.->|«include»| SendResult
    Log -.->|«extend»| Send
    RotateLog -.->|«extend» R2c| Log
    Receive -.->|«include»| Deliver
    Receive -.->|«include»| ReceiveResult
    Wait -.->|«extend» R3c| Receive
    DestroyRequest -.->|«include»| DrainDestroy

    classDef p1 fill:#fee2e2,stroke:#b91c1c,color:#111827
    classDef p2 fill:#fef3c7,stroke:#b45309,color:#111827
    classDef p3 fill:#e5e7eb,stroke:#6b7280,color:#111827
    class Init,Reinit,Config,Create,Connect,ResolveKID,Send,Enqueue,SendResult,Receive,Deliver,ReceiveResult,DestroyRequest,DrainDestroy p1
    class LargeSlots,ConfigChange,LazyInit,Wait,Multicast,Log p2
    class Authorize,RotateLog,Replace p3
```

## Leseschlüssel

- Durchgezogene Pfeile verbinden Akteure mit Anwendungsfällen.
- `«include»` bezeichnet einen notwendigen Teilablauf; `«extend»` bezeichnet eine bedingte Erweiterung.
- P1 ist rot, P2 gelb und P3 grau dargestellt.
- S1, S2, S3a, S5a und S6 sind systemweite Qualitäts- und Architekturbedingungen, keine Akteursziele.
- Die kompakte Gesamtübersicht steht in [SEKM-Use-Cases-Mermaid.md](SEKM-Use-Cases-Mermaid.md); die P1-only-Fassung in [SEKM-Use-Cases-P1.md](SEKM-Use-Cases-P1.md).

**Quelle:** `sekm-praktikum2026.pdf`, DIRs auf PDF-Seiten 4–6. Der Entwurf wurde gegen die DIRs abgeglichen, aber nicht implementiert oder in Visual Paradigm modelliert.
