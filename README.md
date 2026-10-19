# ki-modell-auswahl

Interaktive Übung zur Auswahl des passenden KI-Sprachmodells für Unterrichtssettings in **AIS.chat**.

Die Übung läuft als statische Single-Page-Anwendung direkt im Browser, ohne Backend, ohne Tracking. Lehrkräfte wählen ein Unterrichtsszenario aus, woraufhin die in AIS.chat verfügbaren Modelle markiert werden, die für dieses Szenario geeignet sind.

**Live-Version:** <https://mgkurz.github.io/ki-modell-auswahl/>

## Inhalt

- Fünf Unterrichtsszenarien: Dialog und kreatives Schreiben, kurze direkte Antworten, sparsame und schnelle Antworten, Mathematik und Logik, Allround-Einsatz.
- Acht in AIS.chat verfügbare Modelle (Stand Oktober 2026): Claude Sonnet 4.6, GPT-5 nano, GPT-5.5, GPT-5.6-luna, Llama-3.1-8B, Mistral Nemo Instruct, Llama-3.3-70B, Gemini 3.1 Lite.

## Einsatzkontext

Die Übung wurde für den Selbstlernkurs „Fit für AIS.chat" der Hessischen Lehrkräfteakademie erstellt (SchulMoodle Hessen). Sie ist als Embed oder als Link nutzbar. Sie kann ohne Anpassung in anderen Bundesländern eingesetzt werden, sofern dort dieselben Modelle über AIS.chat angeboten werden.

## Hinweise zur Pflege

Die Modellliste in AIS.chat ändert sich gelegentlich. Bei einer Aktualisierung sind drei Stellen in `index.html` anzupassen:

1. Die `<div class="model">`-Blöcke in der rechten Spalte (Name, Beschreibung, optional NEU-Badge, Reasoning-Tag oder Blatt-Symbol). Das Attribut `data-for` listet die Szenarien, für die das Modell empfohlen wird.
2. Die Zahlen im CSS-Block `#recCount::after` (Anzahl empfohlener Modelle je Szenario) und die Gesamtzahl im Kopf (`Modelle`).
3. Der Stand in der Überschrift der Modellspalte („Stand …“).

## Lizenz

Lizenziert unter der [Creative Commons Namensnennung. Weitergabe unter gleichen Bedingungen 4.0 International (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/deed.de).

© 2026 Martin Kurz, Hessische Lehrkräfteakademie.

Namensnennung bei Weiterverwendung: „Martin Kurz, Hessische Lehrkräfteakademie, lizenziert unter CC BY-SA 4.0". Bearbeitungen und Weitergaben unter gleicher Lizenz erwünscht.
