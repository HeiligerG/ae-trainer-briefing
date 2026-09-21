# Trainer-Live-Coding-Anweisung Tag 3

> Folgt [`template.md`](./template.md). **End-of-Day-Session**
> am Tag 3, Dauer 1 h.

## Einleitung (2 min)

**Trainer sagt**:

> "Heute zeigen wir die Tag-3-Lösung – das Sensor-Dropdown
> und der **echte** API-Aufruf. Wir nehmen das Skript aus
> gestern und passen es an.
>
> Wer gestern nicht fertig war: bitte vorher aufräumen."

---

## Schritt 1 – HTML: Dropdown einfügen (5 min)

**Lernziel**: Trainer zeigt den Sensor-Selektor.

### Datei

`app/index.html`.

### Was der Trainer tippt

**Vor** `<main>`:

```html
<header>
  <select id="sensor-select">
    <option value="">Sensor wählen</option>
  </select>
</header>
```

### Trainer sagt

> "Wir packen das Dropdown in ein `<header>`. Die leere
> Default-Option sorgt dafür, dass der Wert zu Beginn
> leer ist – nicht irgendein Sensor."

### Andeutungen

- **Header im Body vergessen**. Header ist im `<body>`,
  nicht im `<head>`.
- **`<select>` ohne `<option>`**. Browser zeigt eine leere
  Box.

---

## Schritt 2 – `script.js`: `API_BASE` als Konstante oben (2 min)

**Lernziel**: Trainer zeigt, dass die URL in eine Konstante
gehört.

### Datei

`app/script.js` (oben ergänzen).

### Was der Trainer tippt

```javascript
const API_BASE = 'http://<trainer-box>:3000';
```

> Trainer ersetzt `<trainer-box>` durch die **echte URL**.

### Trainer sagt

> "Eine Konstante oben. Wenn sich der Server-Name ändert,
> editieren wir nur diese Zeile."

### Andeutungen

- **Konstante in der Mitte**. JS wirft dann
  `ReferenceError`, weil Funktionen sie oben erwarten.

---

## Schritt 3 – `script.js`: `fillSensors` (10 min)

**Lernziel**: Trainer zeigt das dynamische Befüllen.

### Datei

`app/script.js`.

### Was der Trainer tippt

```javascript
async function fillSensors() {
  try {
    const response = await fetch(`${API_BASE}/sensors`);
    if (!response.ok) throw new Error('Sensors API ' + response.status);
    const sensors = await response.json();

    const select = document.getElementById('sensor-select');
    select.replaceChildren();

    sensors.forEach(s => {
      const opt = document.createElement('option');
      opt.value = s.serial;
      opt.textContent = s.room || s.serial;
      select.appendChild(opt);
    });
  } catch (e) {
    console.warn('Sensor-Liste nicht ladbar:', e);
  }
}
```

### Trainer sagt

> "Wir holen die Sensor-Liste. Wenn der Server weg ist,
> lassen wir das Dropdown einfach leer und loggen eine
> Warnung. Im Error-Fall **nicht** abstürzen."

### Andeutungen

- **`innerHTML = ''` zum Leeren benutzen**. Nicht erlaubt,
  wir nehmen `replaceChildren()`.
- **`/sensors`-Pfad falsch**. Im richtigen Backend ist es
  genau dieser Pfad – bei Unsicherheit im Trainer-Briefing
  prüfen.

---

## Schritt 4 – `script.js`: `getBundles` umstellen (5 min)

**Lernziel**: Trainer zeigt, dass die echte API-Adresse jetzt
oben steht.

### Datei

`app/script.js`.

### Was der Trainer tippt

In `getBundles`, ersetze die URL-Zeile:

```javascript
const url = `${API_BASE}/sensors/${serial}/readings?page=1&page_size=10`;
```

### Trainer sagt

> "Statt `../api/...` nehmen wir jetzt `API_BASE`. Wenn der
> Server läuft, kommen hier echte Daten. Sonst greift der
> Fallback auf `data.json`."

### Andeutungen

- **`API_BASE` Schreibweise vergessen**. Alles gross, mit
  Unterstrich.

---

## Schritt 5 – `script.js`: Event-Handler (8 min)

**Lernziel**: Trainer zeigt das `change`-Event.

### Datei

`app/script.js` (Haupt-Aufruf ersetzen).

### Was der Trainer tippt

```javascript
const select = document.getElementById('sensor-select');

select.addEventListener('change', () => {
  const serial = select.value;
  if (!serial) return;

  if (refreshTimer) clearInterval(refreshTimer);

  getBundles(serial).then(items => {
    showCurrent(items);
    renderHistory(items);
    showStatus(items);
  });
});

fillSensors();
getBundles('DEMO-001').then(items => {
  showCurrent(items);
  renderHistory(items);
  showStatus(items);
});
```

### Trainer sagt

> "Beim Wechsel lesen wir die neue `serial` und rufen
> `getBundles` auf. `if (!serial) return;` schützt davor,
> dass die Default-Option ('Sensor wählen') zum Aufruf
> führt."

> "Der erste Aufruf ohne Dropdown-Wechsel sorgt dafür,
> dass `DEMO-001` schon **vor** der ersten Sensor-Auswahl
> angezeigt wird."

### Andeutungen

- **Tab nicht neu geladen**. `F5` drücken, sonst greift der
  Event-Listener nicht.

---

## Schritt 6 – `script.js`: `refreshTimer` (Optional, Stretch) (3 min)

> Nur falls jemand Auto-Refresh will – sonst überspringen.

### Datei

`app/script.js` (oben ergänzen).

### Was der Trainer tippt

```javascript
let refreshTimer = null;
```

### Trainer sagt

> "Eine `let`-Variable (kein `const`) – sie wird im Event-
> Handler überschrieben."

---

## Schritt 7 – CSS: Layout finalisieren (10 min)

**Lernziel**: Trainer zeigt das vollständige Layout.

### Datei

`app/style.css` (Anpassungen).

### Was der Trainer tippt

```css
body {
  font-family: system-ui, sans-serif;
  background: #f5f5f5;
  color: #222;
  margin: 0;
}

header {
  background: #00695c;
  color: white;
  padding: 16px;
}

header select {
  font-size: 1rem;
  padding: 6px 12px;
  border-radius: 4px;
  border: none;
}

main {
  display: flex;
  gap: 16px;
  flex-wrap: wrap;
  padding: 16px;
  max-width: 960px;
  margin: 0 auto;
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
  font-size: 1rem;
}

@media (max-width: 600px) {
  main {
    flex-direction: column;
  }

  .card p {
    font-size: 1.5rem;
  }
}
```

### Trainer sagt

> "Header in Teal, Cards weiss, alles zentriert mit max-
> Width. Auf Mobile stapeln wir."

### Andeutungen

- **`flex-basis: 100%` für `#history-card`**. Nur so nimmt die
  Verlaufs-Karte die **ganze** Breite.

---

## Schritt 8 – Test: mit echtem Server und Fallback (5 min)

**Lernziel**: Trainer zeigt den Test.

### Trainer sagt

> "Live-Server starten, Browser öffnen.
>
> **Mit Server**: Daten kommen ohne Warnung in der Konsole.
> Mit Dropdown Sensor wechseln – Daten aktualisieren sich.
>
> **Ohne Server** (WLAN trennen oder DevTools-Offline):
> Konsole zeigt Fallback-Warnung, Daten kommen aus
> `data.json`."

### Andeutungen

- **Tab neu laden** für einen frischen Test.
- **Konsolen-Warnung als Erfolg sehen** – sie **muss**
  erscheinen, das ist das Zeichen für korrekten Fallback.

---

## Schritt 9 – Fragen & Aufräumen (5 min)

**Trainer sagt**:

> "Wer hat Fragen zur Tag-3-Lösung?
>
> Morgen: Polish, optionale Features. Wer schon was vor-
> machen will, kann gerne."

## Zusammenfassung Tag 3

- Dropdown mit dynamisch geladenen Sensoren.
- Echte API-Adresse via `API_BASE`.
- Fallback getestet.
- **Kein `localStorage`** im Code.

**Commit** am Ende.

## Wo gibt's Hilfe?

- Lernleitfaden-Projekt Tag 3:
  https://heiligerg.github.io/ae-raumklima-bootcamp/tag-3/integration/
- Fallback-Strategie-Doku:
  https://heiligerg.github.io/ae-raumklima-bootcamp/projekt/fallback-strategie/
- [Trainer-Template](./template.md).
