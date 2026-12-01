# Pattern-Beispiele für die MPK

Die drei folgenden Beispiele beziehen Entwurfsmuster auf konkrete Aufgaben der Message Passing Komponente (MPK). Sie sind Entwurfsskizzen und kurze C++-Beispiele, keine Implementierung und kein Nachweis der DIR-Erfüllung.

| Muster | Beispiel in der MPK | DIR-Bezug |
|---|---|---|
| [Abstrakte Fabrik](Abstrakte-Fabrik.md) | Zueinander passende Queue- und Synchronisationsressourcen beim Kanalaufbau erzeugen | I1, I3, S4a, M2a/b |
| [Scoped Locking](Scoped-Locking.md) | Kanal-Queue während Enqueue und Entnahme sicher sperren | S2, S5a, R3a, R4a, M1 |
| [Broker](Broker.md) | Verbindungsanfragen anhand der KID an den richtigen Kanal vermitteln | C1, C2a, S4b |

Die Muster sind nicht automatisch zusätzliche Anforderungen oder abschließend festgelegte Architekturentscheidungen. Ihre konkrete Verwendung muss im Gesamtentwurf begründet und durch passende Prüfungen abgesichert werden.
