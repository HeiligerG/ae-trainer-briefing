# Template: Trainer-Live-Coding-Anweisung

> Anweisung für die **1-h-Session am Ende jedes Tages**.
> Trainer co-det die **exakte Projekt-Lösung** des Tages
> (siehe `trainer-live-coding/index.md`).

## Wofür dieses Template da ist

| Ohne Template | Mit Template |
|---|---|
| Neue Trainer üben 2 h für die Session | Mit Template reicht 30 min |
| Reihenfolge schwankt | Exakte Reihenfolge garantiert |
| Lernende landen auf verschiedenen Ständen | Alle bekommen dieselbe Lösung |
| Stil schwankt | Folgt F4 + Sprachstil V2 |

## Verbindliche Regeln (F4 strikt)

1. **Reihenfolge exakt**:
   - **Konstante zuerst** (`const API_BASE = …`, `const MIN_GUT = …`).
   - **Funktion/Methode als nächstes** (`function …`, `async function …`).
   - **Aufrufe zuletzt** (Funktion wird zum Schluss **einmal**
     aufgerufen, um die Wirkung zu zeigen).
2. **Schritte sind nummeriert** (`Schritt 1`, `Schritt 2`, …).
   Nicht springen.
3. **Was der Trainer tippt, steht vor dem, was er sagt.**
4. **Code-Blöcke 1:1 zum Abtippen**. Keine Auslassungs-Punkte.
5. **Erklärungen in ganzen Sätzen** (max 2 Sätze pro Block).
6. **Andeutungen / Hinweise** bei Stellen, wo Lernende typisch
   hängenbleiben.
7. **`textContent` statt `innerHTML`. Immer.** (G1)

## 6 Pflicht-Bestandteile pro Trainer-Live-Coding

### 1. Schritt-Nummer + Schritt-Titel (1 Zeile)

> **Schritt 1 – Konstanten und Variablen**

### 2. Datei

Welche Datei gerade bearbeitet wird.

> **Datei**: `app/script.js` (oben im File)

### 3. Was passiert (1–2 Sätze)

Was **tut** dieser Code. Nicht was der Trainer sagt.

### 4. Was der Trainer tippt – in Reihenfolge

```javascript
const API_BASE = 'http://<host>:8080/api/v1';
const MIN_GUT = 20;
const MAX_GUT = 26;
```

> "Oben im File setze ich zwei Konstanten. Die Basis-URL
> und die Schwellen für gut."

### 5. Erklärung (1–2 ganze Sätze)

Ausformuliert, wie sie der Trainer **laut** sagt:

> "Die Konstanten brauchen wir später in der Status-Funktion.
> Die Schwellen kommen aus der EDB."

### 6. Andeutungen / Hinweise (1–3)

Echte Stellen, wo Lernende im Live-Moment stecken bleiben:

> - **Vergiss die Konstante oben** – wenn du sie mittendrin
>   definierst, wirft JavaScript `ReferenceError`.
> - **Tippfehler bei `API_BASE`** – Gross-/Kleinschreibung zählt.

## 7 Phasen einer Trainer-Live-Coding-Session

Eine 1-h-Session hat **immer** diese 7 Phasen:

| Phase | Dauer | Was passiert |
|---|---|---|
| 1. Einleitung | ~2 min | "Heute zeige ich euch die Tag-1-Lösung." |
| 2. Setup | ~3 min | Verzeichnis öffnen, Datei leeren oder anlegen |
| 3. Konstante | ~5 min | Konstanten und Konfiguration |
| 4. Funktion | ~20 min | Die Hauptfunktion(en) Schritt für Schritt |
| 5. Aufruf | ~5 min | Funktion in der Konsole aufrufen, Wirkung zeigen |
| 6. CSS / HTML (nötig) | ~10 min | Falls zur Lösung HTML/CSS gehört |
| 7. Fragen & Aufräumen | ~15 min | Lernende nachfragen lassen, Code committen |

## Reihenfolge der Schritte im Code (F4)

Wenn die Session mehrere Aspekte umfasst (z. B. Konstanten
+ HTML + Funktion + Aufruf), gilt die **Reihenfolge**:

```
1. HTML (falls nötig)
   ↓
2. CSS (falls nötig)
   ↓
3. Konstanten / Variablen (ganz oben in script.js)
   ↓
4. Funktion(en) (mittig)
   ↓
5. Aufrufe (am Ende, oft in einer 'start'-Funktion)
```

## Negativ-Beispiel

> Trainer co-det die Lösung.
>
> Hier der Code: `function foo() { ... }`.
>
> Was wann passiert, ist nicht so wichtig.

**Warum schlecht**:

- Keine Reihenfolge (Lernende wissen nicht, was zuerst).
- Kein Code-Block.
- Keine Konstanten separat (Fallen mit der Variable).
- Keine Andeutungen.

## Positiv-Beispiel (gekürzt)

> **Schritt 1 – Konstanten oben in `script.js`**
>
> **Datei**: `app/script.js` (oben)
>
> **Was passiert**: Wir setzen die API-URL und die
> Schwellenwerte für die Statuslogik.
>
> **Was der Trainer tippt**:
>
> ```javascript
> const API_BASE = 'http://<host>:8080/api/v1';
>
> const MIN_GUT = 20;
> const MAX_GUT = 26;
> const MIN_KRITISCH = 18;
> const MAX_KRITISCH = 28;
> ```
>
> **Trainer sagt**:
>
> > "Zuerst die Konstanten. Sie stehen ganz oben im File.
> > Konstanten mit `const` können später nicht mehr
> > geändert werden – perfekt für Werte, die fix sind."
>
> **Andeutungen**:
>
> - **Vergiss die Konstante mittendrin**. Nur **oben**
>   funktioniert mit Funktionen, die sie benutzen.
> - **`API_BASE` Schreibweise**. Alles GROSS, mit
>   Unterstrich. Wenn du `apiBase` schreibst, wirft JS
>   später "not defined" bei den Funktionen.

## Selbst-Check vor dem Einchecken

- [ ] Schritte sind nummeriert (Schritt 1, Schritt 2, …).
- [ ] Pro Schritt: Datei, Was passiert, Code, Erklärung,
      Andeutungen.
- [ ] **Reihenfolge F4**: Konstanten vor Funktionen vor
      Aufrufen.
- [ ] Code-Blöcke **1:1 zum Abtippen**, keine Lücken.
- [ ] Erklärung in **ganzen Sätzen** (1–2 max).
- [ ] Andeutungen sind **echte** Erfahrungswerte aus
      Vorgängerdurchläufen.
- [ ] Sprache folgt [`sprachstil-v2.md`](https://heiligerg.github.io/ae-raumklima-bootcamp/sprachstil-v2/).
- [ ] `textContent` statt `innerHTML`.
- [ ] Keine Datumsangaben.

## Querverweise

- **Präsentations-Template** (theorie-zentriert):
  [`../praesentationen/template.md`](../praesentationen/template.md)
- **Live-Coding-Template** (5–15 min Snippets zwischen Happen):
  [`../live-coding/template.md`](../live-coding/template.md)
- **Sprachstil V2**:
  https://heiligerg.github.io/ae-raumklima-bootcamp/sprachstil-v2/
