# Live-Coding Tag 3

> Folgt [`template.md`](./template.md). Pro Happen ein Snippet.

Voraussetzungen:

- VS Code im Projekt-Ordner `app/`.
- `script.js` und `style.css` sind eingebunden.
- App läuft im Browser.

Die Snippets zeigen einzelne Aspekte. Der kumulative Pflichtstand
mit genau einem initialen Messwertaufruf unabhängig von der
Sensorliste steht im [Abschluss-Live-Coding](../trainer-live-coding/tag-3.md).
Die Datei liefert wie die API `data.items`; bei Dateidaten wird
dort die Auswahl auf den Demo-/Dateieintrag zurückgesetzt.

---

## Snippet 2.1 – getBundles mit Fallback (~15 min)

**Lernziel**: Eine `getBundles`-Funktion mit 2-stufigem
Fallback bauen.

**Datei**: `script.js`.

**Reihenfolge**:

1. **Konstante** oben in `script.js`:

```javascript
const API_BASE = 'http://<host>:8080/api/v1';
```

`<host>` durch die gewählte Plattformadresse vom Trainer ersetzen.
Die Basis endet bei `/api/v1`; die vollständige Messwert-URL
ergänzt `/sensors/.../readings` und die Query-Parameter.

2. **Funktion** darunter:

```javascript
async function getBundles(serial) {
  try {
    const url = `${API_BASE}/sensors/${serial}/readings?page=1&page_size=10`;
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

**Trainer sagt**:

> "Erst die Konstante `API_BASE`. Dann die Funktion. Im
> `try` der API-Aufruf. Wenn der Server 'nicht ok'
> antwortet: Fehler werfen – das schickt uns in den
> `catch`. Im `catch` laden wir `data.json`."

**Was schiefgehen kann**:

- **`API_BASE is not defined`**. Konstante wurde nicht
  gespeichert oder hat einen Tippfehler.
- **Endlosschleife**. Wenn `data.json` auch 404 ist, kommt
  der Fehler trotzdem. Code bleibt stehen. Akzeptabel für
  V2-Pflicht.

**Überleitung**:

> "Funktion steht. Jetzt das Dropdown."

---

## Snippet 3.1 – Dropdown ans Event koppeln (~10 min)

**Lernziel**: Auf Sensor-Wechsel reagieren.

**Dateien**:

- `index.html` (`<select>` ist schon da)
- `script.js` (erweitern)

**Reihenfolge**:

1. **Ergänzen** in `script.js`:

```javascript
function renderBundles(items) {
  const list = document.getElementById('history-list');
  list.replaceChildren();
  for (const item of items) {
    const li = document.createElement('li');
    const timeSpan = document.createElement('span');
    timeSpan.textContent = item.recorded_at;
    const tempSpan = document.createElement('span');
    tempSpan.textContent = item.readings.bme680.temp_c + ' °C';
    li.appendChild(timeSpan);
    li.appendChild(tempSpan);
    list.appendChild(li);
  }
}
```

**Trainer sagt**:

> "Erst `renderBundles`. Liste leeren mit `replaceChildren`
> – **kein innerHTML**. Dann pro Item ein `<li>` bauen mit
> zwei Spans."

2. **Event-Bindung** – darunter in `script.js`:

```javascript
const select = document.getElementById('sensor-select');
select.addEventListener('change', async () => {
  const items = await getBundles(select.value);
  renderBundles(items);
});
```

**Was schiefgehen kann**:

- **Dropdown reagiert nicht**. Event-Listener wurde vor
  der HTML-Bereitschaft registriert. `<script>` muss am
  Ende vom `<body>` sein.

**Überleitung**:

> "Reagiert. Jetzt kümmern wir uns um Fehler."

---

## Snippet 4.1 – Fehlerbehandlung im App-Code (~10 min)

Dieses isolierte UI-Beispiel setzt die Elemente `error-message`
und `loading` aus Snippet 5.1 voraus. Vor dem Testaufruf diese
Elemente anlegen; sie erweitern nicht den Pflichtumfang.

**Lernziel**: Fehler abfangen, loggen, UI nicht crashen.

**Datei**: `script.js`.

**Reihenfolge**:

1. **Ergänzen** in `script.js`:

```javascript
async function loadAndRender(serial) {
  try {
    const items = await getBundles(serial);
    renderBundles(items);
  } catch (e) {
    console.warn('Konnte Daten nicht laden:', e);
    const errorEl = document.getElementById('error-message');
    errorEl.textContent = 'Daten konnten nicht geladen werden.';
    errorEl.hidden = false;
  } finally {
    document.getElementById('loading').hidden = true;
  }
}
```

**Trainer sagt**:

> "Im `try` laden. Im `catch` warnen und der Nutzerin eine
> Meldung zeigen. Im `finally` den Spinner aus – **immer**."

**Was schiefgehen kann**:

- **`Cannot read property 'textContent' of null`**.
  Element `#error-message` fehlt im HTML.
- **Fehler wird verschluckt**. Ohne `console.warn`
  siehst du später nicht mehr, was los war.

**Überleitung**:

> "Jetzt machen wir das Layout schön."

---

## Snippet 5.1 – Dashboard-Layout mit Karten (~10 min)

**Lernziel**: HTML-Struktur für das Dashboard aufbauen +
CSS für Karten-Anordnung.

**Dateien**:

- `index.html` (anpassen)
- `style.css` (erweitern)

**Reihenfolge**:

1. **HTML** in `index.html`:

```html
<header>
  <select id="sensor-select">
    <option value="">Sensor wählen</option>
  </select>
  <button id="refresh-btn">Aktualisieren</button>
</header>

<section class="karten">
  <section class="card" id="temp-card">
    <h1>Temperatur</h1>
    <p id="temp-value">–</p>
  </section>

  <section class="card" id="hum-card">
    <h1>Luftfeuchtigkeit</h1>
    <p id="hum-value">–</p>
  </section>
</section>

<section class="card" id="history-card">
  <h1>Verlauf</h1>
  <ul id="history-list"></ul>
</section>

<p id="error-message" class="error" hidden></p>
<p id="loading" hidden>Wird geladen …</p>
```

2. **CSS** in `style.css`:

```css
.karten {
  display: flex;
  gap: 16px;
  flex-wrap: wrap;
}

.karten .card {
  flex: 1 1 280px;
}

@media (max-width: 600px) {
  .karten {
    flex-direction: column;
  }
}

.error { color: #c62828; }
```

**Trainer sagt**:

> "Wir bauen das DOM-Layout. Header oben, Karten daneben,
> Verlauf unten. Eine Fehler- und eine Lade-Anzeige."

**Überleitung**:

> "So. Die App ist fertig. Morgen ist Polish-Tag."

---

## Snippet 6.1 (Stretch) – Auto-Refresh (~10 min)

Optionaler Anschluss an den [Tag-3-Pflichtstand](../trainer-live-coding/tag-3.md),
nicht zusätzlich zu dessen Handlern installieren. Für dieses Beispiel
gilt dessen `loadAndRender` mit Guard, `select.disabled` und `finally`
statt der isolierten UI-Funktion aus Snippet 4.1. So werden Initialabruf,
Sensorwechsel und Timer gegen überlappende Antworten geschützt.

**Lernziel**: Daten automatisch neu laden.

**Datei**: `script.js`.

**Reihenfolge**:

1. **Ergänzen**:

```javascript
function startAutoRefresh(intervalMs = 30000) {
  return setInterval(() => loadAndRender(select.value), intervalMs);
}
```

2. **Bisherigen `change`-Handler ersetzen**, keinen zweiten ergänzen.
   Timer-Variable oben anlegen; einmaligen Timerstart nach den
   vorhandenen Tag-3-Startaufrufen platzieren:

```javascript
let refreshTimer = null;

select.addEventListener('change', async () => {
  if (!select.value || select.disabled) return;
  if (refreshTimer) clearInterval(refreshTimer);
  await loadAndRender(select.value);
  refreshTimer = startAutoRefresh();
});

refreshTimer = startAutoRefresh();
```

**Trainer sagt**:

> "`setInterval` ruft die Funktion alle 30 Sekunden auf.
> Beim Wechsel stoppen wir den alten Timer mit
> `clearInterval` – sonst laufen mehrere parallel."

---

## Material

- Lernleitfaden Tag 3:
  https://heiligerg.github.io/ae-raumklima-bootcamp/tag-3/
- Fallback-Strategie:
  https://heiligerg.github.io/ae-raumklima-bootcamp/projekt/fallback-strategie/
- Live-Coding-Template:
  [`./template.md`](./template.md)
