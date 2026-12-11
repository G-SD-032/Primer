# HTML Einführung

## HTML Grundlagen

- **HTML** beschreibt den Inhalt und den Aufbau einer Webseite.
- **Tags** markieren ein Element. Bei `<p>Text</p>` sind `<p>` und `</p>` der öffnende und der schließende Tag.
- **Attribute** geben einem Element zusätzliche Infos. Sie stehen im öffnenden Tag, zum Beispiel `href` bei einem Link.
- **Verschachtelung** bedeutet, dass ein Element in einem anderen steckt. In unserer Liste stehen die `<li>`-Elemente im `<ul>`.

## Aufbau der Seite

- **`<!DOCTYPE html>`** steht am Anfang der Datei. Damit zeigt der Browser die Seite im Standardmodus (HTML Living Standard) an.
- **`<html lang="de">`** umschließt das Dokument. `lang="de"` gibt Deutsch als Seitensprache an.
- **`<head>`** enthält Infos zur Seite.
- **`<meta charset="UTF-8">`** legt fest, wie der Browser die Zeichen liest. So werden zum Beispiel Umlaute korrekt angezeigt.
- **`<title>`** legt den Titel im Browser-Tab fest.
- **`<body>`** enthält den sichtbaren Inhalt der Seite.

## Überschriften, Text und Listen

- **`<h1>`** ist die Hauptüberschrift der Seite.
- **`<h2>`** ist eine Überschrift der zweiten Ebene, zum Beispiel für die Tipps fürs Wochenende.
- **`<p>`** steht für einen Absatz.
- **`<b>`** hebt Text hervor. Der Browser zeigt ihn standardmäßig fett an.
- **`<ul>`** ist eine Liste mit Aufzählungspunkten.
- **`<li>`** ist ein einzelner Eintrag in einer Liste.

## Links und Bilder

- **`<a>`** erstellt einen Link. In `href` steht das Ziel.
- **Ein relativer Pfad** geht vom Ordner der aktuellen HTML Datei aus. `details.html` liegt im selben Ordner wie `index.html`.
- **Eine absolute URL** enthält die vollständige Adresse. Der Link zum Stadtplan nutzt `https://www.openstreetmap.org/`.
- **`<img>`** zeigt ein Bild. In `src` steht der Pfad zum Bild, hier `images/museumsinsel.jpg`.
- **`alt`** beschreibt das Bild. Bei einem Bild als Link kann der Text das Linkziel beschreiben.
- **`width` und `height`** geben die Breite und Höhe an. Unser Bild wird mit 640 mal 400 Pixeln angezeigt.
- **Ein Bild als Link** entsteht, wenn das `<img>` im `<a>` steht. Das zweite Foto auf der Startseite öffnet so den Stadtplan.

## Formulare

- **`<form>`** fasst die Elemente eines Formulars zusammen.
- **`<label>`** beschriftet das Textfeld. `for="interest"` verweist auf `id="interest"` im Feld.
- **`<input type="text">`** ist ein einzeiliges Textfeld.
- **`name="interest"`** gibt an, unter welchem Namen die Eingabe übertragen wird.
- **`<button type="submit">`** schickt das Formular ab.
