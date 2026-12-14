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
    <option value="DEMO-001">DEMO-001 (Demo / Datei)</option>
  </select>
</header>
```

### Trainer sagt

> "Wir packen das Dropdown in ein `<header>`. Die bekannte
> Demo-Seriennummer ist der Default und passt zum ersten
> Messwertaufruf sowie zu den Beispieldaten aus Tag 2."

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
const API_BASE = 'http://<host>:8080/api/v1';
```

> Trainer ersetzt `<host>` durch Hostname/IP der gewählten Plattform.
> Die API-Basis enthält Port und `/api/v1`, aber keinen Messwertpfad.
> `localhost` auf einem Lernenden-Laptop bezeichnet nicht die Plattform.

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
    const data = await response.json();

    const select = document.getElementById('sensor-select');
    const selectedSerial = select.value;
    const demoOption = select.querySelector('option[value="DEMO-001"]');
    select.replaceChildren(demoOption);

    data.items.forEach(s => {
      if (s.serial_number === 'DEMO-001') return;
      const opt = document.createElement('option');
      opt.value = s.serial_number;
      opt.textContent = s.serial_number;
      select.appendChild(opt);
    });
    select.value = selectedSerial;
  } catch (e) {
    console.warn('Sensor-Liste nicht ladbar:', e);
  }
}
```

### Trainer sagt

> "Wir holen die Sensor-Liste. Wenn der Server weg ist,
> bleibt der Demo-/Dateieintrag erhalten und wir loggen eine
> Warnung. Die Liste steht unter `data.items`, die Sensor-ID
> unter `serial_number`; ein Raumfeld liefert diese API nicht.
> Der Demo-Eintrag bleibt beim Start ausgewählt. `selectedSerial`
> erhält die aktuelle Auswahl, falls die Listenantwort später eintrifft."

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

Im bestehenden `catch` vor dem Dateiabruf ergänzen:

```javascript
document.getElementById('sensor-select').value = 'DEMO-001';
```

Die Datei enthält die Demo-Daten aus Tag 2. Bei einem Ausfall
nach Auswahl eines anderen Sensors wird deshalb auf den
Demo-/Dateieintrag zurückgestellt, statt dessen Werte fälschlich
dem anderen Sensor zuzuordnen. Beide Pfade behalten `return data.items`.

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

async function loadAndRender(serial) {
  if (!serial || select.disabled) return;
  select.disabled = true;
  try {
    const items = await getBundles(serial);
    showCurrent(items);
    renderHistory(items);
    showStatus(items);
  } catch (error) {
    console.warn('Daten konnten nicht geladen werden:', error);
  } finally {
    select.disabled = false;
  }
}

select.addEventListener('change', () => {
  loadAndRender(select.value);
});

fillSensors();
loadAndRender('DEMO-001');
```

### Trainer sagt

> "Beim Wechsel lesen wir die neue `serial` und rufen
> `loadAndRender` auf. Die Funktion sperrt die Auswahl vor
> dem Laden und gibt sie in `finally` immer frei – auch wenn
> API und Datei scheitern. Während des gesamten Abrufs inklusive
> Fallback verhindert der Guard weitere Aufrufe. Dadurch passt
> die angezeigte Antwort zur Auswahl, auch beim Start. Im Pflichtpfad
> gibt es keinen Timer und keine zusätzliche Fehler-UI."

> "Der erste Aufruf ohne Dropdown-Wechsel sorgt dafür,
> dass `DEMO-001` schon **vor** der ersten Sensor-Auswahl
> angezeigt wird. Er läuft genau einmal und unabhängig vom
> Erfolg der Sensorliste. Den Haupt-Aufruf aus Tag 2 ersetzen,
> nicht zusätzlich behalten. Bei einer anderen vereinbarten
> Demo-Seriennummer **alle** Vorkommen anpassen: HTML-Option
> (Wert und Text), `fillSensors`-`querySelector` und dessen
> Überspringen des Demo-Eintrags, Fallback in `getBundles`,
> Startaufruf sowie Konsolentests. Die Datei enthält passende Demo-Daten."

### Andeutungen

- **Tab nicht neu geladen**. `F5` drücken, sonst greift der
  Event-Listener nicht.

---

## Schritt 6 – Ausblick: Auto-Refresh (Optional, Stretch) (3 min)

> Nur falls jemand Auto-Refresh will – sonst überspringen.
> Den Timer bauen wir erst im freiwilligen Angebot an Tag 4.
> Für den Pflichtstand von Tag 3 wird keine Timer-Variable benötigt.

### Trainer sagt

> "Heute laden wir beim Start und beim Sensorwechsel.
> Automatisches Nachladen ist eine freiwillige Erweiterung für morgen."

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
> **API gezielt blockieren**, nicht den ganzen Browser offline setzen:
> In den DevTools nur `http://<host>:8080/api/v1/*` blockieren
> oder `API_BASE` temporär auf einen falschen API-Pfad setzen.
> Lokaler Live Server und `data.json` bleiben erreichbar.
> Nach dem Live-Lauf einen Sensorwechsel auslösen, dann frisch
> neu laden, auch ohne Sensorliste. Konsole zeigt Fallback-Warnung,
> Karten, Verlauf und Status kommen aus `data.json`; die Auswahl
> zeigt den Demo-/Dateieintrag. Danach Blockierung entfernen bzw.
> Originaladresse wiederherstellen und Live-Aufruf erneut prüfen."

### Andeutungen

- **Tab neu laden** für einen frischen Test.
- **Langsame Antwort**: API drosseln; Auswahl muss schon beim
  Start und nach Sensorwechsel bis nach dem gesamten Laden gesperrt sein.
- **Beide Pfade scheitern**: API gezielt blockieren und Datei kurz
  umbenennen. Konsole meldet Fehler, `finally` gibt die Auswahl frei.
  Danach Datei und ursprüngliche API-Erreichbarkeit wiederherstellen.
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
