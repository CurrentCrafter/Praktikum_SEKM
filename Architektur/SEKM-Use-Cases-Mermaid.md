# SEKM MPK – Use-Case-Diagramm (alle Prioritäten)

> **Umfang:** P1-Anwendungsfälle und ausgewählte P2-/P3-Erweiterungen. Randbedingungen wie Durchsatz und Kanalisolation stehen als Systembedingungen, nicht als Akteursziele.

```mermaid
flowchart LR
    Sender["Sender"]
    Receiver["Empfänger"]
    InitCaller["System / Initialisierungsgeber"]
    RTOS["RTOS / Dateisystem"]
    Auth["Berechtigungsquelle"]

    subgraph MPK["Systemgrenze: Message Passing Komponente (MPK)"]
        Init(("MPK initialisieren / reinitialisieren<br/>I1, I3 · P1"))
        ReadConfig(("Textkonfiguration lesen<br/>I3 · P1"))
        CreateChannels(("Kanal(e) mit eigener Queue anlegen<br/>S4a, M2a, M2b · P1"))
        ConfigChange(("Kanal-Konfiguration ändern / speichern<br/>I2a · P2, I2b · P3"))
        Connect(("Mit KID verbinden<br/>C1, C2a, S4b, S7a · P1"))
        ResolveKID(("KID prüfen, Zugriff nach Rolle vergeben;<br/>nicht initialisierte KID ablehnen<br/>C1, C2a · P1"))
        LazyInit(("Kanal bei Connect initialisieren<br/>C2b · P2"))
        Authorize(("Berechtigung prüfen<br/>C3 · P3"))
        Send(("Nachricht senden<br/>R4a, R5 · P1"))
        Enqueue(("In kanal-eigene FIFO-Queue einstellen<br/>M1 · P1"))
        SendResult(("Sende-Ergebnis melden<br/>R5 · P1"))
        Receive(("Nachricht empfangen · NOWAIT<br/>R1, R3a, R3b, R6 · P1"))
        Deliver(("Zeitstempeln, FIFO-entnehmen,<br/>konvertieren und übergeben<br/>R1, R3a, M1 · P1"))
        ReceiveResult(("Empfangs-Ergebnis melden<br/>R6 · P1"))
        Wait(("Bei leerer Queue blockierend warten<br/>R3c · P2"))
        Multicast(("Multicast-Empfänger registrieren<br/>S7b · P2"))
        Log(("Eingang protokollieren<br/>R2a, R2b · P2"))
        RotateLog(("Logdateien rotieren / Speicher begrenzen<br/>R2c · P3"))
        LargeSlots(("SlotLen über 1 kByte konfigurieren<br/>M2c · P2"))
        Destroy(("Kanalzerstörung anfordern<br/>S5b · P1"))
        Drain(("Neue Enqueues sperren, Queue leeren,<br/>Ressourcen freigeben<br/>S5b · P1"))
        Replace(("MPK geordnet im Betrieb ersetzen<br/>S3b · P3"))
    end

    InitCaller --> Init
    InitCaller --> ConfigChange
    Sender --> Connect
    Receiver --> Connect
    Sender --> Send
    Receiver --> Receive
    Receiver --> Destroy
    RTOS --> ReadConfig
    RTOS --> Wait
    RTOS --> Log
    Auth --> Authorize

    Init -.->|«include»| ReadConfig
    Init -.->|«include»| CreateChannels
    ConfigChange -.->|«extend»| Init
    Connect -.->|«include»| ResolveKID
    LazyInit -.->|«extend» C2b| Connect
    LazyInit -.->|«include»| CreateChannels
    Authorize -.->|«extend» C3| Connect
    Multicast -.->|«extend» S7b| Connect
    Send -.->|«include»| Enqueue
    Send -.->|«include»| SendResult
    Log -.->|«extend»| Send
    RotateLog -.->|«extend» R2c| Log
    Receive -.->|«include»| Deliver
    Receive -.->|«include»| ReceiveResult
    Wait -.->|«extend» R3c| Receive
    Destroy -.->|«include»| Drain
    Drain -.->|«extend» bei entfernten Kanälen| Init
    Replace -.->|«extend» S3b| Init
    LargeSlots -.->|«extend» M2c| CreateChannels

    classDef p1 fill:#fee2e2,stroke:#b91c1c,color:#111827
    classDef p2 fill:#fef3c7,stroke:#b45309,color:#111827
    classDef p3 fill:#e5e7eb,stroke:#6b7280,color:#111827
    class Init,ReadConfig,CreateChannels,Connect,ResolveKID,Send,Enqueue,SendResult,Receive,Deliver,ReceiveResult,Destroy,Drain p1
    class ConfigChange,LazyInit,Wait,Multicast,Log,LargeSlots p2
    class Authorize,RotateLog,Replace p3
```

**Leseschlüssel:** durchgezogen = Akteur beteiligt; `«include»` = immer benötigter Teilablauf; `«extend»` = bedingte Erweiterung. P1 ist rot, P2 gelb und P3 grau. S1 (≥1000 Nachrichten/s), S2 (Parallelität), S3a (eine MPK), S5a (Kanalisolation) und S6 (Ressourcen) sind Systembedingungen, keine eigenen Akteursziele.

Für die P1-only-Sicht siehe [SEKM-Use-Cases-P1.md](SEKM-Use-Cases-P1.md); der detaillierte UML-Arbeitsentwurf steht in [MPK-Use-Cases.md](MPK-Use-Cases.md).

**Quelle:** `sekm-praktikum2026.pdf`, DIRs auf PDF-Seiten 4–6. Die Diagramme sind Entwurfsdarstellungen; für das formale UML-Modell ist Visual Paradigm Enterprise vorgesehen.
