# Pattern-Beispiel: Broker

## Grundidee

Das Broker-Muster vermittelt zwischen Klienten und angebotenen Diensten. Ein Klient fordert einen Dienst an; der Broker löst ihn auf, leitet die Anfrage weiter und gibt das Ergebnis zurück. In der Vorlesungsvariante gehören Client- und Server-Proxys zum Muster; der Broker unterstützt unter anderem Registrierung, Suche und Vermittlung.

**Vorlesungsquelle:** `sekm-pattern.pdf`, PDF p. 40–42.

## Einsatzbeispiel in der MPK

Die MPK kann im lokalen Prozess als Broker-Prinzip dienen: Sender und Empfänger adressieren einen Kanal über seine KID. Die zentrale Fassade prüft die Rolle, schlägt die KID in der Registry nach und vermittelt die Operation an den betreffenden Kanal. Die Teilnehmer benötigen dadurch keine direkte Referenz auf Kanalobjekte oder Queue-Implementierungen.

Die Verbindung kann ein opakes `ConnectionHandle` zurückgeben. Dieses repräsentiert die gewährte Rolle; Senden und Empfangen laufen danach über die MPK-Schnittstelle. Der Broker muss beim Connect eine nicht initialisierte KID gemäß P1-Standard ablehnen; optionale Initialisierung bei Connect wäre eine getrennte P2-Variante.

**DIR-Bezug:** `C1` (Verbindungsanfragen und eingeschränkter Zugriff), `C2a` (nicht initialisierte Kanäle ablehnen) und `S4b` (systemweit eindeutige KID). Quelle: `sekm-praktikum2026.pdf`, PDF p. 4–5.

## C++-Skizze

```cpp
ConnectResult MpkBroker::connect(KID kid, Role role) {
    Channel* channel = registry_.find(kid);
    if (channel == 0) {
        return ConnectResult::notInitialized();
    }

    if (!channel->allows(role)) {
        return ConnectResult::roleDenied();
    }

    return channel->registerConnection(role);
}

SendResult MpkBroker::send(ConnectionHandle handle,
                           const Message& message) {
    Channel* channel = resolveAndValidate(handle, Role::Sender);
    if (channel == 0) {
        return SendResult::invalidHandle();
    }
    return channel->send(message);
}
```

`resolveAndValidate` steht hier für interne Handle-Prüfung und Kanalauflösung; Registry- und Kanalzeiger werden nicht an den Aufrufer herausgegeben.

## Vorteile und Grenzen

**Vorteile:** Sender und Empfänger bleiben von der physischen Queue und internen Kanalobjekten entkoppelt; KID-Auflösung und Rollenprüfung erhalten einen zentralen Einstiegspunkt.

**Grenzen:** Dies ist ein **in-process Broker-Prinzip**, kein vollständiger verteilter Netzwerk-Broker. Es werden weder Ortstransparenz noch Protokoll-Marshalling oder Kommunikation über Prozessgrenzen behauptet. Ein globaler Lock über die Nachrichtenweiterleitung könnte `S1` und `S5a` gefährden; die Vermittlung muss daher nach kurzer KID-Auflösung kanalweise weiterarbeiten.

**Prüfidee:** Gültige KID und Rolle ergeben ein passendes Handle; unbekannte KID, falsche Rolle und veraltetes Handle werden abgelehnt. Zwei unterschiedliche KIDs müssen zu unabhängigen Kanälen und Queues führen.
