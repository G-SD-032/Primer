# CSS Grid Playground

- **[`index.html`](index.html)** enthält den Container und die acht nummerierten Boxen.
- **[`styles.css`](styles.css)** enthält den Code aus der Lecture und ist bereits in der `index.html` eingebunden.

## Grid Grundlagen

- **CSS Grid** ordnet Elemente in Zeilen und Spalten an. Alle Zeilen teilen sich dieselben Spalten. Bei Flexbox verteilt jede Zeile ihren freien Platz für sich.
- **`display: grid`** macht das Element mit der Klasse `container` zum Grid Container.
- **Grid Items** sind die direkten Kinder des Containers. Bei uns sind das die acht nummerierten Boxen.
- **`.item`** wählt alle acht Boxen aus. Mit **`.item-3`** sprechen wir gezielt Box 3 an.

## Spalten, Zeilen und Abstände

- **`grid-template-columns: repeat(4, 1fr)`** legt vier gleich breite Spalten an. Ausgeschrieben wäre das `1fr 1fr 1fr 1fr`.
- **`fr`** steht für einen Anteil am freien Platz. Unsere vier Spalten bekommen jeweils ein Viertel davon (genau Erklärung nochmal im Slack G-SD#032-Fragen Channel).
- **`grid-template-rows: 5rem repeat(3, 8rem)`** legt vier Zeilen an. Die erste ist `5rem` hoch, die nächsten drei jeweils `8rem`.
- **`grid-auto-rows: 5rem`** legt die Höhe der Zeilen fest, die der Browser zusätzlich anlegt. Bei uns ist das die fünfte Zeile mit Box 8.
- **`gap: 1rem`** sorgt für den Abstand zwischen den Spalten und zwischen den Zeilen.
- **`padding: 1rem`** sorgt beim Container für den Abstand zwischen den äußeren Boxen und dem Rahmen.

### Wie breit ist `1fr`?

In der Grafik steht jedes Stück Schokolade für einen Anteil. Wir rechnen hier mit `1rem = 16px`.

![Nach Abzug der Abstände bleiben in beiden Beispielen 400 Pixel. Links bekommt jede Spalte ein Stück Schokolade. Rechts bekommt die dritte Spalte zwei Stücke.](images/Grid-Fr.png)

- **Links wie im Playground** haben wir bei `repeat(4, 1fr)` vier Spalten. Von `448px` ziehen wir drei Abstände von je `16px` ab. Die übrigen `400px` teilen wir durch vier. Jede Spalte ist `100px` breit.
- **Rechts** haben wir bei `1fr 1fr 2fr` drei Spalten. Von `432px` ziehen wir zwei Abstände von je `16px` ab. Es bleiben wieder `400px` für vier Anteile. Die Spalten sind also `100px`, `100px` und `200px` breit.

## Ausrichtung im Container und in den Boxen

### Was richten wir in `.container` aus?

![Links füllen die vier Spalten den Container aus. In der Mitte ist das gesamte Raster zentriert. Rechts steht jede Box am rechten Rand ihres gestrichelten Grid-Bereichs.](images/Grid-Ausrichtung-1.png)

- **Links wie im Playground** teilen sich die vier `1fr`-Spalten den gesamten freien Platz. Deshalb hat `justify-content: center` hier keinen sichtbaren Effekt.
- **In der Mitte** sind die Spalten mit `repeat(4, 6rem)` jeweils `6rem` breit. Jetzt bleibt Platz übrig. `justify-content: center` verteilt ihn gleichmäßig links und rechts vom Raster.
- **Rechts** haben wir wieder vier `1fr`-Spalten. Mit `justify-items: end` auf `.container` rücken alle Boxen an den rechten Rand ihres jeweiligen Grid-Bereichs. Die gestrichelten Linien zeigen, wie groß der Bereich bleibt.

Senkrecht funktioniert es ähnlich. **`align-content`** richtet das gesamte Raster aus, **`align-items`** die einzelnen Boxen in ihren Bereichen.

### Was bewegt sich bei `.item-3`?

Box 3 ist ein **Grid Item** in `.container`. Durch `display: grid` auf `.item` ist sie gleichzeitig ein **Grid Container** für die Zahl 3. Mit `justify-items: center` und `align-items: center` steht die Zahl mittig in der Box.

![In der mittleren Spalte bewegt sich nur die Zahl 3 nach rechts oder unten. In der rechten Spalte rückt die gelbe Box nach rechts oder unten. Die Zahl bleibt darin mittig.](images/Grid-Ausrichtung-2.png)

Für die vier Beispiele ergänzen wir in `.item-3` jeweils nur eine Deklaration.

- **`justify-items: end`** schiebt die Zahl in der Box nach rechts.
- **`align-items: end`** schiebt die Zahl in der Box nach unten.
- **`justify-self: end`** schiebt die ganze Box in ihrem Grid-Bereich nach rechts.
- **`align-self: end`** schiebt die ganze Box in ihrem Grid-Bereich nach unten.

## Grid-Linien und Zellen

- **Vier Spalten** haben fünf Spaltenlinien. In der Grafik sind sie oben in Pink nummeriert.
- **Fünf Zeilen** haben sechs Zeilenlinien. Links sehen wir sie in Lila.
- **Eine Zelle** entsteht dort, wo sich eine Spalte und eine Zeile kreuzen. Box 4 belegt eine Zelle, Box 3 belegt vier.

![Die acht Boxen im Grid mit nummerierten Linien. Der Hauptartikel reicht waagerecht und senkrecht jeweils von Linie 2 bis Linie 4. Die Fußzeile liegt in der automatisch angelegten fünften Zeile.](images/Grid-Aufbau.png)

### Warum belegt Box 3 bei `2 / 4` nur zwei Spalten?

Bei `grid-column` und `grid-row` geben wir hier die **Startlinie und die Endlinie** an.

- **`grid-column: 2 / 4`** reicht von Spaltenlinie 2 bis Spaltenlinie 4. Dazwischen liegen die Spalten 2 und 3.
- **`grid-row: 2 / 4`** funktioniert genauso von oben nach unten. Box 3 belegt die Zeilen 2 und 3.

## Die acht Boxen aus der Lecture

- **Box 1** steht durch `grid-row: 1` in der ersten Zeile. Mit `grid-column: 1 / -1` reicht die Kopfzeile von der ersten bis zur letzten Spaltenlinie. Die `-1` steht hier für Linie 5 und erweitert sich dynamisc.
- **Box 2** steht mit `grid-column: 1` in der ersten Spalte. Durch `grid-row: 2 / 5` reicht die Seitenleiste von Zeile 2 bis einschließlich Zeile 4.
- **Box 3** ist der Hauptartikel. Bei `100px` pro Spalte und `16px` Abstand ist er `216px` breit. Der Abstand zwischen den beiden Spalten gehört zur Box dazu.
- **Box 4 und 5** haben keine feste Position. Der Browser füllt die nächsten freien Zellen rechts neben Box 3.
- **Box 6** braucht durch `grid-column: span 2` zwei Spalten nebeneinander. Wo die Box beginnt, entscheidet der Browser. Bei uns ist der nächste passende Platz direkt unter Box 3.
- **Box 7** landet automatisch in der freien Zelle rechts neben Box 6.
- **Box 8** braucht durch `grid-column: 1 / -1` die gesamte Breite. Die ersten vier Zeilen sind schon belegt. Für die Fußzeile legt der Browser deshalb eine fünfte Zeile an.
