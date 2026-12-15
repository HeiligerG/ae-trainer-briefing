# Präsentation Tag 3

> Folgt [`template.md`](./template.md). Vor dem ersten Einsatz
> lesen.

Tag 3: **API, Fallback-Strategie, Admin-Panel, Fehlerbehandlung,
Layout, Live-Integration**.

| Happen | Thema | Dauer | Live-Coding |
|---|---|---|---|
| 1 | API-Endpunkt | ~10 min | – (kein Code) |
| 2 | Fallback-Strategie | ~10 min | `live-coding/tag-3/` Snippet 2.1 |
| 3 | Admin-Panel | ~10 min | `live-coding/tag-3/` Snippet 3.1 |
| 4 | Fehlerbehandlung | ~10 min | `live-coding/tag-3/` Snippet 4.1 |
| 5 | Layout | ~10 min | `live-coding/tag-3/` Snippet 5.1 |
| 6 | Integration (Stretch) | ~10 min | `live-coding/tag-3/` Snippet 6.1 (Stretch) |

---

## Happen 1 – API-Endpunkt (~10 min)

**Lernziel**: Du kannst eine API-URL lesen und weisst, welche
Daten der Server zurückgibt.

**Sag es so**:

> "Willkommen zu Tag 3. Heute lernen wir **APIs** kennen.
> API steht für *Application Programming Interface*. Für
> uns heisst das: ein **URL-Schema**, mit dem der Server
> Daten liefert.
>
> [ans Beamer]
>
> Beispiel:
>
> `GET http://<host>:8080/api/v1/sensors/abc-123/readings?page=1&page_size=10`
>
> So liest du die URL:
>
> - `GET` – HTTP-Methode. Wir **holen** Daten.
> - `http://<host>:8080/api/v1` – API-Basisadresse der gewählten Plattform.
> - `/sensors/abc-123/readings` – Pfad. Sensor mit ID `abc-123`.
> - `?page=1&page_size=10` – Query-Parameter. Seite 1, 10 Einträge.
>
> [kurze Pause]
>
> Der Server antwortet mit **JSON**. Wir erwarten ein Objekt
> mit einem `items`-Feld, das eine **Liste** von Messwerten
> enthält."

**Code** (Beispiel-Response, wird an die Tafel / an den
Beamer geschrieben):

```json
{
  "page": 1,
  "page_size": 10,
  "items": [
    {
      "recorded_at": "2024-01-01T08:30:00Z",
      "readings": { "bme680": { "temp_c": 23.4, "hum_pct": 42.0 } }
    }
  ]
}
```

Der gezeigte Antwortauszug verwendet dieselben Messwertfelder
wie `app/data.json`: `recorded_at` und `readings.bme680.temp_c`/`hum_pct`.
`<host>` ist die Plattformadresse vom Trainer, nicht `localhost`
auf dem Lernenden-Laptop. Die volle URL ergänzt die API-Basis um
Sensorpfad und Query-Parameter.

**Häufige Frage**:

> "Bekommen wir bei `GET` immer Daten? Oder können wir auch
> was schicken?"

**Antwort**:

> "Heute nur `GET`. Es gibt noch `POST`, `PUT`, `DELETE` – die
> nutzen wir in dieser Woche **nicht**."

**Überleitung**:

> "Wenn der Server nicht erreichbar ist, brauchen wir einen
> Plan B. Wir schauen uns die **Fallback-Strategie** an."

---

## Happen 2 – Fallback-Strategie (~10 min)

**Lernziel**: Du kannst die 2-stufige Fallback-Strategie in
JavaScript umsetzen (API → `data.json`).

**Sag es so**:

> "Was passiert, wenn der Server nicht erreichbar ist? Dann
> brauchen wir einen **Plan B**. Wir nennen das **Fallback**.
>
> [ans Tafel]
>
> V2 hat **zwei Stufen**:
>
> 1. Versuche, **Live-Daten** vom Server zu holen.
> 2. Wenn das nicht klappt: hol die Daten aus der **lokalen
>    Datei** `data.json`.
>
> Das ist **bewusst** einfach. In V1 gab es **drei** Stufen mit
> `localStorage`. V2 hat das vereinfacht – wir löschen die
> `localStorage`-Stufe.
>
> [kurze Pause]
>
> Warum? **Weniger Konzepte**. Lernende ohne Vorkenntnisse
> müssen nicht verstehen, was der Browser speichert. Sie
> müssen nur verstehen: API geht, oder lokale Datei geht.
>
> [ans Beamer]"

**Code** (im Live-Coding Snippet 2.1):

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

> "Wir bauen die Funktion Stück für Stück. Erst der `try`-
> Block: API-Aufruf. Wenn irgendwas schiefgeht – Netzwerk,
> Fehler-Code – werfen wir einen Fehler. JavaScript springt
> in den `catch`. Im `catch` rufen wir `data.json` auf und
> geben `data.items` zurück – genau wie im API-Pfad. Datei
> und API verwenden denselben verschachtelten Bundle-Aufbau."

**Überleitung**:

> "Wir können jetzt Daten holen. Aber wir wollen die Nutzerin
> den Sensor wählen lassen. Mit einem **Admin-Panel**."

---

## Happen 3 – Admin-Panel mit Dropdown (~10 min)

**Lernziel**: Du kannst ein Dropdown im HTML anlegen und sein
`change`-Event mit JavaScript behandeln.

**Sag es so**:

> "Heute bauen wir ein **Admin-Panel**. Wir wollen, dass die
> Nutzerin den Sensor auswählen kann. Dafür brauchen wir ein
> **Dropdown**.
>
> [ans Beamer]
>
> Im HTML benutzen wir `<select>` mit `<option>`:
>
> ```html
> <select id=\"sensor-select\">
>   <option value=\"abc-123\">abc-123</option>
> </select>
> ```
>
> `value` ist die Sensor-ID, der **Text** in der Option ist
> der sichtbare Name.
>
> [kurze Pause]
>
> Jetzt müssen wir auf eine Auswahl **reagieren**. JavaScript
> hat dafür das `change`-Event. Wir sagen: 'Wenn sich der
> Wert ändert, lade die Daten neu'."

**Code** (im Live-Coding Snippet 3.1):

```javascript
const select = document.getElementById('sensor-select');

select.addEventListener('change', async () => {
  const serial = select.value;
  const items = await getBundles(serial);
  renderBundles(items);
});
```

**Trainer sagt**:

> "Erst das Element holen. Dann `addEventListener`. Wenn sich
> der Wert ändert: serial holen, Daten laden, Daten
> anzeigen."

**Überleitung**:

> "Beim Holen und Anzeigen können Sachen schiefgehen. Wie
> behandeln wir **Fehler**?"

---

## Happen 4 – Fehlerbehandlung mit try/catch (~10 min)

**Lernziel**: Du kannst Fehler mit `try/catch` abfangen und
sinnvoll reagieren.

**Sag es so**:

> "Manchmal geht etwas schief. Der Server ist weg, das JSON
> ist kaputt, eine Variable ist `null`. JavaScript **wirft**
> einen **Fehler**.
>
> Ohne Schutz bricht das Programm **ab**. Mit `try/catch`
> können wir den Fehler **fangen** und weitermachen.
>
> [ans Beamer]
>
> Das Schema:
>
> ```javascript
> try {
>   // Code, der schiefgehen könnte
> } catch (error) {
>   // Was tun, wenn es schiefgeht
> }
> ```
>
> [kurze Pause]
>
> Eine **goldene Regel**: **logge den Fehler**. Nicht
> verschlucken. Verschluckte Fehler sind die häufigste
> Ursache für 'es funktioniert einfach nicht'."

**Code** (im Live-Coding Snippet 4.1):

Isoliertes UI-Beispiel: Vor einem Aufruf muss das in Snippet 5.1
gezeigte `<p id="loading" hidden>Wird geladen …</p>` vorhanden sein.
Der kumulative Pflichtpfad nutzt die vorhandenen Renderfunktionen
ohne zusätzliche Lade-UI (siehe Abschluss-Live-Coding).

```javascript
async function loadData(serial) {
  try {
    const items = await getBundles(serial);
    renderBundles(items);
  } catch (e) {
    console.warn('Daten konnten nicht geladen werden:', e);
  } finally {
    document.getElementById('loading').hidden = true;
  }
}
```

**Trainer sagt**:

> "Im `try` versuchen wir, Daten zu holen und anzuzeigen.
> Im `catch` loggen wir. Im `finally` schalten wir den
> Lade-Spinner aus – **immer**, egal ob Erfolg oder Fehler."

**Überleitung**:

> "So. Die App funktioniert. Jetzt machen wir das Layout
> schön."

---

## Happen 5 – Layout finalisieren (~10 min)

**Lernziel**: Du kannst das Layout der App so aufbauen, dass
alle Bestandteile sinnvoll angeordnet sind.

**Sag es so**:

> "Heute schauen wir uns das **Layout** der App an. Wir
> haben drei Bereiche:
>
> 1. **Header** mit Dropdown und Refresh-Button.
> 2. **Zwei Karten**: Temperatur und Luftfeuchtigkeit.
> 3. **Verlaufsliste** darunter.
>
> Auf dem Desktop: Karten nebeneinander. Auf dem Handy:
> Karten untereinander. Wir nutzen **Flexbox** und eine
> **`@media`-Query**."

**Code** (im Live-Coding Snippet 5.1) – CSS:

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
```

**Überleitung**:

> "So. Die App ist fast fertig. Jetzt verbinden wir sie mit
> dem **SuvaSense-Backend** – wenn ihr wollt."

---

## Happen 6 – Integration mit SuvaSense (~10 min) – Stretch

**Lernziel**: Du weisst, wie die App mit dem SuvaSense-Backend
verbunden wird und was du brauchst.

**Sag es so**:

> "Heute machen wir die App **live**. Wir verbinden sie mit
> dem SuvaSense-Backend.
>
> [ans Beamer]
>
> Das Backend liefert die Sensordaten über eine REST-API.
> Wir nutzen **dieselbe** `getBundles`-Funktion wie eben.
> Wir setzen nur die `API_BASE` auf die echte Backend-URL.
>
> [kurze Pause]
>
> Wenn das Backend **nicht** läuft, holt der Fallback die
> Daten aus `data.json`. Ihr könnt die App also auch ohne
> Backend entwickeln und testen, solange lokaler Live Server
> und `data.json` erreichbar bleiben.
>
> [Hinweis auf Stretch-Features]
>
> Wer Lust hat: Auto-Refresh, schönere Fehlermeldungen,
> Lade-Spinner, Chart.js."

**Überleitung**:

> "So. Heute war der API-Tag. Morgen ist Polish + optionale
> Features – freies Arbeiten."

---

## Material zur Wieder-Verwendung

- Lernleitfaden Tag 3:
  https://heiligerg.github.io/ae-raumklima-bootcamp/tag-3/
- Fallback-Strategie-Doku:
  https://heiligerg.github.io/ae-raumklima-bootcamp/projekt/fallback-strategie/
- Sprachstil V2:
  https://heiligerg.github.io/ae-raumklima-bootcamp/sprachstil-v2/
