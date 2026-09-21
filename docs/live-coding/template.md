# Template: Live-Coding-Skript pro Happen

> Live-Coding-Skripte für die **kurzen Coding-Sessions** zwischen
> den Happen (5–15 min pro Stück). Direkter, code-zentrierter
> als die Präsentations-Skripte.

## Unterschied zum Präsentations-Template (T31)

| Aspekt | Präsentation (T31) | Live-Coding (T32) |
|---|---|---|
| Schwerpunkt | Theoretischer Input | Konkreter Code |
| Dauer | 5–15 min Happen | 5–15 min Snippet |
| Code-Anteil | Optional / klein | Im Zentrum |
| "Sag es so" | Ausformulierter Vortrag | Mini-Erklärungen + Code |
| "Häufige Fragen" | Pflicht | Optional (nur bei wiederkehrenden Fragen) |
| "Überleitung" | Pflicht | Pflicht (zurück zum nächsten Happen) |

## Verbindliche Regeln (F4 – strikt)

1. **Reihenfolge exakt**:
   - **Konstante zuerst** (`const` …)
   - **Funktion/Methode als nächstes** (`function …` / `async function …`)
   - **Aufrufe zuletzt** (Funktion wird aufgerufen)
2. **Was wann getippt wird**, steht **vor** dem, was Trainer dabei
   **sagt**.
3. **Code-Blöcke 1:1** wie sie im Editor aussehen sollen.
4. **Erklärungen in einfacher Sprache** (Sprachstil V2).
5. **Was schiefgehen kann** ist Pflicht – 1–3 häufige Fehler.
6. **Andeutungen** (Hinweise, wo Lernende typischerweise hängenbleiben).

## 7 Pflicht-Bestandteile pro Live-Coding-Snippet

### 1. Zeit (Minuten)

Oben, deutlich:

> **Snippet 2.1 – HTML-Grundgerüst bauen (~10 min)**

### 2. Lernziel (1 Satz)

Was **sehen** Lernende am Bildschirm nach diesem Snippet?

### 3. Datei (welche Datei bearbeiten wir?)

**Immer** zuerst die Datei nennen. Klar.

> **Datei**: `index.html` (neu anlegen)

Bei mehreren Dateien: alle nennen.

### 4. Was der Trainer tippt – in Reihenfolge

Nummerierte Liste. Die Reihenfolge ist **exakt**.

```markdown
**Schritt 1**: Lege `index.html` an (rechte Maustaste im
Explorer → New File).

**Schritt 2**: Tippe folgendes in `index.html`:

```html
<!DOCTYPE html>
<html lang="de">
<head>
  <meta charset="UTF-8">
  <title>Meine App</title>
</head>
<body>
  <h1>Hallo!</h1>
</body>
</html>
```
```

### 5. Erklärung (was der Trainer **dabei sagt**)

Nicht Stichwörter. Ganze Sätze. **Maximal** 2 Sätze pro Block.

```markdown
**Trainer sagt**:

> "Wir bauen jetzt das Grundgerüst. Die Datei heisst
> `index.html`. Sie hat fünf Teile. Den Doctype. Den
> html-Tag. Den head mit charset und title. Den body
> mit unserem Text."
```

### 6. Was schiefgehen kann (1–3 Andeutungen)

**Häufige Fehler** für DIESES Snippet – nicht generisches Zeug.

```markdown
**Was schiefgehen kann**:

- **Datei heisst `index.htm`** statt `.html`. **Lösung**:
  umbenennen oder neu anlegen.
- **Live-Server zeigt "Cannot GET /"**. **Lösung**:
  Live-Server schliessen, im richtigen Ordner neu starten.
- **Umlaute (ä, ö, ü) zeigen als ? oder komische Zeichen**:
  `meta charset="UTF-8"` fehlt. **Lösung**: Zeile ergänzen.
```

### 7. Überleitung (zurück zum Happen)

Was kommt **danach**? Der nächste Happen, eine Übung, oder die
Pause?

```markdown
**Überleitung**:

> "So. Jetzt habt ihr das Grundgerüst. Als nächstes
> zeige ich euch, wie wir darin Elemente stylen."
```

---

## Reihenfolge der Snippets im Tages-Skript

Pro Tag **5–6 Snippets** (eines pro Happen + ggf. Übergänge). Die
Reihenfolge steht im jeweiligen Tages-Skript:

- [`tag-1.md`](tag-1.md) – Tag 1 Live-Codings
- [`tag-2.md`](tag-2.md) – Tag 2
- [`tag-3.md`](tag-3.md) – Tag 3

## Negativ-Beispiel

> **Snippet** – wir machen jetzt was mit HTML.
>
> Hier kommt der Code, irgendwie.
>
> *(Keine Reihenfolge. Keine Datei. Keine Erklärung.)*

**Warum schlecht**:

- Trainer weiss nicht, wann was kommt.
- Lernende sehen nicht, in welche Datei getippt wird.
- Kein Test-Punkt.

## Positiv-Beispiel

> **Snippet 2.1 – `index.html` anlegen und im Browser zeigen (~10 min)**
>
> **Lernziel**: Eine HTML-Datei erstellen und im Browser sehen.
>
> **Datei**: `index.html` (neu anlegen im Ordner
> `uebungen/tag-1/`).
>
> **Reihenfolge**:
>
> 1. **Anlegen**:
>    - VS Code öffnen.
>    - Im Explorer links mit rechter Maustaste auf
>      `uebungen/tag-1/`.
>    - **New File** wählen.
>    - Name: **`index.html`** (genau so, mit Punkt und `html`).
>    - Enter drücken.
>
> 2. **Tippen** – in `index.html`:
>
>    ```html
>    <!DOCTYPE html>
>    <html lang="de">
>    <head>
>      <meta charset="UTF-8">
>      <title>Meine App</title>
>    </head>
>    <body>
>      <h1>Hallo!</h1>
>    </body>
>    </html>
>    ```
>
> **Trainer sagt**:
>
> > "Wir legen jetzt eine HTML-Datei an. Sie heisst
> > `index.html`. Der Browser öffnet genau diese Datei,
> > wenn wir die URL aufrufen. Im Body schreiben wir
> > unseren Text – hier `Hallo!`."
>
> **Was schiefgehen kann**:
>
> - **Datei heisst `index.htm`**. Browser zeigt nichts oder
>   Download-Dialog. **Anlegen** in Gross-/Kleinschreibung
>   prüfen.
> - **Browser öffnet eine andere Datei**. Eventuell sind
>   mehrere `index.html` im Workspace. Im Live-Server
>   rechtsklick auf die richtige Datei.
>
> **Überleitung**:
>
> > "Jetzt seht ihr `Hallo!` im Browser. Aber unschön.
> > Als nächstes zeigen wir euch, wie wir das mit CSS
>   stylen."

## Selbst-Check vor dem Einchecken

- [ ] **Zeit (Minuten)** pro Snippet steht oben.
- [ ] **Lernziel** genau 1 Satz.
- [ ] **Datei** zuerst genannt (welche, neu oder bestehend).
- [ ] **Reihenfolge** nummeriert, F4-konform (const → function → calls).
- [ ] **Erklärung** in 1–2 ausformulierten Sätzen.
- [ ] **Was schiefgehen kann** mit 1–3 echten, snippet-spezifischen
      Fehlern + Lösungen.
- [ ] **Überleitung** am Ende, mit Verweis auf das, was **danach**
      kommt.
- [ ] Keine Datumsangaben (Q8).
- [ ] `textContent` statt `innerHTML`.
- [ ] Sprache folgt Sprachstil V2.

## Querverweise

- **Präsentations-Template**: [`./template.md`](./template.md) –
  Pendant für die Theorie-Happen.
- **Sprachstil V2**:
  https://heiligerg.github.io/ae-raumklima-bootcamp/sprachstil-v2/
