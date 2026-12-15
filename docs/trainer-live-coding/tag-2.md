# Trainer-Live-Coding-Anweisung Tag 2

> Folgt [`template.md`](./template.md). **End-of-Day-Session**
> am Tag 2, Dauer 1 h.

## Einleitung (2 min)

**Trainer sagt**:

> "Heute zeigen wir die Tag-2-Lösung – wir holen Daten aus
> `data.json`, leiten einen Status ab und zeigen einen
> Verlauf. Wir erweitern das `script.js` von gestern.
>
> Wer noch nicht fertig ist vom Tag 1: bitte **vorher**
> aufräumen. Sonst können wir heute nicht darauf aufbauen."

---

## Schritt 1 – HTML: Status-Element hinzufügen (5 min)

**Lernziel**: Trainer fügt ein neues `<p>` für den Status ein.

### Datei

`app/index.html` (erweitern).

### Was passiert

In der Temperatur-Karte wird ein Status-P-Element ergänzt.

### Was der Trainer tippt

In der `#temp-card`-Sektion, **nach** `<p id="temp-value">…`:

```html
<p id="temp-status" class="status gut">–</p>
```

### Trainer sagt

> "Der Status bekommt eine eigene ID und die Klasse `status`.
> Die konkrete Farbklasse (`gut`, `kritisch`, `schlecht`)
> setzen wir gleich per JavaScript."

### Andeutungen

- **Falsche Stelle**. Status muss **innerhalb** der
  Temperatur-Karte stehen, nicht ausserhalb.
- **Mehrere Status-IDs**. Heute zeigen wir den Status nur für
  die Temperatur (die Luftfeuchtigkeit würde analog gehen –
  das ist Stretch).

---

## Schritt 2 – CSS: Status-Stil (3 min)

**Lernziel**: Trainer zeigt `.status` und Farbklassen.

### Datei

`app/style.css` (ergänzen).

### Was der Trainer tippt

```css
.status {
  display: inline-block;
  margin-top: 8px;
  padding: 4px 12px;
  border-radius: 999px;
  font-weight: bold;
}

.status.gut      { background: #e8f5e9; color: #2e7d32; }
.status.kritisch { background: #fff3e0; color: #e65100; }
.status.schlecht { background: #ffebee; color: #c62828; }
```

### Trainer sagt

> "Drei Status-Klassen mit ihren Farben. Die `border-radius:
> 999px` macht eine Pille daraus. JavaScript setzt die
> passende Klasse."

### Andeutungen

- **Klassen-Kombinationen wie `.status.gut`**. Beide
  Klassen müssen im class-Attribut stehen.
- **`#temp-status` ID-basiertes Styling**. Lieber Klassen,
  IDs sind für JavaScript.

---

## Schritt 3 – `script.js`: Konstanten (3 min)

**Lernziel**: Trainer zeigt, dass Konstanten **oben** stehen.

### Datei

`app/script.js` (oben ergänzen).

### Was der Trainer tippt

```javascript
const MIN_GUT = 20;
const MAX_GUT = 26;
const MIN_KRITISCH = 18;
const MAX_KRITISCH = 28;
```

### Trainer sagt

> "Vier Konstanten für die Status-Schwellen. Sie sind
> bewusst **nicht** fix in der Funktion – wenn sich die
> Werte mal ändern, editieren wir nur hier oben."

### Andeutungen

- **Konstanten unter der Funktion**. Dann wirft JavaScript
  `ReferenceError`. `const` muss vor dem ersten Lesen
  definiert sein.

---

## Schritt 4 – `script.js`: `updateTemp` und `updateHum` (5 min)

**Lernziel**: Trainer zeigt die Updates-Funktionen.

### Datei

`app/script.js` (vorhandene Funktionen aus Tag 1 prüfen, nicht doppelt anlegen).

### Was der Trainer tippt

```javascript
function updateTemp(value) {
  document.getElementById('temp-value').textContent = value + ' °C';
}

function updateHum(value) {
  document.getElementById('hum-value').textContent = value + ' %';
}
```

### Trainer sagt

> "Zwei kleine Helfer-Funktionen. Sie suchen das Element
> und setzen den Text. **Nur `textContent`**, niemals
> `innerHTML`."

### Andeutungen

- **ID stimmt nicht**. `getElementById('temp-value')` muss
  exakt zum HTML passen.
- **`innerHTML` benutzen**. Schlecht, weil unsicher.

---

## Schritt 5 – `script.js`: `getBundles` mit Fallback (15 min)

**Lernziel**: Trainer zeigt die `async`-Funktion.

### Datei

`app/script.js` (WICHTIGER Schritt).

### Was der Trainer tippt

```javascript
async function getBundles(serial) {
  try {
    const url = `../api/sensors/${serial}/readings?page=1&page_size=10`;
    const response = await fetch(url);
    if (!response.ok) throw new Error(`API ${response.status}`);
    const data = await response.json();
    return data.items;
  } catch (apiError) {
    console.warn('API nicht erreichbar, fallback auf data.json:', apiError);
    const response = await fetch('data.json');
    const data = await response.json();
    return data.items;
  }
}
```

Vorher die `app/data.json` aus dem Lernenden-Projekt Tag 2
anlegen oder prüfen: ein Objekt mit `items`, darin Bundles mit
`recorded_at` und `readings.bme680.temp_c`/`hum_pct`. Zum Beispiel:

```json
{
  "items": [
    {
      "recorded_at": "2024-01-01T08:30:00Z",
      "readings": { "bme680": { "temp_c": 23.4, "hum_pct": 42.0 } }
    },
    {
      "recorded_at": "2024-01-01T08:25:00Z",
      "readings": { "bme680": { "temp_c": 22.9, "hum_pct": 43.1 } }
    },
    {
      "recorded_at": "2024-01-01T08:20:00Z",
      "readings": { "bme680": { "temp_c": 17.5, "hum_pct": 48.0 } }
    }
  ]
}
```

Das sind die Beispieldaten für `DEMO-001`. Datei und API haben
denselben Aufbau; beide Ladepfade geben direkt `data.items` zurück.

### Trainer sagt

> "Im `try` versuchen wir den API-Aufruf. Der Pfad
> `../api/...` zeigt absichtlich ins Leere – heute ist
> der Server noch nicht da. Also greift der `catch`, und
> wir laden `data.json`."

> "Wichtig: `if (!response.ok)` prüft, ob der Server einen
> Fehler-Code zurückgegeben hat. Ohne das würde ein
> HTTP-500 als Erfolg zählen."

> "`throw` schmeisst einen Fehler – JavaScript springt
> sofort in den `catch`-Block."

### Andeutungen

- **`await` vergessen**. `fetch` ist asynchron. Ohne
  `await` ist `response` ein Promise, kein Response-Objekt.
- **`response.json()` vergessen**. Dann haben wir JSON als
  String, nicht als Objekt.
- **`response.ok` ist `undefined`**. Es ist eine **Eigenschaft**,
  keine Methode – **keine** Klammern.

---

## Schritt 6 – `script.js`: `tempStatus` (5 min)

**Lernziel**: Trainer zeigt die Statuslogik.

### Datei

`app/script.js`.

### Was der Trainer tippt

```javascript
function tempStatus(temperature) {
  if (temperature < MIN_KRITISCH || temperature > MAX_KRITISCH)
    return 'schlecht';
  if (temperature < MIN_GUT || temperature > MAX_GUT)
    return 'kritisch';
  return 'gut';
}
```

### Trainer sagt

> "Wir prüfen **zuerst** die extremen Werte, dann die
> mittleren. So brauchen wir keine `else`-Zweige."

### Andeutungen

- **Reihenfolge verkehrt**. Wenn 'gut' zuerst kommt,
  klassifizieren wir alles unter 18 °C fälschlicherweise
  als 'gut'.

---

## Schritt 7 – `script.js`: `renderHistory`, `showCurrent`, `showStatus` (10 min)

**Lernziel**: Trainer zeigt drei kleine Render-Funktionen.

### Datei

`app/script.js`.

### Was der Trainer tippt

```javascript
function renderHistory(items) {
  const list = document.getElementById('history-list');
  list.replaceChildren();

  items.forEach(item => {
    const li = document.createElement('li');
    li.textContent = item.recorded_at + '  ' + item.readings.bme680.temp_c + ' °C';
    list.appendChild(li);
  });
}

function showCurrent(items) {
  updateTemp(items[0].readings.bme680.temp_c);
  updateHum(items[0].readings.bme680.hum_pct);
}

function showStatus(items) {
  const status = tempStatus(items[0].readings.bme680.temp_c);
  const el = document.getElementById('temp-status');

  el.textContent = status;
  el.classList.remove('gut', 'kritisch', 'schlecht');
  el.classList.add(status);
}
```

### Trainer sagt

> "Drei kleine Helfer. `renderHistory` leert die Liste mit
> `replaceChildren` und baut sie neu auf. `showCurrent`
> schreibt die aktuellen Werte. `showStatus` setzt Text
> und Klasse."

> "Die Punkte in `readings.bme680.temp_c` folgen den
> verschachtelten Objekten bis zum Temperaturwert. Nur die
> Feldzugriffe ändern sich; die Temperatur-Statusfunktion bleibt gleich."

### Andeutungen

- **`innerHTML = ''` benutzen**. Schlecht. Wir leeren mit
  `replaceChildren()`.
- **Klasse nicht entfernt**. Wenn wir nicht zuerst
  `classList.remove` machen, sammeln sich die alten Klassen
  an.

---

## Schritt 8 – `script.js`: Haupt-Aufruf (3 min)

**Lernziel**: Trainer zeigt das Zusammenfügen.

### Datei

`app/script.js` (am Ende). Die beiden `addHistory(...)`-Aufrufe
aus Tag 1 entfernen; allfällige gespeicherte
`updateTemp(...)`-/`updateHum(...)`-Beispielaufrufe ebenfalls.
Nur den folgenden Haupt-Aufruf behalten.

### Was der Trainer tippt

```javascript
getBundles('DEMO-001').then(items => {
  showCurrent(items);
  renderHistory(items);
  showStatus(items);
});
```

### Trainer sagt

> "Wir laden die Daten mit `getBundles`. Wenn sie zurück
> kommen, rufen wir die drei Render-Funktionen auf.
> Reihenfolge: aktuelle Werte zuerst, dann Verlauf, dann
> Status."

### Andeutungen

- **Seriennummer**. Wir nehmen `'DEMO-001'`. Die gibt der
  Trainer.
- **Mehrere Sensoren**. Dropdown kommt erst Tag 3.

---

## Schritt 9 – Test im Browser (5 min)

**Lernziel**: Trainer zeigt das Ergebnis.

### Trainer sagt

> "Browser-Tab neu laden. Konsole: Warnung über Fallback –
> das ist **erwartet**. Karten zeigen Werte. Verlaufsliste
> zeigt Items. Status zeigt 'gut' (oder 'schlecht' wenn das
> erste Bundle in der `data.json` zu extrem ist)."

### Andeutungen

- **Nichts**. Konsole prüfen – oft steht dort der entscheidende
  Hinweis.
- **Status-Pille ist nicht rund**. CSS `.status` ist nicht
  geladen.

---

## Schritt 10 – Fragen & Aufräumen (10 min)

**Trainer sagt**:

> "Wer hat Fragen zur Tag-2-Lösung?
>
> Morgen: API richtig anbinden, Sensor-Dropdown, Fallback
> aktiv testen."

## Zusammenfassung Tag 2

- `script.js` erweitert die Werte- und Verlaufsfunktionen aus Tag 1.
- Daten kommen aus `data.json` (Fallback, weil API noch
  nicht da ist).
- Status, Verlauf funktionieren.
- Konsolen-Warnung erscheint beim Start – **erwartet**.

**Commit** auf eigenen Branch am Ende.

## Wo gibt's Hilfe?

- Lernleitfaden-Projekt Tag 2:
  https://heiligerg.github.io/ae-raumklima-bootcamp/tag-2/projekt-statuslogik-verlauf/
- [Trainer-Template](./template.md).
