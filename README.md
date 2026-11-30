# OpenLLM_Literature_Quiz
This project is part of the course 'Closed vs. Open LLMs' and tries to implement a way to generate Quiz Questions based on Wikipedia articles on literature (specific books)

# Aufgabenstellung
Aufgabenstellung, LLM-Auswahl
Verwendete Daten
Prompts, inkl. deren Veränderung über die Projektlaufzeit (haben
Sie irgendwo nachgebessert / verändert o.ä. - dokumentieren Sie
auch, aus welchem Grund bzw. auf Basis welcher Strategie Sie die
Prompts entworfen haben)
Ergebnisse (Antworten des/der LLM)
Code, den Sie zum scrapen / prä-prozessieren / prompt-generieren
/ analysieren der Daten geschrieben / verwendet haben
Ergebnisauswertung, gerne mit Grafiken

# Funktionalität
Das LLM soll getestet werden im Bezug auf die Fähigkeit, aus einem Textkorpus Fragen und Antworten zu generieren. Dafür sollen verschieden Prompts getestet und optimiert werden.

# LLM-Auswahl
Als Modell soll in diesem Fall das im Bezug auf die Gewichte offene Modell Qwen3 verwendet werden. Da hier ein Modell mit guter Performance im Bezug auf Textgenerierung und der Support für Mehrsprachigkeit gegeben ist. Evtl. Ist OLM0 3 auch ein geeigneter Kanidat. Das ganze aufgrund von Hardware-Einschränkungen mit 7B Modellen.

# Verwendete Daten
Der Datensatz, auf den gestestet werden soll, umfasst 2 mal 10 Wikipedia Artikel über Bücher verschiedener Genres. Pro Artikel sollen 5 Quiz Fragen zu Inhalten des Artikels/ der Literatur gefunden werden. Dabei sollen sowohl englische als auch deutsche Artikel getestet werden.
Zu jedem Artikel soll es einen Übersichtszettel mit den entsprechenden Meta-Daten geben, der ggf. die Grundlage für die Auswertung mittels Prompt bietet.

# Evaluation

Zur Evaluation der Performances wird im ersten Schritt die Richtigkeit der Fragen und Antworten gestetet sowie festgehalten, ob der Artikel die Informationen beinhaltet. Zudem soll in einer Art Survey festgehalten werden, von welcher Qualität die Fragen sind. Auch die Halluzinations-Rate ist hier wichtig zu beachten.
