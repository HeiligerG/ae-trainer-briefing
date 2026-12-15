# Slot 2 – Chart.js (10–15 min)

> **Slot 2 von 4** an Tag 4. Freiwillig. Vor dem ersten
> Einsatz [Präsentations-Template](../template.md) lesen.

## Lernziel

Du kannst mit **Chart.js** einen hübschen **Verlaufsgraphen**
in deine App einbauen.

## Sag es so

> "Willkommen zu Slot 2 – Chart.js.
>
> [kurze Pause]
>
> In eurer App zeigen wir den Verlauf als Liste. Schön,
> aber langweilig. Heute machen wir daraus einen
> **Verlaufsgraphen** – wie eine kleine Wetter-App.
>
> [ans Beamer]
>
> Chart.js ist eine kleine **JavaScript-Bibliothek**, die
> das macht. Wir laden sie per CDN und übergeben unsere
> Daten. Das geht in **drei Schritten**.
>
> [kurze Pause]
>
> Schritt 1: Chart.js laden. Schritt 2: `<canvas>` ins HTML
> einfügen. Schritt 3: Daten übergeben. Fertig."

## Code (Live-Coding)

**Schritt 1** – Chart.js laden, in `index.html` im `<head>`:

```html
<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
```

**Schritt 2** – Canvas in HTML einfügen:

```html
<section class="card">
  <h1>Verlauf</h1>
  <canvas id="history-chart"></canvas>
</section>
```

**Schritt 3** – Daten übergeben in `script.js`:

```javascript
let historyChart = null;

function renderChart(items) {
  const canvas = document.getElementById('history-chart');
  const ctx = canvas.getContext('2d');

  const labels = items.map(item => item.recorded_at);
  const data = items.map(item => item.readings.bme680.temp_c);

  if (historyChart) historyChart.destroy();
  historyChart = new Chart(ctx, {
    type: 'line',
    data: {
      labels: labels,
      datasets: [{
        label: 'Temperatur (°C)',
        data: data,
        borderColor: '#26a69a',
        tension: 0.3,
      }],
    },
  });
}
```

Variable und Funktion vor dem Startaufruf platzieren. In der
vorhandenen gemeinsamen Ladefunktion `loadAndRender` aus Tag 3
**nach** `renderHistory(items);` ergänzen:

```javascript
renderChart(items);
```

Damit wird das Diagramm beim Start, Sensorwechsel und optionalen
Timer nach dem Laden gerendert. Die vorherige Chart-Instanz wird
zerstört, bevor derselbe Canvas wiederverwendet wird. Die Lade-Sperre
inklusive `finally` bleibt erhalten. Das ist nur bei gewähltem Chart-Feature nötig.

## Probier es aus

App neu laden. Unten erscheint eine hübsche Linie.

## Was schiefgehen kann

- **`<canvas>` bleibt leer**. `Chart` wurde **vor** der
  Canvas aufgerufen. Reihenfolge im HTML prüfen.
- **„Cannot read property 'getContext' of null"**. ID
  `history-chart` stimmt nicht.

## Häufige Frage

> "Müssen wir Chart.js zwingend per CDN laden?"

**Antwort**:

> "Nein, man kann es auch lokal installieren. Für heute
> reicht CDN. Wer das in Produktion will: später
> npm-Paket."

## Überleitung

> "So. Das war Chart.js. Wer Subtilität mag, geht in Slot 3
> – wir bringen Bewegung in die Karten."
