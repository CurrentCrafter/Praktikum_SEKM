# Pattern-Beispiel: Scoped Locking

## Grundidee

Scoped Locking bindet das Sperren eines gemeinsam genutzten Betriebsmittels an den Gültigkeitsbereich eines Wächterobjekts. Beim Eintritt in den kritischen Abschnitt wird die Sperre erworben, beim Verlassen automatisch freigegeben – auch bei vorzeitigem Rücksprung oder Fehlerpfad.

**Vorlesungsquelle:** `sekm-pattern.pdf`, PDF p. 45–52.

## Einsatzbeispiel in der MPK

Sender und Empfänger greifen nebenläufig auf dieselbe Kanal-Queue zu. Eine Sperre pro Kanal schützt Zustandsprüfung und Queue-Operation. Die Sperre darf nicht global für alle Kanäle gelten: Eine volle oder stark belastete Queue soll andere Kanäle nicht blockieren.

**DIR-Bezug:** `S2` und `S5a` sowie Queue-Operationen `R4a`, `R3a` und FIFO-Regel `M1`. Quelle: `sekm-praktikum2026.pdf`, PDF p. 4 und 6.

## C++-Skizze

```cpp
class ScopedLock {
public:
    explicit ScopedLock(IChannelSync& sync) : sync_(sync) {
        sync_.lock();
    }

    ~ScopedLock() {
        sync_.unlock();
    }

private:
    ScopedLock(const ScopedLock&);
    ScopedLock& operator=(const ScopedLock&);
    IChannelSync& sync_;
};

SendResult Channel::send(const Message& message) {
    ScopedLock guard(queueSync_);
    if (state_ != ChannelState::Active) {
        return SendResult::Closing;
    }
    return queue_.tryPush(message);
}
```

Das Beispiel verwendet eine Plattform-Schnittstelle für die Sperre, statt eine Desktop-Mutex-Bibliothek vorauszusetzen. `tryPush` muss begrenzt und kurz sein. Aufruf von Dateiprotokollierung, blockierendem `WAIT` oder anderen langsamen Operationen unter derselben Sperre ist zu vermeiden.

## Vorteile und Grenzen

**Vorteile:** Fehlerhafte manuelle Freigabe auf einzelnen Rückgabepfaden wird vermieden; der kritische Abschnitt ist im Code sichtbar; kanalbezogene Sperren unterstützen Kanalisolation.

**Grenzen:** Das Muster verhindert keine Deadlocks durch falsche Sperrreihenfolge und macht einen zu großen kritischen Abschnitt nicht effizient. Eine Queue-Sperre darf beim blockierenden Warten nicht einfach gehalten werden; dafür braucht es eine mit dem RTOS abgestimmte atomare Warte-/Signal-Semantik.

**Prüfidee:** Nebenläufige Sender und Empfänger je Kanal testen; zusätzlich zeigen, dass Aktivität oder eine volle Queue auf Kanal A Operationen auf Kanal B nicht blockiert. Alle Fehler- und Rückgabepfade müssen die Sperre freigeben.
