logo: SEKM | Praktikum SEKM: Message Passing Komponente mit C++ | Prof. Dr.-Ing. Stefan Kreiser | WS 2026/27

----

Als Beispiel für eine in verteilten automatisierungstechnischen Softwaresystemen essentielle Middleware sollen Sie eine Message Passing Komponente entwickeln. Die Anforderungen (Design Input Requirements, DIRs) für diese Komponente sind nachfolgend tabellarisch aufgelistet und hinsichtlich ihrer Wichtigkeit für die Komponente priorisiert. Für die Prioritäten gilt:

Prio 1: Anforderung muss realisiert werden.

Prio 2: Anforderung soll realisiert werden, soweit dies im vorgegebenen Zeitrahmen möglich ist.

Prio 3: Die Software muss zumindest konzeptionell auf eine zukünftige Realisierung der Anforderung vorbereitet sein. Im optimalen Fall sollte die Anforderung realisiert werden.

Das Softwaredesign ist mit Hilfe der UML (Unified Modelling Language) zu erstellen. Als Entwurfswerkzeug soll VPUML von Visual Paradigm in der **Enterprise Version** genutzt werden. Nur hier ist die Funktionalität Round-Trip-Engineering freigeschaltet. Die Implementierung soll mit Hilfe der Entwicklungsumgebung Visual Studio 20XX oder Visual Studio Code unter C++ erfolgen. Download-Links auf die entsprechenden Softwareentwicklungswerkzeuge finden Sie unter „Weblinks“ im ILU-Kursordner.

## **1 Ablauf des Projektpraktikums**

Das Projektpraktikum wird in Teams zu 4-8 Personen durchgeführt. Jedes Projektteam bestimmt eine Person, die die Projektkoordination für das Team übernimmt.

Zur Diskussion der Aufgabenstellung untereinander und mit dem Lehrpersonal stehen Ihnen im Semester drei festgelegte Termine zur Verfügung (siehe Semesterzeitplan). An diesen Terminen sollen Sie Ihr Aufgabenverständnis und Ihren Projektstand im Team in Form kurzer Projektreviews darstellen und offene Fragen klären. Die Entwicklung erfolgt unter Ihrer eigenen zeitlichen und inhaltlichen Organisation. Es besteht keine Pflicht zur Anwesenheit an den definierten Terminen, jedoch beantwortet das Lehrpersonal Fragen nur während dieser Termine.

Den Abschluss des Projekts bildet ein ca. 20-30 min Projektvortrag (inkl. Diskussion), in dem **alle Teammitglieder** gemeinsam ihr Softwareprodukt im letzten Fertigstellungszustand vorstellen, begründen und bewerten.

## **2 Rahmenbedingungen**

Die nachfolgenden DIRs sind **unvollständig**, sie skizzieren nur die prinzipiellen Anforderungen an die zu realisierende Message Passing Komponente. Daher sollen Sie die Programmierung in Anlehnung an das Vorgehensmodell SCRUM agil in mehreren Sprints durchführen und regelmäßige Peer-Reviews über Ihre Arbeitsergebnisse abhalten. Achten Sie dabei auf wechselnde Personenkonstellationen! Der erstellte Programmcode soll am Ende des Sprints integriert und getestet werden.

Im ersten Sprint erstellen Sie ein Grobdesign Ihrer Softwarearchitektur und dokumentieren die wesentlichen Designaspekte kurz. Stützen Sie Ihre Entwicklung auf Entwurfsmuster. Die verwendeten Muster sind zu kennzeichnen, die Verwendung in Ihrer Softwarearchitektur ist stichwortartig schriftlich zu erläutern und zu begründen<sup>1</sup>.

Das entstehende Designdokument ist Bestandteil Ihres Arbeitsergebnisses.

Feinentwurf, Implementierung und Test erfolgen nach SCRUM, damit Sie möglichst jederzeit über einen lauffähigen Prototypen Ihrer Software und ein aktuelles Projekt-Backlog verfügen. Sie dürfen für diese Schritte KI zur Unterstützung nutzen, wenn Sie nachvollziehbar dokumentieren, wie Sie mit Unterstützung der KI zu Ihrem Ergebnis gelangt sind.

----

<sup>1</sup> Z.B. im Grobdesign, im Feindesign, im Programmcode

| icon: logo Praktikum SEKM: Message Passing Komponente mit C++ | Prof. Dr.-Ing. Stefan Kreiser | WS 2026/27

----

Ihre abschließende Projektmappe soll Folgendes enthalten:

* Stichwortartige Dokumentation der durchgeführten Sprints. Sinnvoll ist die Nutzung des Dokumentationstemplates (Excel-Datei) aus dem Kurs Projektleitung.
* UML-Modelle Ihrer Softwarearchitektur inkl. Erläuterungen (Designdokument, s. o.).
* Lauffähiger Prototyp (Umsetzung der DIRs soweit zeitlich möglich, Qualität vor Quantität). Dokumentation der mit Unterstützung von KI generierten Anteile des Prototyps (relevante Prompts und deren Ergebnisse, Hinweise zur Verwendung / manuellen Modifikation der Ergebnisse, Dokumentation der Überprüfung der Funktionsfähigkeit der Ergebnisse)
* Abschlussvortrag zum Projekt.

2

logo: SEKM | Praktikum SEKM: Message Passing Komponente mit C++ | Prof. Dr.-Ing. Stefan Kreiser | WS 2026/27

----

## **3 Überblick**

Nachfolgendes **Prinzipbild** beschreibt die Message Passing Komponente (MPK), die in einem verteilten Softwaresystem auf einem **embedded Computer** zum Einsatz kommen soll. Die Anforderungen an die einzelnen Teilkomponenten (Units) sind den DIRs zu entnehmen.

flow_chart: block diagram of message channels and queues

```mermaid
flowchart TD
    A["Init Unit"]
    B["Connect Unit"]
    C["SlotCount"]
    D["SlotLen"]
    E["Slot #n1"]
    F["Message Queue 1"]
    G["Slot #1"]
    H["Message Channel 1"]
    I["Message Queue 2"]
    J["Message Channel 2"]
    K["Message Queue n"]
    L["Message Channel n"]
    M["LogFile"]
    A --> B
    B <--> H
    B <--> J
    B <--> L
    H --> J
    J --> L
    H --> M
    J --> M
    L --> M
```

Prinzipbild der MPK mit internen Units

### **Erläuterungen:**

* Die MPK wird auf Anforderung des Softwaresystems initialisiert bzw. reinitialisiert (InitUnit).
* Es bestehen Echtzeitanforderungen zur Laufzeit der Applikationen, die die MPK nutzen. Alle **vorkonfigurierten** Nachrichtenkanäle (Message Channels) sollen daher zum Zeitpunkt der Initialisierung der Komponente angelegt werden. Zudem soll es möglich sein, beliebige Nachrichtenkanäle im laufenden Betrieb zu (re)konfigurieren, anzulegen oder zu zerstören (vgl. ConnectUnit).
* Grundsätzlich wirkt ein Nachrichtenkanal als N:1-Verbindung, d.h. beliebig viele Sender benachrichtigen jeweils genau einen Empfänger. Erweiterungen siehe DIRs.
* Alle eingehenden Nachrichten (Messages) werden von der MPK in einem universellen Systemformat (Transportformat) erwartet, beim Empfang protokolliert, in einer Message Queue gespeichert und, bei Abruf durch den Empfänger, in das spezifisch für den Empfänger aufbereitete Nachrichtenformat umgesetzt.
* Bei Einrichtung einer Message Queue werden die konfigurierte Anzahl und Länge der Slots berücksichtigt.

3

logo: SEKM | Praktikum SEKM: Message Passing Komponente mit C++ | Prof. Dr.-Ing. Stefan Kreiser | WS 2026/27

----

## 4 DIRs

### 4.1 System

<table>
  <thead>
    <tr>
      <th>Tag</th>
      <th>prio</th>
      <th>Eigenschaft</th>
      <th>Leistungsdaten</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>S1</td>
      <td>1</td>
      <td>Durchsatz</td>
      <td>So hoch wie möglich. Mindestens jedoch 1000 Nachrichten pro Sekunde.
D.h. im Mittel muss der Empfänger eine Nachricht spätestens 1ms
nachdem der Sender sie abgesendet hat verarbeiten können.</td>
    </tr>
    <tr>
      <td>S2</td>
      <td>1</td>
      <td>Nutzung</td>
      <td>Nutzung durch eine beliebige, d.h. nur durch Systemressourcen
beschränkte Anzahl an nebenläufigen Sendern und Empfängern.</td>
    </tr>
    <tr>
      <td>S3a</td>
      <td>1</td>
      <td>Anzahl</td>
      <td>Eine Message Passing Komponente (MPK) im Softwaresystem.</td>
    </tr>
    <tr>
      <td>S3b</td>
      <td>3</td>
      <td>24/7</td>
      <td>Die MPK kann im laufenden Betrieb geordnet ersetzt werden (z. B. zur
Fehlerbereinigung oder Funktionserweiterung).</td>
    </tr>
    <tr>
      <td>S4a</td>
      <td>1</td>
      <td>Aufbau
Kanäle</td>
      <td>Jeder Kanal enthält eine eigene Message Queue um die Nachrichten bis
zur Abholung durch den Empfänger zu speichern.</td>
    </tr>
    <tr>
      <td>S4b</td>
      <td>1</td>
      <td>Identifikation
Kanal</td>
      <td>Ein Kanal ist durch eine systemweit eindeutige symbolische
Kanalkennung (KID) identifiziert. Die KID wird beim Anlegen des
physischen Kanals daran gebunden, um den Kanal, beispielsweise bei
nachfolgenden Verbindungsaufbauten, eindeutig identifizieren zu können.</td>
    </tr>
    <tr>
      <td>S5a</td>
      <td>1</td>
      <td>Zugriff auf
Kanäle</td>
      <td>Verstopfte Kanäle haben keine Auswirkungen auf andere Kanäle:
Das Senden und Empfangen von Nachrichten muss für jeden Kanal
unabhängig vom Zustand der anderen Kanäle möglich sein.</td>
    </tr>
    <tr>
      <td>S5b</td>
      <td>1</td>
      <td>Zerstörung
Kanal</td>
      <td>Ein Kanal darf erst nach Entnahme der letzten Nachricht zerstört werden.
Die Zerstörung darf nur vom Empfänger oder von der MPK selbst
angefordert werden. Bei Vorliegen einer Zerstörungsanforderung dürfen
keine weiteren Nachrichten mehr in den Kanal eingestellt werden.</td>
    </tr>
    <tr>
      <td>S6</td>
      <td>2</td>
      <td>Ressourcen-verbrauch</td>
      <td>Der Speicherbedarf der MPK ist zu minimieren. Nicht benötigte
Ressourcen sind so früh wie möglich freizugeben. Auch eine sukzessive
Freigabe ist gegen einen höheren Ressourcenverbrauch zu bevorzugen.</td>
    </tr>
    <tr>
      <td>S7a</td>
      <td>1</td>
      <td>Unicast-Verbindungen</td>
      <td>Die MPK ermöglicht je Kanal genau einem nebenläufigen Empfänger, die
Nachrichten aus diesem Kanal zu empfangen, sofern sich der Empfänger
als Besitzer des Kanals bei der MPK registriert hat.</td>
    </tr>
    <tr>
      <td>S7b</td>
      <td>2</td>
      <td>Multicast-Verbindungen</td>
      <td>Die MPK ermöglicht je Kanal mehreren nebenläufigen Empfängern,
dieselbe(n) Nachricht(en) aus diesem Kanal zu empfangen, sofern sich
die Empfänger bei der MPK für den Nachrichtenempfang aus diesem
Kanal registriert haben (= mehrere Besitzer des Kanals).</td>
    </tr>
  </tbody>
</table>

### 4.2 InitUnit

<table>
  <thead>
    <tr>
      <th>Tag</th>
      <th>prio</th>
      <th>Eigenschaft</th>
      <th>Leistungsdaten</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>I1</td>
      <td>1</td>
      <td>Funktion</td>
      <td>Initialisiert und reinitialisiert die MPK.</td>
    </tr>
    <tr>
      <td>I2a</td>
      <td>2</td>
      <td>Initialisierung
Empfangskanal</td>
      <td>Nimmt Initialisierungsanforderungen für Kanäle entgegen, sichert ggf.
die Konfigurationsdaten der Kanäle und richtet die Kanäle auf Basis
der Konfigurationsdaten ein.</td>
    </tr>
    <tr>
      <td>I2b</td>
      <td>3</td>
      <td>Reinitialisierung
Empfangskanal</td>
      <td>Nimmt Anforderungen zur Reinitialisierung von Kanälen entgegen,
sichert die neuen Konfigurationsdaten der Kanäle und richtet die
neuen Kanäle auf Basis der Konfigurationsdaten ein.</td>
    </tr>
    <tr>
      <td>I3</td>
      <td>1</td>
      <td>Initialisierungs-datei</td>
      <td>Liest Initialisierungsinformationen aus einer Textdatei.
Dateiformat z.B. XML, JSON, Textdatei.</td>
    </tr>
  </tbody>
</table>

4

| icon: SEKM logo | Praktikum SEKM: Message Passing Komponente mit C++ | Prof. Dr.-Ing. Stefan Kreiser | WS 2026/27

----

## **4.3 ConnectUnit**

<table><thead><tr><th>Tag</th><th>prio</th><th>Eigenschaft</th><th>Leistungsdaten</th></tr></thead><tbody><tr><td>C1</td><td>1</td><td>Funktion</td><td>Nimmt Verbindungsanfragen von Empfängern und Sendern entgegen und stellt dem Anfragenden funktional sinnvoll beschränkte Zugriffsmöglichkeiten auf den gewünschten Kanal zur Verfügung.</td></tr><tr><td>C2a</td><td>1</td><td>Ausnahmen-behandlung</td><td>Weist Verbindungsanfragen auf nicht initialisierte Kanäle zurück. (Funktion nach C2a oder C2b je Kanal konfigurierbar)</td></tr><tr><td>C2b</td><td>2</td><td>Ausnahmen-behandlung</td><td>Beauftragt die Initialisierung nicht initialisierter Kanäle bei Vorliegen einer Verbindungsanfrage und stellt dem Anfragenden die Zugriffsmöglichkeit gemäß C1 auf den initialisierten Kanal zur Verfügung. Weist Verbindungsanfragen auf nicht initialisierbare Kanäle zurück. (Funktion nach C2a oder C2b je Kanal konfigurierbar)</td></tr><tr><td>C3</td><td>3</td><td>Berechtigte Empfänger und Sender</td><td>Verbindungen zu einem initialisierten Kanal dürfen nur mit berechtigten Empfängern und berechtigten Sendern hergestellt werden.</td></tr></tbody></table>

## **4.4 RecvUnit (= Kanal)**

<table><thead><tr><th>Tag</th><th>prio</th><th>Eigenschaft</th><th>Leistungsdaten</th></tr></thead><tbody><tr><td>R1</td><td>1</td><td>Nachrichten prozessieren</td><td>Nimmt eingehende Nachrichten entgegen, ergänzt die Empfangszeit und setzt konfigurationsabhängig das universelle Systemformat eingehender Nachrichten in das spezifische Nachrichtenformat des Empfängers um.</td></tr><tr><td>R2a</td><td>2</td><td>Nachrichten protokollieren</td><td>Protokolliert eingehende Nachrichten im Urzustand unter Angabe der Empfangszeit und eventueller Ausnahmen (Log-Datei).</td></tr><tr><td>R2b</td><td>2</td><td>Protokoll in Log-Datei speichern</td><td>Textdatei(en), beliebiges Textformat. Protokollgröße begrenzt und konfigurierbar. Bei Erreichen der maximalen Protokollgröße ist der älteste Protokolleintrag zu überschreiben.</td></tr><tr><td>R2c</td><td>3</td><td>Protokoll in Log-Datei speichern</td><td>Dateibasiertes Speichern im XML-Format oder JSON-Format. Dateilänge begrenzt und konfigurierbar. Bei Erreichen der maximalen Dateigröße ist die aktuelle Protokolldatei abzuschließen und die Nachricht in eine neue Datei zu protokollieren. Bei Überschreiten einer maximalen Speicherverwendung für die Protokolle ist die älteste Log-Datei zu löschen.</td></tr><tr><td>R3a</td><td>1</td><td>Nachrichten entnehmen (receive)</td><td>Entnimmt Nachrichten aus der Message Queue des Kanals und übergibt sie dem Empfänger.</td></tr><tr><td>R3b</td><td>1</td><td>Nachrichten entnehmen</td><td>Aktives Warten auf Nachrichten zulassen (NOWAIT, Polling). Der Empfänger prüft den Empfangskanal auf vorhandene Nachrichten und entnimmt die älteste Nachricht. Bei leerem Kanal setzt der Empfänger seine Prozessierung unmittelbar fort.</td></tr><tr><td>R3c</td><td>2</td><td>Nachrichten entnehmen</td><td>Passives Warten auf Nachrichten zulassen (WAIT). Der Empfänger prüft den Empfangskanal auf vorhandene Nachrichten und wartet ohne Verbrauch von Rechenzeit auf den Empfang der nächsten Nachricht. Bei Eintreffen einer Nachricht setzt der Empfänger seine Prozessierung fort.</td></tr><tr><td>R4a</td><td>1</td><td>Nachrichten einstellen (send)</td><td>Stellt Nachrichten in die Message Queue des Empfangskanals ein.</td></tr></tbody></table>

5

| icon: SEKM logo | Praktikum SEKM: Message Passing Komponente mit C++ | Prof. Dr.-Ing. Stefan Kreiser | WS 2026/27

<table><thead><tr><th>Tag</th><th>prio</th><th>Eigenschaft</th><th>Leistungsdaten</th></tr></thead><tbody><tr><td>R5</td><td>1</td><td>Ausnahmen-behandlung beim Senden</td><td>Einem Sender ist zu signalisieren, ob die Nachricht vollständig in die Message Queue übernommen werden konnte oder nicht. Mindestens folgende Ausnahmen sind zu berücksichtigen: • Message Queue voll (Nachricht nicht übernommen) • Nachricht übernommen, aber auf n Bytes Länge gekürzt</td></tr><tr><td>R6</td><td>1</td><td>Ausnahmen-behandlung beim Empfang</td><td>Dem Empfänger ist zu signalisieren, ob die Nachricht vollständig empfangen wurde oder nicht. Mindestens folgende Ausnahmen sind zu berücksichtigen: • Message Queue leer (keine Nachricht vorhanden) • Nachricht sendeseitig auf n Bytes Länge gekürzt • Nachricht empfangsseitig auf m Bytes Länge gekürzt</td></tr></tbody></table>

## **4.5 Message Queue**

<table>
  <thead>
    <tr>
      <th>Tag</th>
      <th>prio</th>
      <th>Eigenschaft</th>
      <th>Leistungsdaten</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>M1</td>
      <td>1</td>
      <td>Funktionsprinzip</td>
      <td>FIFO. Eingestellte Nachrichten dürfen nur vom Empfänger
entnommen werden. Entnommene Nachrichten werden aus der
Queue gelöscht, sobald der letzte registrierte Empfänger die
Nachricht erhalten hat. Entnommene Nachrichten dürfen vom
Empfänger nicht in den Entnahme-Slot zurückgestellt werden.</td>
    </tr>
    <tr>
      <td>M2a</td>
      <td>1</td>
      <td>Individuelle Größe
der Queue</td>
      <td>Für jede Queue sind folgende Attribute individuell konfigurierbar:
• Anzahl der Slots (SlotCount)
• Länge der Slots (SlotLen)</td>
    </tr>
    <tr>
      <td>M2b</td>
      <td>1</td>
      <td>SlotLen</td>
      <td>Konfigurierbar zwischen 1 Byte und 1kByte.</td>
    </tr>
    <tr>
      <td>M2c</td>
      <td>2</td>
      <td>SlotLen</td>
      <td>Konfigurierbar auf beliebige Länge. Maximallänge unbegrenzt.</td>
    </tr>
  </tbody>
</table>

Hinweis: Inwieweit die oben unter 4.2 bis 4.5 benannten logischen Teilsysteme in einer Systemimplementierung als softwaretechnisch abgegrenzte Module realisiert werden, bleibt der gewählten Lösungsarchitektur vorbehalten. Jede brauchbare Lösung muss allerdings obige DIRs erfüllen.

Berücksichtigen Sie, dass die Software Ihrer Komponente auf einem embedded Computer zum Einsatz kommen soll, der über ein RTOS verfügt und Multithreading unterstützt. Alle Softwareartefakte sollen daher ausschließlich auf Funktionen aus üblichen C/C++ Laufzeitbibliotheken sowie auf Betriebssystemfunktionen beruhen, die üblicherweise in einem RTOS zu erwarten wären, obwohl Sie Implementierung und Test der Komponente auf einem Desktop-Computer durchführen.

6