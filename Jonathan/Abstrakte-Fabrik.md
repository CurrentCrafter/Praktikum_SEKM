# Pattern-Beispiel: Abstrakte Fabrik

## Grundidee

Eine Abstrakte Fabrik definiert Schnittstellen zum Erzeugen zueinander passender Produkte. Konkrete Fabriken liefern jeweils eine zusammengehörige Produktfamilie. Der Klient programmiert gegen die abstrakten Schnittstellen und kennt die konkreten Produktklassen nicht.

**Vorlesungsquelle:** `sekm-pattern.pdf`, PDF p. 20–26.

## Einsatzbeispiel in der MPK

Beim Initialisieren liest die MPK Kanalparameter wie KID, `SlotCount` und `SlotLen` aus der Konfiguration. Eine Fabrik kann für jeden Kanal passende Ressourcen erzeugen:

- eine FIFO-Queue mit den konfigurierten Grenzen;
- eine dazu passende Synchronisationsimplementierung.

Eine RTOS-Fabrik liefert die Zielsystemimplementierungen; eine Testfabrik kann dieselben Schnittstellen mit kontrollierbaren Test-Doubles bereitstellen. So bleibt die Kanalverwaltung unabhängig von konkreten Betriebssystemtypen. Die Queue-Ressourcen werden beim Aufbau des Kanals eingerichtet, nicht bei jeder Nachricht im Hot-Path.

**DIR-Bezug:** `I1` und `I3` (Initialisierung und Textdatei), `S4a` (eigene Queue pro Kanal) sowie `M2a` und `M2b` (`SlotCount` und `SlotLen`). `M2c` kann später als Erweiterung berücksichtigt werden. Quelle: `sekm-praktikum2026.pdf`, PDF p. 4 und 6.

## C++-Skizze

Die Skizze zeigt getrennte Produktfamilien für Synchronisation und Queue. Speicherverwaltung und konkrete RTOS-APIs sind bewusst nicht festgelegt.

```cpp
class IMessageQueue {
public:
    virtual ~IMessageQueue() {}
    virtual SendResult tryPush(const Message& message) = 0;
    virtual ReceiveResult tryPop(Message& message) = 0;
};

class IChannelSync {
public:
    virtual ~IChannelSync() {}
    virtual void lock() = 0;
    virtual void unlock() = 0;
};

class IChannelFactory {
public:
    virtual ~IChannelFactory() {}
    virtual IMessageQueue* createQueue(const ChannelConfig& config) = 0;
    virtual IChannelSync* createSync() = 0;
};

class RtosChannelFactory : public IChannelFactory {
public:
    IMessageQueue* createQueue(const ChannelConfig& config) override;
    IChannelSync* createSync() override;
};
```

Der `ChannelRegistry` oder `Channel` verwendet `IChannelFactory`, nicht `RtosChannelFactory` direkt. Bei der konkreten Umsetzung müssen Besitzer, Freigabe, Fehler beim Ressourcenmangel und etwaige feste Speicherpools definiert werden. Die Beispielsignaturen setzen `override` und virtuelle Destruktoren voraus; bei einer älteren Ziel-C++-Version sind die unterstützten Sprachmittel zu prüfen.

## Vorteile und Grenzen

**Vorteile:** Erzeugung und Nutzung werden entkoppelt; Queue und Synchronisation können als konsistente Familie ausgetauscht werden; Tests können Ressourcen kontrolliert ersetzen.

**Grenzen:** Bei nur einer Produktfamilie kann eine einfache Fabrik genügen. Eine Abstraktion darf keine unnötigen dynamischen Allokationen oder Laufzeitkosten in den Nachrichtenpfad bringen. Die Abstrakte Fabrik selbst garantiert weder korrekte Konfiguration noch DIR-Erfüllung.

**Prüfidee:** Für jede erzeugte Kanalressource prüfen, dass genau eine Queue mit den konfigurierten Grenzen entsteht; ungültige Parameter und Ressourcenmangel müssen als Fehler zurückgegeben werden. Die RTOS-Familie ist zusätzlich auf dem Zielsystem zu prüfen.
