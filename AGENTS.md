# Arbeitsanweisungen für Agents

## Geltungsbereich

Dieses Repository enthält die Dokumentation und Architekturarbeit für das SEKM-Praktikum zur Message Passing Komponente (MPK). Zusätzlich gelten die übergeordneten Hinweise in [`../AGENTS.md`](../AGENTS.md), insbesondere zur Nutzung der Kurs-PDFs als Anforderungsquellen.

## Fork- und Branch-Workflow

- **Bevorzugt in einem Fork arbeiten.** Änderungen sollen nicht direkt im kanonischen Projekt-Repository vorgenommen werden.
- Vor der Arbeit Repository-Status und vorhandene Remotes prüfen. Keine Remote-Namen oder Fork-URLs voraussetzen.
- Ist kein Fork-Checkout bzw. keine Fork-Remote verfügbar, vor Remote-Aktionen nach Fork-URL oder vorgesehenem Arbeitsverzeichnis fragen. Für ausdrücklich lokal beauftragte Änderungen mindestens einen eigenen Themen-Branch verwenden.
- Änderungen nicht direkt auf `main` bearbeiten. Direkte Änderungen auf `main` sind technisch möglich, aber nicht erwünscht.
- Branch-Namen sollen den Zweck beschreiben, beispielsweise `docs/update-todo`, `feature/channel-queue` oder `test/queue-boundaries`.
- Änderungen vor Integration prüfen und bevorzugt über einen Pull Request zusammenführen. Ohne gemeinsames Remote ist ein abgestimmter Review vor einem lokalen Merge erforderlich.
- Nicht pushen, den Fork nicht erstellen und keine Remote-Konfiguration verändern, sofern der Benutzer das nicht beauftragt hat.
- Vor Änderungen `git status` prüfen und fremde oder nicht zugehörige Änderungen erhalten. Keine Reset-, Checkout- oder Löschaktionen verwenden, um den Arbeitsbaum „aufzuräumen“.

> **Aktueller Hinweis:** Im bei Erstellung dieser Datei vorliegenden Checkout ist kein Git-Remote konfiguriert. Ein Fork kann daher nicht automatisch angenommen werden.

## Repository-Landkarte

| Pfad | Inhalt |
|---|---|
| `README.md` | Projektüberblick, Verweise und Repository-Workflow |
| `misc/Praktikums.md` | Formatierte Markdown-Extraktion des Praktikumsblatts; das PDF bleibt die maßgebliche Quelle |
| `misc/SEKM-auf-einen-blick.md` | Kompakter Überblick und DIR-Index |
| `misc/SEKM-Design-und-Arbeitspakete.md` | Architekturentwurf, Arbeitspakete und DIR-Validierung |
| `misc/ToDo.md` | Scrum-inspirierte Projekt-Checkliste, Verifikations- und Validierungsplanung, Musterprüfung |
| `Jonathan/` | Drei illustrative Pattern-Beispiele mit MPK-Bezug: Abstrakte Fabrik, Scoped Locking und Broker |
| `Architektur/MPK-Singleton-und-Fassade.md` | Entwurfsentscheidung zu zentraler MPK-Instanz, öffentlicher Fassade, Handles und Austausch |
| `Architektur/MPK-Use-Cases.md` | Detaillierter UML-Use-Case-Arbeitsentwurf in Mermaid |
| `Architektur/SEKM-Use-Cases-Mermaid.md` | Vollständige Use-Case-Übersicht in Mermaid |
| `Architektur/SEKM-Use-Cases-P1.md` | Use-Case-Diagramm für P1-Anforderungen in Mermaid |
| `../AAA - Lesung/sekm-praktikum2026.pdf` | Originalquelle der Praktikumsanforderungen; nur lesen, nicht ändern |

## Anforderungen und Quellen

- Bei Anforderungen gilt das Original-PDF. Die Markdown-Extraktion unterstützt die Suche, ersetzt aber nicht den Originalwortlaut.
- PDFs sind schreibgeschützt zu behandeln: nicht ändern, umbenennen oder verschieben.
- DIR-Tags und Prioritäten exakt beibehalten. P1 ist verpflichtend, P2 nach Möglichkeit umzusetzen und P3 mindestens konzeptionell vorzubereiten.
- Anforderungen, Entwurfsentscheidungen, Empfehlungen und offene Teamentscheidungen klar voneinander unterscheiden. Keine zusätzlichen Anforderungen aus Vorschlägen ableiten.
- Anforderungen mit `Datei.pdf, PDF p. N` zitieren. Widersprüche zwischen Praktikumsblatt und Zeitplan sichtbar lassen und nicht eigenmächtig auflösen.
- Änderungen am Entwurf auf die Traceability `DIR → Design → Arbeitspaket → Modell/Code → Prüf- oder Testnachweis` beziehen.
- Keine DIR-Konformität behaupten, solange kein geeigneter Prüf- oder Testnachweis vorliegt. Nicht spezifizierte Details als offene Entscheidung dokumentieren.

## Dokumentations- und Implementierungsstil

- Dokumentation auf Deutsch, sachlich und professionell verfassen. Emojis und selbstreferenzielle oder KI-bezogene Überschriften vermeiden.
- Fachbegriffe wie MPK, KID, Kanal, Nachricht, Betriebsmittel und Entwurfsmuster konsistent verwenden.
- Die Kursvorgabe verlangt C++ und ein Embedded-Ziel mit RTOS. Keine schwergewichtigen oder nur für Desktop-Systeme geeigneten Abhängigkeiten einführen, ohne die Zielverträglichkeit zu prüfen.
- Ein Singleton ist keine DIR. Im aktuellen Entwurf ist eine Singleton-Fassade gewählt; S3a, S3b (geordneter Austausch), Testbarkeit und Lebenszyklus sind in `Architektur/MPK-Singleton-und-Fassade.md` zu begründen und zu verifizieren.
- Vorhandene Build- und Testkommandos nicht erfinden. Falls Implementierung, Build-System oder Tests ergänzt werden, `README.md` und die Prüfplanung aktualisieren.
- Bei Dokumentationsänderungen lokale Links und Markdown-Struktur prüfen. Bei Codeänderungen passende Tests ausführen oder nicht ausführbare Prüfungen samt Grund dokumentieren.
