# Flexbox Playground

- **[`styles.css`](styles.css)** ist die Startdatei. Sie ist bereits in der [`index.html`](index.html) eingebunden.
- **[`styles_lecture.css`](styles_lecture.css)** enthält den Code aus der Lecture.

Um den Stand aus der Lecture zu sehen, ändern wir im `<head>` der `index.html` den Dateinamen im vorhandenen `<link>`.

```html
<link rel="stylesheet" href="styles_lecture.css" />
```

## Flexbox Grundlagen

- **Flexbox** ordnet Elemente in einer Reihe oder Spalte an. Jede Zeile verteilt ihren freien Platz für sich.
- **`display: flex`** macht das Element mit der Klasse `container` zum Flex Container.
- **Flex Items** sind die direkten Kinder des Containers. Bei uns sind das die acht nummerierten Boxen.
- **`.item`** wählt alle acht Boxen aus. Mit **`.item-6`** sprechen wir gezielt Box 6 an.

## Hauptachse und Querachse

- **`flex-direction`** legt die Richtung der Hauptachse fest. Die Querachse steht senkrecht zur Hauptachse.
- **`row`** ist der Standardwert. Bei uns verläuft die Hauptachse von links nach rechts und die Querachse von oben nach unten.
- **`column`** ordnet die Boxen untereinander an. Die Hauptachse verläuft dann von oben nach unten und die Querachse von links nach rechts.

![Bei row verläuft die Hauptachse waagerecht und bei column senkrecht. Die Querachse steht jeweils senkrecht dazu.](images/Flexbox.png)

## Zeilenumbruch und Abstände

- **`flex-wrap: nowrap`** hält alle Boxen in einer Zeile. Das ist der Standardwert.
- **`flex-wrap: wrap`** erlaubt einen Umbruch, wenn die Boxen nebeneinander zu viel Platz brauchen.
- **`row-gap`** bestimmt den Abstand zwischen den Zeilen. **`column-gap`** bestimmt bei uns den Abstand zwischen den Boxen einer Zeile.
- **`gap: 1rem`** ist die Kurzschreibweise, wenn beide Abstände `1rem` betragen sollen.

## Ausrichtung im Container

- **`justify-content: center`** zentriert die Boxen jeder Zeile auf der Hauptachse, wenn dort noch Platz frei ist.
- **`align-items: center`** zentriert die Boxen innerhalb ihrer jeweiligen Zeile auf der Querachse.
- **`align-content: flex-start`** schiebt die Zeilen als Gruppe an den Anfang der Querachse. Bei `row` liegen sie oben. Durch `min-height: 50rem` sieht man den freien Platz darunter gut.

## Größe der einzelnen Boxen

- **`flex-basis: 10rem`** gibt den Boxen eine Ausgangsgröße von `10rem` auf der Hauptachse. Bei `row` ist das die Breite.
- **`flex-basis: auto`** orientiert sich bei `row` an der Breite der Box. Bei den Boxen 1, 2 und 3 haben wir keine feste Breite gesetzt. Hier bestimmt der Inhalt die Ausgangsgröße.
- **`flex-basis: 100%`** gibt Box 4 und 8 jeweils die volle Breite des Containers. Durch `wrap` stehen beide in einer eigenen Zeile.
- **`flex-grow`** bestimmt, wie die Boxen den freien Platz einer Zeile untereinander aufteilen. In der Startdatei wächst nur Box 6 mit. Alle anderen haben den Standardwert `0`.
- **`flex-shrink: 1`** erlaubt einer Box, bei Platzmangel in ihrer Zeile zu schrumpfen.

### Wie verteilt sich der freie Platz bei `flex-grow`?

In diesem Beispiel steht die Pizza für `400px` freien Platz. Die drei Items haben die `flex-grow`-Werte `1`, `1` und `2`. Das ergibt vier gleich große Stücke à `100px`.

![Item 1 und 2 bekommen jeweils ein Stück und wachsen um je 100 Pixel. Item 3 bekommt zwei Stücke und wächst um 200 Pixel.](images/Flexbox-Pizza.png)

## Die acht Boxen aus der Lecture

Bei einem breiten Browserfenster verteilen sich die Boxen ungefähr so auf vier Zeilen.

```text
┌─────────────────────────────────────┐
│                  8                  │
└─────────────────────────────────────┘
┌───┐                       ┌───┐ ┌───┐
│ 1 │                       │ 2 │ │ 3 │
└───┘                       └───┘ └───┘
┌─────────────────────────────────────┐
│                  4                  │
└─────────────────────────────────────┘
┌───────────────┐
│               │ ┌───────────┐
│       5       │ │     6     │ ┌─────┐
│               │ └───────────┘ │  7  │
└───────────────┘               └─────┘
```

- **Box 8** steht durch `order: -1` ganz vorne. Die anderen Boxen haben `order: 0`. Im HTML steht Box 8 weiterhin an letzter Stelle (da hatten wir in der Unterrichtseinheit ja bereits zusammen erarbeitet wie genau das funktioniert :D).
- **Zwischen Box 1 und 2** entsteht durch `margin-left: auto` auf Box 2 eine große Lücke. Der linke Außenabstand nimmt den freien Platz der Zeile auf. Für `justify-content` bleibt dann kein Platz mehr zum Verteilen.
- **Box 5 und 6** teilen sich den freien Platz im Verhältnis 2 zu 1. Bleiben zum Beispiel `9rem` übrig, bekommt Box 5 mit `flex-grow: 2` zusätzlich `6rem` und Box 6 mit `flex-grow: 1` zusätzlich `3rem`.
- **Box 5** ist mit `min-height: 12rem` höher als die anderen Boxen. Dadurch sieht man die Ausrichtung von Box 6 und 7 besonders gut, wenn alle drei in derselben Zeile stehen.
- **Box 6** steht mit `align-self: center` mittig. Das entspricht hier schon dem `align-items: center` des Containers.
- **Box 7** sitzt durch `align-self: flex-end` am unteren Rand ihrer Zeile. Mit `align-self` können wir die Ausrichtung für eine einzelne Box ändern.
