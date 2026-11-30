# SEKM MPK – Use-Case-Diagramm (nur Prio 1)

> **Umfang:** Dieses Diagramm berücksichtigt ausschließlich die DIRs mit **Priorität 1**. P2- und P3-Anforderungen sind nicht dargestellt.

```mermaid
flowchart LR
    InitCaller["System / Initialisierungsgeber"]
    Sender["Sender"]
    Receiver["Empfänger"]
    RTOS["RTOS / Dateisystem"]

    subgraph MPK["Systemgrenze: Message Passing Komponente (MPK)"]
        Init(("MPK initialisieren / reinitialisieren<br/>I1"))
        ReadConfig(("Textkonfiguration lesen<br/>I3"))
        CreateChannel(("Kanäle mit eigener FIFO-Queue anlegen<br/>S4a, S4b, M2a, M2b"))
        Connect(("Mit KID verbinden<br/>C1, C2a, S7a"))
        Resolve(("KID prüfen, Zugriff nach Rolle vergeben;<br/>nicht initialisierte KID ablehnen<br/>C1, C2a"))
        Send(("Nachricht senden<br/>R4a"))
        Enqueue(("Nachricht in Kanal-Queue einstellen<br/>M1"))
        SendResult(("Übernahme / Queue voll / Trunkierung melden<br/>R5"))
        Receive(("Nachricht empfangen · NOWAIT<br/>R3a, R3b"))
        Deliver(("Empfangszeit ergänzen, FIFO entnehmen,<br/>ins Empfängerformat umwandeln und übergeben<br/>R1, R3a, M1"))
        ReceiveResult(("Leerstatus / unvollständigen Empfang melden<br/>R6"))
        Destroy(("Kanalzerstörung anfordern<br/>S5b"))
        Drain(("Neue Enqueues sperren, Queue leeren,<br/>danach Ressourcen freigeben<br/>S5b"))
    end

    InitCaller --> Init
    Sender --> Connect
    Receiver --> Connect
    Sender --> Send
    Receiver --> Receive
    Receiver --> Destroy
    RTOS --> ReadConfig

    Init -.->|«include»| ReadConfig
    Init -.->|«include»| CreateChannel
    Connect -.->|«include»| Resolve
    Send -.->|«include»| Enqueue
    Send -.->|«include»| SendResult
    Receive -.->|«include»| Deliver
    Receive -.->|«include»| ReceiveResult
    Destroy -.->|«include»| Drain

```

## Leseschlüssel

- Durchgezogene Pfeile verbinden externe Akteure mit Anwendungsfällen.
- `«include»` kennzeichnet einen notwendigen Teilablauf.
- Jede im Diagramm genannte DIR hat Priorität 1.
- Die Queue-Konfiguration umfasst `SlotCount` und `SlotLen`; für `M2b` gilt 1 Byte bis 1 kByte.
- Bei `S5b` darf die Zerstörung nur durch Empfänger oder MPK angefordert werden. Nach einer Anforderung werden keine neuen Nachrichten angenommen; die Queue wird erst nach Entnahme der letzten Nachricht freigegeben. Die MPK-interne Anforderung ist kein externer Akteur und daher nicht separat gezeichnet.

### Systemweite P1-Randbedingungen

- **S1:** mindestens 1000 Nachrichten/s; mittlere Verarbeitung innerhalb 1 ms.
- **S2:** parallele Sender/Empfänger nur durch Systemressourcen begrenzt.
- **S3a:** genau eine MPK pro Softwaresystem.
- **S5a:** Überlast eines Kanals beeinträchtigt andere Kanäle nicht.

Das Mermaid-Diagramm verwendet Flowchart-Notation, um Use-Case-Elemente darzustellen. Für das formale UML-Modell ist Visual Paradigm Enterprise vorgesehen.

**Quelle:** `sekm-praktikum2026.pdf`, DIRs auf PDF-Seiten 4–6.
