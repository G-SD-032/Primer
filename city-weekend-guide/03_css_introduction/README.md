# CSS Einführung

## CSS Grundlagen

- **CSS** steht für Cascading Style Sheets. Damit legen wir fest, wie unsere Webseite aussieht.
- **`<link rel="stylesheet" href="style.css">`** bindet unsere [style.css](style.css) im `<head>` ein. Beide HTML Seiten nutzen dieselbe Datei.
- **Eine CSS Regel** besteht aus einem Selektor und einem Block mit einer oder mehreren Deklarationen.

```css
a {
  color: mediumturquoise;
}
```

- **`a`** ist der Selektor. Er wählt alle `<a>` Elemente aus.
- **`color: mediumturquoise;`** ist die Deklaration. `color` ist die Eigenschaft (Property) und `mediumturquoise` der Wert (Value).

## Selektoren

- **`*`** wählt alle Elemente aus. Damit setzen wir am Anfang die Standardabstände mit `margin: 0` und `padding: 0` zurück.
- **`.planning-tip`** wählt Elemente mit der Klasse `planning-tip` aus, hier unser `<aside>`.
- **`#highlights`** wählt das Element mit `id="highlights"` aus.
- **`h1, h2, h3`** fasst mehrere Selektoren in einer Regel zusammen. Die Überschriften bekommen dieselbe Textfarbe.
- **`nav a`** wählt alle Links innerhalb der Navigation aus. Der Link zum Stadtplan bleibt außen vor.
- **`a:hover`** greift, wenn der Mauszeiger über einem Link steht.
- **`:focus-visible`** nutzen wir für den Tastaturfokus. Beim Navigieren mit der Tab Taste zeigt `outline` einen türkisen Umriss.

## Kaskade und Spezifität (Specificity)

- **Die Kaskade** entscheidet, welcher Wert gilt, wenn mehrere Deklarationen dieselbe Eigenschaft eines Elements festlegen.
- **Die Spezifität** gibt an, wie viel Gewicht ein Selektor hat. Bei gleicher Priorität in der Kaskade gewinnt der spezifischere Selektor.
- **Die Spalten in der Grafik** vergleichen wir von links nach rechts. Die erste unterschiedliche Zahl entscheidet.
- **`a:hover`** hat durch die Pseudoklasse eine höhere Spezifität (`0 / 1 / 1`) als `a` (`0 / 0 / 1`). Beim Hover gewinnt also `paleturquoise`.
- **Bei gleicher Spezifität** gewinnt in unserer CSS Datei die spätere Deklaration (also das was später im Code kommt). Bei `.planning-tip` steht zuerst `border: 2px solid darkslategray`. Weiter unten ändert `border-color: darkolivegreen` die Rahmenfarbe. `2px` und `solid` bleiben erhalten.
- **`!important`** erhöht die Priorität einer Deklaration. Die Spezifität des Selektors bleibt gleich.

![CSS Specificity – IDs, Klassen und Elemente von links nach rechts vergleichen](images/Specificity.png)

## Farben, Schrift und Vererbung

- **`color`** legt die Textfarbe fest. **`background-color`** legt die Hintergrundfarbe fest. Beides geht mit Farbnamen wie `gainsboro` oder Hex-Codes wie `#181b1c`.
- **`font-family`** legt die Schriftart fest. **`font-size`** bestimmt die Schriftgröße.
- **`line-height: 1.6`** setzt die Zeilenhöhe auf das 1,6 Fache der Schriftgröße.
- **Vererbung** gibt bestimmte Werte an die Kindelemente weiter. So bekommen unsere Absätze die Schriftart vom `body`.
  - **Wird vererbt:** font-family, color, font-size, text-align
  - **Wird nicht vererbt:** margin, padding, border, background-color
- **`text-align: center`** zentriert Text und Inline Inhalte innerhalb eines Elements.

## Einheiten

- **`px`** steht für CSS Pixel. Der Rahmen unserer Karten ist `2px` breit.
- **`rem`** bezieht sich auf die Schriftgröße von `<html>`. Bei `16px` sind `1.5rem` also `24px` (16px ist häufig der Browserstandard).
- **`em`** bezieht sich bei Abständen auf die Schriftgröße des jeweiligen Elements (also wenn wir zum Beispiel einem `<p>` über eine CSS Klasse eine eigene **`font-size`** geben, bezieht sich em bei den Abständen auf diese Schriftgröße.).
- **`%`** hängt von der Eigenschaft ab. Mit `width: 100%` füllt unser Eingabefeld die gesamte Inhaltsbreite des Formulars aus.

## Box Model

- **Content** ist der Inhalt, zum Beispiel der Text in einer Karte.
- **`padding`** ist der Innenabstand zwischen Inhalt und Rahmen.
- **`border`** ist der Rahmen um Inhalt und Innenabstand. **`border-radius`** rundet die Ecken ab.
- **`margin`** ist der Außenabstand zu anderen Elementen.

<img src="images/Box-Model.svg" alt="Box Model von innen nach außen mit Content, Padding, Border und Margin" width="420">

## Wie breit ist die Box?

```css
.box {
  width: 200px;
  padding: 20px;
  border: 5px solid black;
}
```

- **`box-sizing: content-box`** gibt dem Inhalt `200px` Platz. Links und rechts kommen jeweils `20px` Innenabstand und `5px` Rahmen dazu. Die Box ist insgesamt **250px** breit (content-box ist Browserstandard).
- **`box-sizing: border-box`** rechnet Innenabstand und Rahmen in die Breite ein. Die Box bleibt **200px** breit. Für den Inhalt bleiben **150px** (ist gerade Anfängern zu empfehlen).
- **`margin`** zählt in beiden Fällen extra. Bei uns gilt `border-box` durch die Regel mit `*` für alle Elemente.

## Breite und Abstände

- **`max-width: 52rem`** begrenzt die Breite unserer Karten. Bei weniger Platz können sie schmaler werden.
- **`margin: 1rem auto`** gibt den Karten oben und unten `1rem` Abstand. Links und rechts verteilt sich der freie Platz gleichmäßig. So stehen die Karten mittig.
- **`padding: 0.35rem 0.55rem`** gibt den Links in der Navigation oben und unten `0.35rem` Innenabstand, links und rechts `0.55rem`.
- **`max-width: 100%`** verhindert, dass das Foto breiter als das `<figure>` Element wird. **`height: auto`** erhält dabei das Seitenverhältnis.

## Display

- **`block`** beginnt in einer neuen Zeile. Unsere Artikel stehen dadurch untereinander.
- **`inline`** bleibt im Textfluss. Bei einem normalen Textlink haben `width` und `height` keine sichtbare Auswirkung.
- **`inline-block`** lässt unsere Navigationseinträge nebeneinander stehen, solange genug Platz ist. `width` und `height` greifen hier.
- **`none`** blendet das Element aus. Wie sie sehen, sehen sie nichts!
