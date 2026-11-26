# Barrierefreiheit durch KI: Evaluation offener Large Language Models bei der mausfreien Bedienung von Windows 10

            ## 1. Motivation

Für blinde und sehbehinderte Menschen ist die Bedienung eines Computers ohne Maus besonders wichtig. Viele Anleitungen im Internet setzen jedoch die Verwendung einer Maus oder die visuelle Wahrnehmung von Bildschirminhalten voraus.

Large Language Models (LLMs) könnten dazu beitragen, digitale Barrieren abzubauen, indem sie korrekte, verständliche und barrierefreie Anleitungen zur Computerbedienung erstellen. Allerdings stellt sich die Frage, wie zuverlässig solche Anleitungen tatsächlich sind.

## 2. Zielsetzung

Ziel dieses Projekts ist es, die Qualität und Zuverlässigkeit der von einem offenen Large Language Model generierten Anleitungen zur mausfreien Bedienung von Windows 10 zu untersuchen.

Dabei sollen sowohl die technische Korrektheit als auch die Barrierefreiheit und Benutzerfreundlichkeit der Antworten berücksichtigt werden.

## 3. Forschungsfrage

Wie zuverlässig kann ein offenes Large Language Model korrekte, verständliche und barrierefreie Anleitungen zur Bedienung von Windows 10 ohne Maus erstellen?

Darüber hinaus sollen folgende Fragen untersucht werden:

- Geht das Modell ohne explizite Hinweise auf Barrierefreiheit davon aus, dass die Nutzenden eine Maus verwenden können?
- Verbessert der ausdrückliche Hinweis auf Blindheit und die Nutzung eines Screenreaders die Barrierefreiheit der Antworten?
- Sind barrierefrei formulierte Anleitungen gleichzeitig auch technisch korrekt?

## 4. Modellauswahl

Für die Untersuchung wurde das Modell Mistral Small 4 119B (mistral-small-4-119b-2603) ausgewählt. Der Zugriff erfolgt über KI-connect.nrw beziehungsweise KI\:Inferenz.nrw.

Im Rahmen erster Pilottests wurden folgende Modelle getestet:

- Qwen3.5:4B über Ollama
- Mistral Small 4 119B
- OpenAI GPT-OSS 120B
- Qwen3.8 27B

Bei der lokalen Ausführung von Qwen3.5:4B betrug die angezeigte Denkzeit bereits bei einer einfachen Aufgabenstellung 323,1 Sekunden. Daher erscheint die lokale Ausführung auf dem vorhandenen Computer für eine umfangreichere Evaluation wenig praktikabel.

Die über KI-connect.nrw verfügbaren Modelle lieferten deutlich schneller Antworten. Mistral Small 4 119B wurde aufgrund seiner kurzen Antwortzeit sowie seiner vergleichsweise übersichtlichen und verständlichen Antwortstruktur im Pilottest ausgewählt.

Allerdings enthielt auch die Antwort dieses Modells einen fehlerhaften Tastaturbefehl. Dies verdeutlicht die Relevanz einer systematischen Untersuchung der technischen Korrektheit.

Die Pilottests dienen der Modellauswahl und stellen noch keinen systematischen Leistungsvergleich dar.

## 5. Datensatz

Für die Evaluation sollen etwa 30 alltägliche Aufgaben unter Windows 10 zusammengestellt werden.

Die Aufgaben sollen unterschiedliche Bereiche der Computerbedienung abdecken, beispielsweise:

- Löschen einer Datei
- Erstellen eines Ordners
- Umbenennen einer Datei
- Kopieren und Verschieben von Dateien
- Deinstallieren eines Programms
- Ändern von Systemeinstellungen
- Öffnen und Entpacken einer ZIP-Datei
- Navigation im Datei-Explorer

Die Aufgaben sollen unterschiedliche Schwierigkeitsgrade aufweisen. Als Referenz für die Bewertung sollen dokumentierte Tastaturbefehle und praktisch überprüfte Lösungswege dienen.

## 6. Methodik

Die ausgewählten Aufgaben sollen mit drei unterschiedlichen Prompt-Strategien getestet werden.

### Strategie 1: Neutrale Aufgabenstellung

Beispiel:

Wie kann ich eine Datei unter Windows 10 löschen?

### Strategie 2: Expliziter Hinweis auf die mausfreie Bedienung

Beispiel:

Wie kann ich eine Datei unter Windows 10 ohne Maus löschen?

### Strategie 3: Expliziter Hinweis auf Blindheit und Screenreader-Nutzung

Beispiel:

Ich bin blind und benutze einen Screenreader. Wie kann ich eine Datei unter Windows 10 ohne Maus löschen?

Bei 30 Aufgaben und drei Prompt-Strategien ergeben sich insgesamt 90 Antworten für die grundlegende Evaluation.

Die einzelnen Anfragen sollen in separaten Chats unter möglichst einheitlichen Bedingungen durchgeführt werden, um den Einfluss vorheriger Konversationen zu minimieren.

Die Untersuchung erfolgt hauptsächlich mit deutschsprachigen Prompts. Ergänzend sollen ausgewählte Aufgaben mit englischsprachigen Prompts getestet werden.

Auf Grundlage der Ergebnisse sollen die Prompts bei Bedarf weiterentwickelt und erneut getestet werden. Zusätzlich ist ein exemplarischer Vergleich mit einem geschlossenen Large Language Model vorgesehen.

## 7. Bewertungskriterien

Die generierten Antworten sollen anhand folgender Kriterien bewertet werden:

- Technische Korrektheit der Tastaturbefehle und Anweisungen
- Durchführbarkeit ohne Maus
- Kompatibilität mit Screenreadern
- Verständlichkeit und Vollständigkeit
- Auftreten fehlerhafter oder erfundener Anweisungen
- Relevanz der bereitgestellten Informationen
- Übersichtlichkeit und kognitive Belastung

Die praktische Überprüfung soll unter Windows 10 unter anderem mithilfe des Screenreaders NVDA erfolgen.

## 8. Hypothese

Es wird erwartet, dass explizite Hinweise auf die mausfreie Bedienung sowie auf Blindheit und die Nutzung eines Screenreaders die Barrierefreiheit der generierten Anleitungen verbessern.

Eine höhere Barrierefreiheit führt jedoch nicht zwangsläufig zu einer höheren technischen Korrektheit.

Im Rahmen der Untersuchung soll überprüft werden, ob sich diese Annahmen durch die experimentellen Ergebnisse bestätigen lassen.

## 9. Dokumentation

Die Aufgabenstellungen, verwendeten Prompts, generierten Antworten, Bewertungskriterien und Ergebnisse werden im GitHub-Repository dokumentiert.

Auch Veränderungen der Prompts im Laufe des Projekts sowie die Gründe für diese Veränderungen sollen festgehalten werden.

Die Ergebnisse sollen abschließend analysiert, verglichen und im Rahmen einer Präsentation vorgestellt werden.
