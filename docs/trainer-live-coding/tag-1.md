# Trainer-Live-Coding-Anweisung Tag 1

> Folgt [`template.md`](./template.md). **End-of-Day-Session**
> am Tag 1, Dauer 1 h.

## Einleitung (2 min)

**Trainer sagt**:

> "Heute zeigen wir die Lösung für Tag 1 – das Dashboard mit
> zwei Karten, einer Verlaufsliste, und einem CSS-Layout, das
> auf Desktop und Mobile gut aussieht. Ich baue das zusammen
> mit euch. Am Ende habt ihr alle den **gleichen Stand**.
>
> Wer schon fertig ist und mehr machen will, kann sich an die
> optionalen Features wagen – siehe Tag-4-Slots."

## Schritt 1 – `index.html` anlegen (5 min)

**Lernziel**: Trainer zeigt das HTML-Grundgerüst.

### Datei

`app/index.html` (neu anlegen).

### Was passiert

Wir legen das HTML-Gerüst an mit zwei Karten und einer
Verlaufsliste.

### Was der Trainer tippt

```html
<!DOCTYPE html>
<html lang="de">
<head>
  <meta charset="UTF-8">
  <title>Raumklima Monitor</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <main>
    <section class="card" id="temp-card">
      <h1>Temperatur</h1>
      <p id="temp-value">–</p>
    </section>

    <section class="card" id="hum-card">
      <h1>Luftfeuchtigkeit</h1>
      <p id="hum-value">–</p>
    </section>
  </main>

  <section class="card" id="history-card">
    <h1>Verlauf</h1>
    <ul id="history-list"></ul>
  </section>

  <script src="script.js"></script>
</body>
</html>
```

### Trainer sagt

> "Im Body haben wir ein `<main>` mit zwei Karten für
> Temperatur und Luftfeuchtigkeit. Darunter kommt eine
> dritte Karte mit der Verlaufsliste. Ganz unten
> das `<script>`."

### Andeutungen

- **Vergiss die IDs**. Ohne `id="temp-value"` findet das
  JavaScript gleich nichts.
- **Reihenfolge Klammern**: jede `<section>` braucht ein
  `</section>`.

---

## Schritt 2 – `style.css` anlegen (10 min)

**Lernziel**: Trainer zeigt das CSS-Layout.

### Datei

`app/style.css` (neu anlegen).

### Was passiert

Wir stylen die Karten und ordnen sie mit Flexbox an.

### Was der Trainer tippt

```css
body {
  font-family: system-ui, sans-serif;
  background: #f5f5f5;
  color: #222;
  margin: 0;
}

main {
  display: flex;
  gap: 16px;
  flex-wrap: wrap;
  padding: 16px;
}

.card {
  flex: 1 1 280px;
  background: white;
  border-radius: 8px;
  padding: 16px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.card h1 {
  font-size: 1rem;
  color: #555;
  margin: 0 0 8px;
}

.card p {
  font-size: 2rem;
  color: #222;
  margin: 0;
}

#history-card {
  flex-basis: 100%;
}

#history-list {
  list-style: none;
  padding: 0;
  margin: 0;
}

#history-list li {
  padding: 8px 0;
  border-bottom: 1px solid #eee;
}

@media (max-width: 600px) {
  main {
    flex-direction: column;
  }
}
```

### Trainer sagt

> "Flexbox legt die Karten nebeneinander. `flex-wrap: wrap`
> lässt sie umbrechen. Auf schmalen Bildschirmen unter 600
> Pixel stapeln wir mit `flex-direction: column`."

### Andeutungen

- **`flex: 1 1 280px`** vergessen → Karten dehnen sich auf
  den ganzen Bildschirm.
- **`@media (max-width: 600px)`** vergessen → Mobile sieht
  aus wie Desktop.
- **`text-align` für `<p>`**. Nicht nötig mit `margin: 0`.

---

## Schritt 3 – `script.js`: Werte und Verlauf (10 min)

**Lernziel**: Trainer zeigt die drei bereits im Projekt verlangten
Funktionen zum Setzen der Werte und Hinzufügen von Verlaufseinträgen.

### Datei

`app/script.js` (neu anlegen).

### Was passiert

Die Werte lassen sich per Konsole setzen. Zwei Beispielaufrufe
füllen den Verlauf bereits beim Laden der Seite.

### Was der Trainer tippt

```javascript
function updateTemp(value) {
  document.getElementById('temp-value').textContent = value + ' °C';
}

function updateHum(value) {
  document.getElementById('hum-value').textContent = value + ' %';
}

function addHistory(temp, time) {
  const li = document.createElement('li');
  li.textContent = time + '  ' + temp + ' °C';
  document.getElementById('history-list').appendChild(li);
}

addHistory(23.0, '08:00');
addHistory(22.7, '08:05');
```

### Trainer sagt

> "`updateTemp` und `updateHum` ändern nur das Wertelement,
> nicht die ganze Karte. `addHistory` hängt einen Eintrag an.
> Morgen ersetzen wir die Beispielaufrufe durch geladene Daten."

In der Browser-Konsole wie im Projekt testen:

```javascript
updateTemp(23.4);
updateHum(42);
```

Die zusätzlichen sieben Minuten liegen innerhalb der bestehenden
einstündigen Session; es kommt kein weiterer Stoff hinzu.

### Andeutungen

- **Datei fehlt komplett**. Browser zeigt im DevTools
  `Failed to load resource`. Wir wollen aber keine
  Überraschung am Tag 2.

---

## Schritt 4 – Test in Browser (5 min)

**Lernziel**: Trainer zeigt, dass die App startet.

### Trainer sagt

> "Live-Server starten, Browser auf die URL, prüfen: zwei
> Karten sichtbar? Nach `updateTemp(23.4)` und `updateHum(42)`
> beide Werte da? Zwei Verlaufseinträge nach Reload? Wenn ja: gut.
> Einen Temperaturstatus ergänzen wir erst morgen."

### Andeutungen

- **Nichts sichtbar**. CSS wurde nicht eingebunden.
  `style.css` im `<head>` prüfen.
- **Karten untereinander**. `display: flex` fehlt.

---

## Schritt 5 – Fragen & Aufräumen (10 min)

**Trainer sagt**:

> "Wer hat noch eine Frage zur Tag-1-Lösung?
>
> Wer will: macht die App **live** auf dem Beamer, holt sich
> Hilfe bei einem Trainer, oder arbeitet schon an Tag-2-Sachen.
>
> Wer fertig ist: bitte **committen und pushen** auf euren
> Branch.
>
> Morgen: Daten aus `data.json` laden, Statuslogik,
> Verlauf."

### Häufige Fragen

- **"Kann ich die Karten-Farben anders haben?"** "Ja, wähle
  deine eigenen Farben. Wir machen das in Tag 4 Polish."
- **"Muss die Verlaufsliste schon voll sein?"** "Zwei
  Beispieleinträge sind heute da; geladene Messwerte kommen Tag 2."
- **"Was, wenn ich andere IDs gewählt habe?"** "Dann musst du
  Tag 2 entsprechend anpassen – oder die IDs jetzt umbenennen."

---

## Zusammenfassung Tag 1

Am Ende der Session hat **jede/r Lernende**:

- `app/index.html` mit zwei Karten + Verlaufsliste.
- `app/style.css` mit Layout, Flexbox, Mobile-Query.
- `app/script.js` mit `updateTemp`, `updateHum`, `addHistory`
  und den zwei Verlauf-Beispielaufrufen.
- Browser zeigt das Dashboard.

**Pflicht-Commits**: Stand am Ende der Session committen.

## Wo gibt's Hilfe?

- Diese Anweisung: trainers/briefing.
- Lernleitfaden-Tag-1-Projekt:
  https://heiligerg.github.io/ae-raumklima-bootcamp/tag-1/projekt-dashboard/
- Trainer-Kollegen bei konzeptuellen Fragen.
