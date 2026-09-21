# Präsentation Tag 1

> Folgt [`template.md`](./template.md). Vor dem ersten Einsatz
> lesen.

Tag 1: **Einstieg, Web-App Basics, erste Oberfläche**.

| Happen | Thema | Dauer | Live-Coding |
|---|---|---|---|
| 1 | Was ist eine Web-App? | ~10 min | – (kein Code) |
| 2 | HTML-Grundgerüst | ~10 min | `live-coding/tag-1/` Snippet 2.1 |
| 3 | HTML-Elemente | ~10 min | `live-coding/tag-1/` Snippet 3.1 |
| 4 | CSS-Grundlagen | ~10 min | `live-coding/tag-1/` Snippet 4.1 |
| 5 | CSS-Flexbox | ~10 min | `live-coding/tag-1/` Snippet 5.1 |
| 6 | Responsive Design | ~10 min | `live-coding/tag-1/` Snippet 6.1 |

---

## Happen 1 – Was ist eine Web-App? (~10 min)

**Lernziel**: Du kannst in einem Satz erklären, was eine Web-App ist
und welche drei Teile zusammenspielen.

**Sag es so**:

> "Willkommen zum Bootcamp. In dieser Woche bauen wir eine
> Web-App. Eine **Web-App** ist ein Programm, das im **Browser**
> läuft. Du öffnest sie nicht wie ein Word-Dokument vom Desktop.
> Du öffnest sie über eine **URL**, eine Web-Adresse.
>
> [5 Sekunden warten]
>
> Beispiel: `https://app.example.com/dashboard`.
>
> Drei Dinge spielen zusammen. Der **Browser** zeigt die App an.
> Der **Server** liefert die Daten. Die **URL** sagt dem Browser,
> welche App er öffnen soll.
>
> [kurze Pause]
>
> Wir bauen in dieser Woche eine kleine Web-App. Sie zeigt
> **Temperatur** und **Luftfeuchtigkeit** aus einem Sensor an.
> Der Browser zeigt unsere App. Der Server liefert die Daten.
> Die URL öffnen wir am Ende der Woche im Browser."

**Zeige es**:

1. Öffne den Browser.
2. Tippe eine URL in die Adresszeile.
3. Sag: "Diese URL ist es, die wir bauen."

**Häufige Frage**:

> "Was ist der Unterschied zwischen einer Web-App und einer Webseite?"

**Antwort**:

> "Eine Webseite zeigt vor allem **Informationen** – Texte,
> Bilder, Videos. Eine Web-App **macht etwas** – sie rechnet,
> sie speichert, sie steuert. Unsere App zeigt Sensordaten an.
> Das ist eher eine Web-App."

**Überleitung**:

> "Jetzt schauen wir uns an, wie der Browser überhaupt eine
> Webseite darstellt. Wir beginnen mit dem HTML-Grundgerüst."

---

## Happen 2 – HTML-Grundgerüst (~10 min)

**Lernziel**: Du kannst ein HTML-Grundgerüst
(`doctype`, `html`, `head`, `body`) selber hinschreiben und weisst,
wofür jeder Teil da ist.

**Sag es so**:

> "HTML ist die Sprache des Browsers. Sie sagt dem Browser,
> **was** auf der Seite ist – Text, Bilder, Buttons.
>
> HTML besteht aus **Tags**. Ein Tag steht in spitzen Klammern.
> Die meisten Tags haben ein Anfang- und ein Schluss-Tag.
> Beispiel: `<p>Hallo</p>`.
>
> [kurze Pause]
>
> Jede HTML-Seite hat **diesen** Aufbau. Ich nenne ihn
> **Grundgerüst**."

**Code** (im Live-Coding Snippet 2.1, mit den Lernenden
Schritt für Schritt aufbauen):

```html
<!DOCTYPE html>
<html lang="de">
<head>
  <meta charset="UTF-8">
  <title>Meine App</title>
</head>
<body>
  <h1>Hallo!</h1>
</body>
</html>
```

**Probier es aus**: Browser zeigt "Hallo!" als grosse Überschrift.

**Häufige Frage**:

> "Muss das immer `lang="de"` sein?"

**Antwort**:

> "Ja, bei deutschsprachigen Seiten. Es gibt dem Browser
> und Suchmaschinen einen Hinweis auf die Sprache. Bei
> englischen Seiten nimmst du `lang="en"`."

**Überleitung**:

> "Das war das Skelett. Jetzt füllen wir es mit **Elementen**."

---

## Happen 3 – HTML-Elemente (~10 min)

**Lernziel**: Du kannst die wichtigsten HTML-Elemente
(`h1`, `p`, `div`, `span`, `main`, `section`) einsetzen und mit
**Klassen** und **IDs** versehen.

**Sag es so**:

> "Wir haben jetzt das Skelett. Jetzt kommt der **Inhalt**.
> HTML hat verschiedene **Elemente** für verschiedene Zwecke.
>
> [kurze Pause]
>
> **`h1`, `h2`, `h3`** sind Überschriften. 1 ist die grösste,
> 3 eine kleine. **`p`** ist ein Text-Absatz. **`div`** ist ein
> Container ohne besondere Bedeutung. **`span`** ist ein
> Container für einzelne Wörter im Text. **`main`** ist der
> Hauptbereich. **`section`** ist ein thematischer Abschnitt.
>
> [ans Beamer]"

**Code** (im Live-Coding Snippet 3.1):

```html
<main>
  <section class="card" id="temp-card">
    <h1>Temperatur</h1>
    <p>23.4 °C</p>
  </section>

  <section class="card" id="hum-card">
    <h1>Luftfeuchtigkeit</h1>
    <p>42 %</p>
  </section>
</main>
```

**Probier es aus**: Browser zeigt zwei Karten mit Überschrift und
Text, aber noch **ohne Styling**.

**Trainer sagt**:

> "Beachte: beide Karten haben `class="card"`. Das brauchen
> wir gleich für CSS. Jede Karte hat eine eigene `id`. Damit
> können wir sie später per JavaScript ansprechen."

**Überleitung**:

> "Die Karten sehen noch nackt aus. Jetzt geben wir ihnen ein
> Styling. Wir wechseln zu CSS."

---

## Happen 4 – CSS-Grundlagen (~10 min)

**Lernziel**: Du kannst CSS-Selektoren, Farben, Schrift und das
Box-Modell gezielt einsetzen.

**Sag es so**:

> "CSS ist die Sprache für das **Aussehen**. Es sagt dem
> Browser, **wie** die Elemente aussehen – Farbe, Grösse, Schrift,
> Position.
>
> CSS besteht aus **Regeln**: Ein **Selektor** wählt Elemente aus.
> In den geschweiften Klammern stehen die **Eigenschaften**.
>
> [kurze Pause]
>
> Es gibt vier **Selektor-Typen**:
>
> - `h1` wählt alle `<h1>`-Tags.
> - `.card` wählt alle Elemente mit `class="card"`.
> - `#temp-card` wählt genau ein Element mit `id="temp-card"`.
> - `.card h1` wählt alle `<h1>` **innerhalb** von Karten.
>
> [ans Beamer]"

**Code** (im Live-Coding Snippet 4.1) – `style.css`:

```css
.card {
  background: white;
  color: #222;
  padding: 16px;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.card h1 {
  font-size: 1.5rem;
  margin: 0 0 8px;
}

.card p {
  font-size: 1rem;
  color: #555;
}
```

**Probier es aus**: Karten bekommen weissen Hintergrund, runde
Ecken, Schatten.

**Box-Modell** (5 Sekunden warten, dann zeigen):

> "Jedes Element hat vier Boxen: **margin** aussen, **border**
> rundherum, **padding** innen, **content** in der Mitte.
> Wir nutzen heute vor allem padding und border-radius."

**Überleitung**:

> "Jetzt haben wir einzelne Karten. Aber wir wollen sie
> nebeneinander. Dafür nehmen wir Flexbox."

---

## Happen 5 – CSS-Flexbox (~10 min)

**Lernziel**: Du kannst mit **Flexbox** mehrere Karten
nebeneinander oder untereinander anordnen.

**Sag es so**:

> "Bisher sind die Karten untereinander. Wir wollen sie
> **nebeneinander**. Dafür gibt es **Flexbox**.
>
> Flexbox ist einfach. Wir setzen auf den Container
> `display: flex` und fertig. Mehr brauchen wir nicht.
>
> [kurze Pause]
>
> Die wichtigsten Eigenschaften sind:
>
> - `flex-direction`: `row` (nebeneinander) oder `column`
>   (untereinander).
> - `gap`: Abstand zwischen den Items.
> - `flex-wrap`: `wrap` lässt Items in eine neue Zeile umbrechen.
>
> [ans Beamer]"

**Code** (im Live-Coding Snippet 5.1) – Ergänzung in `style.css`:

```css
main {
  display: flex;
  gap: 16px;
  flex-wrap: wrap;
}
.card {
  flex: 0 0 280px;
  /* bestehende Stile bleiben */
}
```

**Probier es aus**: zwei Karten nebeneinander.

**Häufige Frage**:

> "Was bedeutet `flex: 0 0 280px`?"

**Antwort**:

> "Drei Werte: `flex-grow`, `flex-shrink`, `flex-basis`.
> `0` = wächst nicht, schrumpft nicht. `280px` = bleibt 280
> Pixel breit. Ohne diese Regel würden sich die Karten den
> Platz teilen."

**Überleitung**:

> "Auf einem grossen Bildschirm sehen die Karten jetzt gut
> aus. Aber auf einem Handy? Wir machen die App responsive."

---

## Happen 6 – Responsive Design (~10 min)

**Lernziel**: Du kannst mit einer **`@media`-Query** das Layout
für mobile Bildschirme anpassen.

**Sag es so**:

> "Bisher sieht die App auf einem grossen Bildschirm gut aus.
> Auf einem Handy aber nicht. Da wollen wir die Karten
> untereinander.
>
> Dafür gibt es `@media`-Queries. Das sind **Regeln**, die nur
> unter bestimmten Bedingungen gelten.
>
> [kurze Pause]
>
> Beispiel – ich schreibe das mal an die Tafel:
>
> ```css
> @media (max-width: 600px) {
>   .karten { flex-direction: column; }
> }
> ```
>
> Das heisst: **Wenn der Bildschirm maximal 600 Pixel breit
> ist**, dann stapele die Karten.
>
> [ans Beamer]"

**Code** (im Live-Coding Snippet 6.1) – Ergänzung in `style.css`:

```css
@media (max-width: 600px) {
  main {
    flex-direction: column;
  }
}
```

**Probier es aus**: Browser-Fenster schmaler machen. Karten
stapeln sich automatisch.

**Trainer sagt**:

> "Verkleinert das Browser-Fenster auf unter 600 Pixel. Ihr
> werdet sehen, die Karten stapeln sich von alleine."

**Überleitung**:

> "So. Theorie-Block zu Ende. Wir machen eine kurze Pause.
> Danach zeigen wir euch die Übung – eine Mini-Web-App, die
> ihr komplett selber baut, mit dem WOW-Effekt."

---

## Material zur Wieder-Verwendung

- Lernleitfaden Tag 1:
  https://heiligerg.github.io/ae-raumklima-bootcamp/tag-1/
- Sprachstil V2 (Verbindlich):
  https://heiligerg.github.io/ae-raumklima-bootcamp/sprachstil-v2/
- Übungs-Tag-1 folgt
  [`uebung-schritt-template`](https://heiligerg.github.io/ae-raumklima-bootcamp/uebungen/uebung-schritt-template/)
