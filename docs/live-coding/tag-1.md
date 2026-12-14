# Live-Coding Tag 1

> Folgt [`template.md`](./template.md). Pro Happen ein Snippet
> (5–15 min). Reihenfolge **exakt** einhalten.

Voraussetzungen:

- Im eigenen Codebase-Fork `uebungen/tag-1/` selbst anlegen,
  falls der Ordner fehlt (Git speichert keine leeren Ordner).
- VS Code geöffnet, im Ordner `uebungen/tag-1/`.
- Live-Server-Extension installiert.
- Browser offen.

---

## Snippet 2.1 – HTML-Grundgerüst bauen (~10 min)

**Lernziel**: Eine HTML-Datei erstellen und im Browser sehen.

**Datei**: `index.html` (neu anlegen im Ordner `uebungen/tag-1/`).

**Reihenfolge**:

1. **Anlegen**:
   - VS Code Explorer links: rechte Maustaste auf
     `uebungen/tag-1/`.
   - **New File** wählen.
   - Name: **`index.html`** (genau so, mit Punkt und `html`).
   - Enter.

2. **Tippen** – in `index.html`:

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

**Trainer sagt**:

> "Wir legen jetzt eine HTML-Datei an. Sie heisst
> `index.html`. Der Browser öffnet genau diese Datei,
> wenn wir die URL aufrufen. Im `body` schreiben wir
> unseren Text – hier `Hallo!`."

**Was schiefgehen kann**:

- **Datei heisst `index.htm`**. Browser zeigt nichts oder
  Download-Dialog. Anlegen in Gross-/Kleinschreibung prüfen.
- **Browser öffnet eine andere Datei**. Eventuell sind
  mehrere `index.html` im Workspace. Live-Server rechtsklick
  auf die richtige Datei.

**Überleitung**:

> "Jetzt seht ihr `Hallo!` im Browser. Aber unschön. Als
> nächstes zeigen wir euch, wie wir das mit CSS stylen."

(Direkt nach Happen 3)

---

## Snippet 3.1 – Karten mit IDs einsetzen (~10 min)

**Lernziel**: Eine Karte mit eindeutiger ID ins HTML einfügen.

**Datei**: `index.html` (erweitern).

**Reihenfolge**:

1. **Body ersetzen** – tippe das über dem bestehenden
   `<h1>Hallo!</h1>`:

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

2. **Speichern**, Browser-Tab aktualisieren.

**Trainer sagt**:

> "Wir ersetzen den `<h1>` durch ein `<main>` mit zwei
> Karten. Jede Karte hat `class="card"` – das brauchen wir
> gleich für CSS. Und jede hat eine eigene `id` – damit
> JavaScript sie später findet."

**Was schiefgehen kann**:

- **Karten erscheinen nicht**. Vergewissere dich: das
  `<main>` ist **innerhalb** von `<body>`. Passende
  Klammerung prüfen.
- **Konsole zeigt HTML-Parse-Fehler**. Klammern zählen
  – jedes `<section>` braucht ein `</section>`.

**Überleitung**:

> "Jetzt sind zwei Karten da, aber noch ohne Styling. Das
> machen wir als nächstes."

(Direkt nach Happen 4)

---

## Snippet 4.1 – `style.css` anlegen und Karte stylen (~10 min)

**Lernziel**: Eine CSS-Datei erstellen, einbinden und eine
Karte stylen.

**Dateien**:

- `style.css` (neu anlegen)
- `index.html` (erweitern, um CSS einzubinden)

**Reihenfolge**:

1. **CSS-Datei anlegen** – `style.css` im selben Ordner.

2. **Tippen** – in `style.css`:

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

3. **CSS einbinden** – in `index.html` zwischen `<title>` und
   `</head>`:

```html
<link rel="stylesheet" href="style.css">
```

**Trainer sagt**:

> "Wir legen eine separate Datei für CSS an. So bleibt
> HTML sauber. Wir binden die Datei mit einem `<link>` im
> `<head>` ein. Der Browser lädt die Stile dann automatisch."

**Was schiefgehen kann**:

- **Stil greift nicht**. Pfad prüfen: `style.css` muss im
  **gleichen** Ordner wie `index.html` liegen.
- **`href="styles.css"` mit 's'**. Tippfehler. Browser lädt
  dann eine 404-Seite für die CSS.

**Überleitung**:

> "Die Karten sehen jetzt hübsch aus. Jetzt machen wir sie
> nebeneinander mit Flexbox."

(Direkt nach Happen 5)

---

## Snippet 5.1 – Flexbox-Layout (~10 min)

**Lernziel**: Karten nebeneinander anordnen.

**Datei**: `style.css` (erweitern).

**Reihenfolge**:

1. **Ergänzen** in `style.css`:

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

**Trainer sagt**:

> "Mit `display: flex` wird `<main>` zum Flex-Container.
> Seine direkten Kinder – unsere Karten – werden zu
> Flex-Items. `gap: 16px` setzt den Abstand. `flex-wrap:
> wrap` lässt sie umbrechen, wenn der Platz nicht reicht."

**Was schiefgehen kann**:

- **Karten sind gleich breit wie der Bildschirm**. `flex: 0 0
  280px` wurde vergessen. Ohne diese Regel dehnen sich die
  Karten aus.
- **Unterschiedliche Höhen**. Flexbox streckt Items auf gleiche
  Höhe per Default. Falls stört: `align-items: flex-start`.

**Überleitung**:

> "Auf dem Desktop sieht's jetzt gut aus. Jetzt machen wir's
> mobil."

(Direkt nach Happen 6)

---

## Snippet 6.1 – Media-Query für Mobile (~10 min)

**Lernziel**: Layout auf Mobile anpassen.

**Datei**: `style.css` (erweitern).

**Reihenfolge**:

1. **Ergänzen** in `style.css`:

```css
@media (max-width: 600px) {
  main {
    flex-direction: column;
  }
}
```

**Trainer sagt**:

> "Das `@media (max-width: 600px)` sagt: **nur** wenn der
> Bildschirm höchstens 600 px breit ist, stapeln wir die
> Karten (`flex-direction: column`). Auf grösseren
> Bildschirmen gilt das nicht – wir haben ja Flexbox-Reihen."

**Was schiefgehen kann**:

- **Karten stapeln sich auch am Desktop**. Klammerung
  prüfen – `@media { … }` muss **geschlossen** sein.
- **Reagiert gar nicht**. Browser-Tab **wirklich** neu laden
  (Cache!). Oder DevTools öffnen, Mobile-Modus togglen.

**Überleitung**:

> "So. Heute waren das die Web-App-Grundlagen. Morgen
> geht's mit JavaScript weiter."

---

## Material

- Lernleitfaden Tag 1:
  https://heiligerg.github.io/ae-raumklima-bootcamp/tag-1/
- Live-Coding-Template:
  [`./template.md`](./template.md)
