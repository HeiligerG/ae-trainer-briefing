# Live-Coding Tag 2

> Folgt [`template.md`](./template.md). Pro Happen ein Snippet
> (5–15 min). Reihenfolge **exakt**.

Voraussetzungen:

- VS Code geöffnet, im Ordner `app/` (Hauptprojekt).
- `script.js` ist im HTML eingebunden.
- Browser offen, App läuft.

---

## Snippet 1.1 – Erste Funktion (~10 min)

**Lernziel**: Eine `function` schreiben und in der Konsole
aufrufen.

**Datei**: `script.js` (neu anlegen).

**Reihenfolge**:

1. **Datei anlegen**: `script.js` im Projekt-Ordner `app/`.

2. **Im HTML einbinden** in `index.html` am Ende von `<body>`:

```html
<script src="script.js"></script>
```

3. **Tippen** in `script.js`:

```javascript
function greet(name) {
  return 'Hallo, ' + name + '!';
}

console.log(greet('Welt'));
```

**Trainer sagt**:

> "Wir legen eine Datei `script.js` an und binden sie im HTML
> ein. Achtung: das `<script>` kommt am **Ende** vom `<body>`,
> nicht im `<head>`. Sonst läuft es, bevor das DOM fertig ist."

**Was schiefgehen kann**:

- **`Uncaught ReferenceError: greet is not defined`**. Datei
  ist im falschen Ordner oder Pfad im `<script>` stimmt nicht.
- **Datei lädt, aber Konsole zeigt nichts**. `console.log`
  fehlt oder Funktion wird nicht aufgerufen.

**Überleitung**:

> "Wir haben eine Funktion. Aber wir wollen damit **das DOM**
> verändern. Das kommt als Nächstes."

---

## Snippet 2.1 – DOM-Element per JS verändern (~10 min)

**Lernziel**: Ein Element finden und seinen Text setzen.

**Datei**: `script.js` (erweitern).

**Reihenfolge**:

1. **Ergänzen** in `script.js`:

```javascript
function updateTemp(value) {
  document.getElementById('temp-value').textContent = value + ' °C';
}
```

**Trainer sagt**:

> "Wir schreiben eine Funktion `updateTemp`. Sie nimmt einen
> Wert. Sie sucht das Wertelement mit der ID `temp-value`. Sie
> setzt seinen Text mit `textContent`; die Karte mit ihren
> übrigen Kindelementen bleibt erhalten."

2. **Aufruf testen** – in der Konsole:

```javascript
updateTemp(23.4);
```

**Was schiefgehen kann**:

- **`Cannot read property 'textContent' of null`**. ID im
  JavaScript stimmt nicht mit dem HTML überein. Gross-/
  Kleinschreibung prüfen.
- **Konsole zeigt Fehler**. Datei wurde nicht gespeichert oder
  Browser wurde nicht neu geladen.

**Überleitung**:

> "Jetzt können wir Texte setzen. Aber woher kommen die
> Daten? Aus JSON. Schauen wir uns das an."

---

## Snippet 3.1 – JSON.parse und Felder lesen (~10 min)

Das folgende flache JSON ist ein isoliertes Grundlagenbeispiel,
nicht das verschachtelte Bundle-Format des Hauptprojekts.

**Lernziel**: JSON-Text in ein JavaScript-Objekt verwandeln
und Felder lesen.

**Datei**: `script.js` (erweitern).

**Reihenfolge**:

1. **Ergänzen** in `script.js`:

```javascript
function processJson(text) {
  const data = JSON.parse(text);
  console.log('Temperatur:', data.temperature);
  console.log('Items[0]:', data.items[0]);
}
```

2. **Aufruf testen** – in der Konsole:

```javascript
processJson('{"temperature": 23.4, "items": [{"t": 22.9}]}');
```

**Trainer sagt**:

> "JSON ist Text. Mit `JSON.parse` machen wir ein Objekt
> daraus. Dann können wir auf Felder zugreifen wie auf
> jedes andere Objekt: `data.temperature`."

**Was schiefgehen kann**:

- **`SyntaxError: Unexpected token`. JSON-Text ist kaputt
  (z. B. Hochkommas statt Anführungszeichen).
- **`Cannot read property 'items' of undefined`**. Feld
  fehlt im JSON-Text.

**Überleitung**:

> "So. Jetzt holen wir JSON-Daten vom Server. Mit `fetch`."

---

## Snippet 4.1 – fetch mit async/await (~10 min)

**Lernziel**: Eine `async`-Funktion schreiben, die Daten
vom Server holt.

**Datei**: `script.js` (erweitern).

**Reihenfolge**:

1. **Ergänzen** in `script.js`:

```javascript
const API_BASE = 'http://<host>:8080/api/v1';

async function getBundles(serial) {
  try {
    const url = API_BASE + '/sensors/' + serial + '/readings?page=1&page_size=10';
    const response = await fetch(url);
    if (!response.ok) throw new Error('API ' + response.status);
    const data = await response.json();
    return data.items;
  } catch (e) {
    console.warn('API nicht erreichbar:', e);
    return [];
  }
}
```

2. **Aufruf testen** – in der Konsole:

```javascript
getBundles('abc-123').then(items => console.log(items));
```

**Trainer sagt**:

> "Erst definieren wir die `API_BASE`-Konstante. Dann eine
> `async`-Funktion. `await fetch` wartet auf die Antwort.
> Wir prüfen `response.ok`. Wenn nein: Fehler werfen.
> Dann JSON lesen. Items zurückgeben."

`<host>` durch die gewählte Plattform ersetzen. Die Basis enthält
Port und `/api/v1`; die vollständige URL ergänzt `/sensors/...`.
Dieses isolierte Fetch-Beispiel gibt bei Fehlern `[]` zurück;
der Datei-Fallback folgt im Hauptprojekt bzw. an Tag 3.

**Was schiefgehen kann**:

- **TypeError: Failed to fetch**. Server nicht erreichbar
  oder CORS-Problem. `console.warn` beobachten.
- **Konsole zeigt leere Liste**. Server liefert einfach nichts.

**Überleitung**:

> "So. Heute war JavaScript-Tag. Morgen kommt API + Fallback."

---

## Snippet 5.1 – Statuslogik in der App (~10 min)

**Lernziel**: `tempStatus`-Funktion einbauen und im DOM anzeigen.

**Datei**: `script.js` (erweitern).

**Reihenfolge**:

1. **Ergänzen** in `script.js`:

```javascript
function tempStatus(temperature) {
  if (temperature < 18 || temperature > 28) return 'schlecht';
  if (temperature < 20 || temperature > 26) return 'kritisch';
  return 'gut';
}
```

2. **Status-Element anlegen** – in `index.html` innerhalb der
   Temperaturkarte nach `temp-value` (falls noch nicht vorhanden):

```html
<p id="temp-status" class="status gut">–</p>
```

3. **Im DOM anwenden** – in der Konsole:

```javascript
const status = tempStatus(23.4);
document.getElementById('temp-status').textContent = status;
```

**Trainer sagt**:

> "Erst die Funktion – klar. Dann wenden wir sie auf einen
> Wert an und schreiben das Ergebnis in ein Element im DOM.
> Genau wie bei `updateTemp`."

**Was schiefgehen kann**:

- **Status wird nicht angezeigt**. ID `temp-status`
  existiert nicht im HTML. Erst im HTML anlegen.

**Überleitung**:

> "Status-Logik läuft. Jetzt bauen wir die Verlaufsliste
> dynamisch."

---

## Snippet 6.1 – Verlaufsliste dynamisch (~10 min)

**Lernziel**: Einträge mit `createElement` ins DOM einfügen.

**Datei**: `script.js` (erweitern).

**Reihenfolge**:

1. **Ergänzen** in `script.js`:

```javascript
function addHistoryEntry(temperature, timestamp) {
  const li = document.createElement('li');

  const timeSpan = document.createElement('span');
  timeSpan.textContent = timestamp;

  const tempSpan = document.createElement('span');
  tempSpan.textContent = temperature + ' °C';

  li.appendChild(timeSpan);
  li.appendChild(tempSpan);

  document.getElementById('history-list').appendChild(li);
}
```

2. **Aufruf testen** – in der Konsole:

```javascript
addHistoryEntry(23.4, '08:30');
addHistoryEntry(22.9, '08:25');
```

**Trainer sagt**:

> "Wir erzeugen ein `<li>` **im Speicher**. Dann zwei Spans
> für Zeit und Temperatur. Wir hängen die Spans ans `<li>`,
> dann das `<li>` an die `<ul>` mit der ID `history-list`."

**Was schiefgehen kann**:

- **Eintrag erscheint nicht**. `id="history-list"` fehlt im
  HTML. Oder `<ul>` ist woanders.
- **Eintrag erscheint ohne Styling**. CSS für `.history-list
  li` fehlt.

**Überleitung**:

> "So. Wir haben heute JavaScript und JSON gelernt. Morgen
> verbinden wir das mit einer echten API."

---

## Material

- Lernleitfaden Tag 2:
  https://heiligerg.github.io/ae-raumklima-bootcamp/tag-2/
- Live-Coding-Template:
  [`./template.md`](./template.md)
