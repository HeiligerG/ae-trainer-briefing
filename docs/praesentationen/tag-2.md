# Präsentation Tag 2

> Folgt [`template.md`](./template.md). Vor dem ersten Einsatz
> lesen.

Tag 2: **JSON, API, Fetch, Statuslogik, Verlauf**.

| Happen | Thema | Dauer | Live-Coding |
|---|---|---|---|
| 1 | JavaScript-Grundlagen | ~10 min | `live-coding/tag-2/` Snippet 1.1 |
| 2 | DOM + textContent | ~10 min | `live-coding/tag-2/` Snippet 2.1 |
| 3 | JSON | ~10 min | `live-coding/tag-2/` Snippet 3.1 |
| 4 | fetch + async/await | ~10 min | `live-coding/tag-2/` Snippet 4.1 |
| 5 | Statuslogik | ~10 min | `live-coding/tag-2/` Snippet 5.1 |
| 6 | Verlaufsliste | ~10 min | `live-coding/tag-2/` Snippet 6.1 |

---

## Happen 1 – JavaScript-Grundlagen (~10 min)

**Lernziel**: Du kannst eine Variable deklarieren und eine
Funktion schreiben und aufrufen.

**Sag es so**:

> "Willkommen zu Tag 2. Heute lernen wir **JavaScript**.
> JavaScript ist die Sprache des **Browsers**. Mit JavaScript
> können wir das DOM verändern und reagieren – zum Beispiel
> auf einen Klick.
>
> [kurze Pause]
>
> Eine Sache vorweg: **JavaScript ist nicht Java**. Die zwei
> Sprachen haben ähnliche Namen, aber das war's. JavaScript
> läuft im Browser. Java läuft auf Servern. Verschiedene Dinge.
>
> [kurze Pause]
>
> Heute lernen wir drei Grundbegriffe: **Variable**,
> **Funktion** und **Aufruf**.
>
> Eine Variable ist ein Name für einen Wert. Beispiel:
> `const apiBase = 'http://<host>:8080/api/v1';`
>
> `const` heisst: bleibt gleich. Es gibt auch `let` – das
> kann sich ändern.
>
> Eine Funktion ist ein Code-Block, den wir mehrmals
> aufrufen können. Beispiel:
>
> `function greet(name) { return 'Hallo, ' + name + '!'; }`
>
> Wir nennen einen Parameter (`name`) und wir geben mit
> `return` einen Wert zurück.
>
> Eine Funktion tut nichts, bis wir sie aufrufen:
>
> `greet('Gianluca');`"

**Code** (im Live-Coding Snippet 1.1) – in der Konsole:

```javascript
function greet(name) {
  return 'Hallo, ' + name + '!';
}
const t = greet('Welt');
console.log(t);
```

**Probier es aus**: Konsole zeigt `Hallo, Welt!`.

**Überleitung**:

> "Jetzt haben wir eine Funktion im Code. Aber wir wollen
> damit das DOM **verändern**. Das schauen wir jetzt an."

---

## Happen 2 – DOM und textContent (~10 min)

**Lernziel**: Du kannst ein DOM-Element per ID finden und seinen
Text mit `textContent` ändern.

**Sag es so**:

> "Heute lernen wir das **DOM** kennen. DOM steht für
> *Document Object Model*. Das ist der **Baum** aus allen
> HTML-Elementen deiner Seite.
>
> [kurze Pause]
>
> Beispiel: Der `<body>` enthält ein `<main>`, das enthält
> mehrere `<section>`s, jede enthält `<h1>` und `<p>`.
> Ein **Baum**.
>
> [ans Beamer]
>
> Wir können Elemente **finden** und **verändern** mit
> JavaScript. Das wichtigste Werkzeug ist
> `document.getElementById`. Wir geben eine ID – zum Beispiel
> `'temp-value'` – und kriegen das Wertelement zurück.
>
> [kurze Pause]
>
> Und das goldene Werkzeug zum **Text Setzen** ist
> `textContent`. Schreib:
>
> `element.textContent = '23.4 °C';`
>
> Der Browser zeigt den neuen Text **sofort** an."

**Code** (im Live-Coding Snippet 2.1):

```javascript
const element = document.getElementById('temp-value');
element.textContent = '23.4 °C';
```

**Probier es aus**: Auf der gerade laufenden App wechselt der
Wert in der Temperatur-Karte auf `23.4 °C`. Überschrift und
übrige Kindelemente bleiben erhalten, weil wir nicht `temp-card` überschreiben.

**Die goldene Regel**:

> "Es gibt **eine** andere Methode: `innerHTML`. Die kann
> **HTML-Code** ausführen. Das ist **gefährlich**. Wir
> benutzen in diesem Bootcamp **immer** `textContent`. Punkt."

**Überleitung**:

> "So. Daten lesen kommt jetzt. Wir schauen uns JSON an."

---

## Happen 3 – JSON (~10 min)

**Lernziel**: Du kannst JSON lesen und die wichtigsten Felder
herauspicken.

**Sag es so**:

> "**JSON** ist das **Daten-Format**, mit dem wir arbeiten
> werden. Es steht für *JavaScript Object Notation*.
>
> Es ist **Text**. Sieht aus wie JavaScript, ist aber nur
> Text. Wir können es über das Netz schicken oder in eine
> Datei schreiben.
>
> [ans Beamer]
>
> Es gibt **zwei** Strukturen:
>
> - `{ "key": "value" }` – ein **Objekt** mit
>   Schlüssel-Wert-Paaren.
> - `[1, 2, 3]` – eine **Liste** von Werten.
>
> Ihr könnt beides **verschachteln**. Eine Liste von Objekten
> ist sehr häufig.
>
> [kurze Pause]
>
> In JavaScript verwandeln wir JSON mit zwei Funktionen:
>
> - `JSON.parse(text)` – Text wird zu JavaScript-Objekt.
> - `JSON.stringify(obj)` – Objekt wird zu Text.
>
> Die brauchen wir oft."

**Code** (im Live-Coding Snippet 3.1) – in der Konsole:

Isoliertes flaches Grundlagenbeispiel, nicht das Projektformat:

```javascript
const text = '{"temperature":23.4,"humidity":42}';
const data = JSON.parse(text);
data.temperature;
```

**Probier es aus**: Konsole zeigt `23.4`.

**Überleitung**:

> "So. Jetzt wissen wir, wie JSON aussieht. Jetzt holen wir
> JSON-Daten vom Server. Mit `fetch`."

---

## Happen 4 – fetch + async/await (~10 min)

**Lernziel**: Du kannst mit `fetch()` und `async/await` Daten
von einem Server laden.

**Sag es so**:

> "Heute lernen wir **fetch**. `fetch` ist eine eingebaute
> Funktion im Browser. Sie ruft eine **URL** auf und liefert
> die Antwort.
>
> [kurze Pause]
>
> Aber `fetch` ist **asynchron** – der Server braucht Zeit.
> JavaScript wartet **nicht** einfach. Wir müssen sagen:
> 'Warte hier, bis die Antwort da ist'. Das machen wir mit
> `await`.
>
> `await` geht nur in `async`-Funktionen. Drum schreiben wir:
>
> `async function getData() { const response = await fetch(url); … }`
>
> [ans Beamer]
>
> Eine wichtige Sache: `fetch` **wirft** nicht automatisch
> bei Fehler-Codes. Wenn der Server 404 oder 500 zurückgibt,
> bekommen wir trotzdem eine Antwort – aber `response.ok` ist
> **false**. Drum **müssen** wir das prüfen:
>
> `if (!response.ok) throw new Error('API ' + response.status);`"

**Code** (im Live-Coding Snippet 4.1):

```javascript
async function getBundles(serial) {
  try {
    const url = 'http://<host>:8080/api/v1/sensors/' + serial + '/readings';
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

**Probier es aus**: in der App: Funktion aufrufen, Console
zeigt die empfangenen Daten oder eine Warnung.

`<host>` ist Hostname/IP der gewählten Plattform. Oben steht eine
vollständige Endpunkt-URL; die API-Basis allein endet bei `/api/v1`.
Dieses isolierte Fetch-Beispiel liefert im Fehlerfall `[]`;
der Datei-Fallback gehört zum separaten Hauptprojekt.

**Überleitung**:

> "Wir können jetzt Daten holen. Aber wie zeigen wir dem
> Nutzer, welchen Temperaturstatus R1 liefert? Mit
> **Statuslogik**."

---

## Happen 5 – Statuslogik (~10 min)

**Lernziel**: Du kannst aus einem Temperaturwert einen Status
ableiten (gut / kritisch / schlecht).

**Sag es so**:

> "Heute zeigen wir der Nutzerin den **Temperaturstatus**:
> **gut**, **kritisch** oder **schlecht**. Keine Gesamtbewertung
> der Luftqualität und kein Feuchtestatus. Wir brauchen
> **Schwellenwerte**.
>
> [ans Tafel / Beamer]
>
> Aus dem abgestimmten **Bootcampmodell R1**, von EDB dokumentiert:
>
> - **gut**: 20 bis 26 °C einschliesslich
> - **kritisch**: 18 bis unter 20 oder über 26 bis 28 °C
> - **schlecht**: unter 18 oder über 28 °C
>
> [kurze Pause]
>
> Wir schreiben eine **Funktion**. Sie nimmt einen
> Temperaturwert entgegen und gibt einen **Status** zurück.
>
> Die Reihenfolge im Code ist wichtig: wir prüfen **zuerst**
> die extremen Fälle, dann die mittleren.
>
> 1. Wenn der Wert **ausserhalb** 18 – 28: schlecht.
> 2. Wenn der Wert **ausserhalb** 20 – 26: kritisch.
> 3. Sonst: gut."

**Code** (im Live-Coding Snippet 5.1):

```javascript
function tempStatus(temperature) {
  if (temperature < 18 || temperature > 28) return 'schlecht';
  if (temperature < 20 || temperature > 26) return 'kritisch';
  return 'gut';
}
```

**Probier es aus**: Konsole. `tempStatus(23.4)` → "gut",
`tempStatus(15)` → "schlecht".

**Überleitung**:

> "Jetzt haben wir einen Status. Aber wir wollen dem Nutzer
> auch den **Verlauf** zeigen: 'Vor 5 min waren es noch
> 23.0 °C'. Wie wir eine Liste dynamisch bauen, kommt jetzt."

---

## Happen 6 – Verlaufsliste (~10 min)

**Lernziel**: Du kannst eine Liste von DOM-Elementen dynamisch
erzeugen.

**Sag es so**:

> "Heute lernen wir, wie wir mit JavaScript **neue Elemente**
> ins DOM einfügen. Konkret: wir bauen eine **Verlaufsliste**.
>
> [ans Beamer]
>
> Wir brauchen **einen** Container im HTML – eine leere Liste:
>
> `<ul id="history-list"></ul>`
>
> JavaScript füllt diese Liste dann **dynamisch** mit Einträgen.
>
> [kurze Pause]
>
> Das Werkzeug heisst `createElement`. Wir erzeugen ein
> neues Element **im Speicher** – es ist noch nicht im DOM.
>
> Mit `appendChild` hängen wir es dann **an den richtigen
> Ort** im Baum.
>
> Wir benutzen **nie** `innerHTML`, um neue Elemente zu bauen –
> wir bauen sie **Schritt für Schritt** mit `createElement` und
> `textContent`. Sicherer, sauberer."

**Code** (im Live-Coding Snippet 6.1):

```javascript
function addHistoryEntry(temperature, timestamp) {
  const li = document.createElement('li');

  const time = document.createElement('span');
  time.textContent = timestamp;

  const temp = document.createElement('span');
  temp.textContent = temperature + ' °C';

  li.appendChild(time);
  li.appendChild(temp);

  document.getElementById('history-list').appendChild(li);
}
```

**Probier es aus**: in der App-Funktion
`addHistoryEntry(23.4, '08:30')` aufrufen. Die Liste bekommt
einen Eintrag.

**Überleitung**:

> "So. Wir können jetzt eine Verlaufsliste bauen. Morgen
> verbinden wir das alles mit einer echten API."

---

## Material zur Wieder-Verwendung

- Lernleitfaden Tag 2:
  https://heiligerg.github.io/ae-raumklima-bootcamp/tag-2/
- Sprachstil V2 (Verbindlich):
  https://heiligerg.github.io/ae-raumklima-bootcamp/sprachstil-v2/
