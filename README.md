# ki-modell-auswahl

Interaktive Übung zur Auswahl des passenden KI-Sprachmodells für Unterrichtssettings in **AIS.chat**.

Die Übung läuft als statische Single-Page-Anwendung direkt im Browser, ohne Backend, ohne Tracking. Lehrkräfte wählen ein Unterrichtsszenario aus, woraufhin die in AIS.chat verfügbaren Modelle markiert werden, die für dieses Szenario geeignet sind.

**Live-Version:** <https://skb-referat10.github.io/ais.chat-modell-auswahl/>

## Inhalt

- Vier Unterrichtsszenarien: Dialog und Schreiben, schnell und sparsam, Mathematik und Logik, Allround.
- Sieben in AIS.chat verfügbare Modelle (Stand Dezember 2026): GPT-5 nano, GPT-5.6-luna, Gemini 3.1 Lite, Llama-3.3-70B, Claude Sonnet 5.5, Claude Sonnet 4.6, GPT-5.5.
- Anzeige des Token-Verbrauchs je Modell (fünfstufig, von „sehr gering“ bis „sehr hoch“), damit Lehrkräfte ihr begrenztes Kontingent gezielt einsetzen können. Die Modelle sind danach sortiert; angezeigt werden der Kostenfaktor (GPT-5.6-luna = 1×) und die Reasoning-Stufe laut Modellliste. Empfehlungen für „Mathematik und Logik“ beschränken sich auf Modelle mit Reasoning-Stufe (GPT-5.6-luna, Claude Sonnet 5.5, GPT-5.5). Die Einstufung ist eine relative Einschätzung (Modellgröße, Preisklasse, Reasoning), keine offizielle Angabe von AIS.chat.

## Einsatzkontext

Die Übung wurde für den Selbstlernkurs „Fit für AIS.chat" der Hessischen Lehrkräfteakademie erstellt (SchulMoodle Hessen). Sie ist als Embed oder als Link nutzbar. Sie kann ohne Anpassung in anderen Bundesländern eingesetzt werden, sofern dort dieselben Modelle über AIS.chat angeboten werden.

## Hinweise zur Pflege

Die Modellliste in AIS.chat ändert sich gelegentlich. Bei einer Aktualisierung sind drei Stellen in `index.html` anzupassen:

1. Die `<div class="model">`-Blöcke in der rechten Spalte (Name, Beschreibung, optional NEU-Badge, Reasoning-Tag oder Blatt-Symbol). Das Attribut `data-for` listet die Szenarien, für die das Modell empfohlen wird. Im Element `<div class="cost">` steht der Token-Verbrauch: `data-level` von 1 bis 5 steuert die Balken, dazu Stufe und kurze Begründung als Text.
2. Die Zahlen im CSS-Block `#recCount::after` (Anzahl empfohlener Modelle je Szenario) und die Gesamtzahl im Kopf (`Modelle`).
3. Der Stand in der Überschrift der Modellspalte („Stand …“).

## Lizenz

Lizenziert unter der [Creative Commons Namensnennung. Weitergabe unter gleichen Bedingungen 4.0 International (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/deed.de).

© 2026 Martin Kurz, Hessische Lehrkräfteakademie.

Namensnennung bei Weiterverwendung: „Martin Kurz, Hessische Lehrkräfteakademie, lizenziert unter CC BY-SA 4.0". Bearbeitungen und Weitergaben unter gleicher Lizenz erwünscht.
