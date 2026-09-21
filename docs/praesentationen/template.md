# Template: Präsentations-Folien-Skript

> **Wichtigstes Template** für die Trainer-Briefings. Jedes
> Präsentations-Skript (T33, T35, T37, T40) folgt **exakt**
> diesem Schema.

## Wofür dieses Template da ist

| Ohne Template | Mit Template |
|---|---|
| Trainer improvisiert → Ergebnisse schwanken stark | Trainer weiss, was kommt |
| Stoff wird zu schnell oder zu langsam | Konstantes, geprüftes Tempo |
| Theorie-und-Code-Reihenfolge unklar | Reihenfolge garantiert |
| Neue Trainer brauchen 2 h Einarbeitung | Mit Skript in 30 min ready |

## Verbindliche Regeln (F4)

Vor dem Schreiben fest verinnerlichen:

1. **Sprache einfach halten** (siehe
   [Sprachstil V2](https://heiligerg.github.io/ae-raumklima-bootcamp/sprachstil-v2/)).
2. **Erklärungen sind ausformulierte Sätze zum Vorlesen** – nicht
   Stichwörter.
3. **Reihenfolge exakt**: erst passiert X, **dann** Y, **dann** Z.
4. **Code 1:1 zum Mit-Tippen** für Lernende, die es auf ihrem
   Gerät nachvollziehen wollen.
5. **Keine Fach-Chinesisch-Kaskaden** wie "in der Folge ergibt
   sich daraus". Stattdessen "X macht Y. Dann passiert Z."
6. **`textContent`** statt `innerHTML`. Immer.
7. **Konkrete Pausen-Anker**: "5 Sekunden warten, damit sie
   mitkommen".

## Aufbau – 8 Pflicht-Bestandteile pro Happen

Jeder Happen in der Präsentation hat **genau diese Bestandteile**
in dieser Reihenfolge.

### 1. Zeit (Minuten)

Wie viele Minuten **insgesamt** für diesen Happen? Steht oben als
erste Information. Beispiel:

> **Happen 1 – Was ist eine Web-App? (~10 min)**

### 2. Lernziel (1 Satz)

Was können Lernende **nach** diesem Happen in einem Satz sagen?
Wird **vorgetragen** und ist identisch zur Lernleitfaden-Seite.

### 3. Sag es so (Vortrag-Skript, ausformuliert)

Der **vollständige Text**, den der Trainer **laut** sagt. Nicht
Stichwörter. Ganze Sätze. Längen je Happen:

| Happen-Dauer | Vortrag-Skript-Länge |
|---|---|
| 5 min | ~300–400 Wörter |
| 10 min | ~600–800 Wörter |
| 15 min | ~900–1200 Wörter |

Formatierung im Markdown:

```markdown
**Sag es so** (Vortrag):

> "Eine Web-App ist ein Programm, das im Browser läuft.
> Du öffnest sie nicht wie ein Word-Dokument vom Desktop,
> sondern über eine URL, eine Web-Adresse.
>
> Beispiel: `https://app.example.com/dashboard`.
>
> Drei Dinge spielen zusammen: der **Browser**, der die App
> anzeigt. Der **Server**, der Daten liefert. Die **URL**,
> die dem Browser sagt, welche App."
```

### 4. Zeige es (Live-Demo, optional)

Manche Happen brauchen eine **Mini-Demo**. Was zeigt der Trainer?
**Konkrete Handlungen**:

```markdown
**Zeige es** (am Beamer):

1. Öffne den Browser.
2. Tippe `https://example.com` in die Adresszeile.
3. Drücke Enter.
```

Falls **keine** Demo nötig: weglassen oder als "keine Demo"
markieren.

### 5. Code (zum Mit-Tippen für Lernende, optional)

Manche Happen enthalten **kleinen Code**, den Lernende direkt
mit-tippen können. Code in **Backticks**, **1:1 wie im Editor**.

```markdown
**Code** (Lernende tippen mit):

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

Mit **Mini-Erklärung** direkt über dem Block:

```markdown
Wir bauen jetzt das HTML-Grundgerüst. Es hat fünf Teile:
`doctype`, `html`, `head`, `title`, `body`.
```

### 6. Was passiert (1–2 Sätze ohne Code)

Was passiert **nach** dem Tippen? Was sehen Lernende?

```markdown
**Probier es aus** (was die Lernenden jetzt sehen):

- Browser zeigt eine leere weisse Seite mit "Hallo!" in grosser Schrift.
```

### 7. Häufige Fragen (1–3)

**Echte** Fragen, die in den letzten Durchläufen aufgetaucht sind.
Mit **Antwort-Skript** zum Vorlesen.

```markdown
**Häufige Frage**:

> "Muss das immer `lang="de"` sein?"

**Antwort-Skript**:

> "Ja, bei deutschsprachigen Seiten. Es gibt dem Browser und
> Suchmaschinen einen Hinweis auf die Sprache. Bei englischen
> Seiten nimmst du `lang="en"`."
```

### 8. Überleitung (1–2 Sätze)

Wie geht es **danach** weiter? Falls ein **Live-Coding-Snippet**
direkt folgt, **klar** sagen.

```markdown
**Überleitung**:

> "Im nächsten Schritt zeigen wir live, wie das im Browser
> aussieht. Schaut auf den Beamer."
```

Verweis auf das nächste Skript (siehe
[`../live-coding/`](../live-coding/)).

---

## Reihenfolge der Happen im Tages-Skript

Die Skripte in [`praesentationen/tag-1.md`](../tag-1.md),
[`tag-2.md`](../tag-2.md), [`tag-3.md`](../tag-3.md) sind nach
**Tag und Happen** geordnet:

| Position | Tag 1 | Tag 2 | Tag 3 |
|---|---|---|---|
| Happen 1 | Web-App | JS-Grundlagen | API-Endpunkt |
| Happen 2 | HTML-Grundgerüst | DOM + textContent | Fallback |
| Happen 3 | HTML-Elemente | JSON | Admin-Panel |
| Happen 4 | CSS-Grundlagen | fetch + async | Fehlerbehandlung |
| Happen 5 | Flexbox | Statuslogik | Layout |
| Happen 6 | Responsive | Verlaufsliste | Integration (Stretch) |

## Negativ-Beispiel (wie NICHT)

> **Happen 1 (10 min)**
>
> Im nachfolgenden Abschnitt sollen die grundlegenden
> Konzeptionen einer Web-App-applikation dargelegt werden,
> wobei insbesondere die Systemarchitektur und die
> Interaktion zwischen den einzelnen Komponenten einer
> eingehenden Betrachtung unterzogen werden sollen.
>
> *(Kein Vortrag-Skript. Keine Demo. Keine Überleitung.)*

**Warum schlecht**:

- Kein "Sag es so" → Trainer muss selber formulieren.
- 1 Satz auf Deutsch, der 5 min brauchen würde, weil verschachtelt.
- Keine Pause-Anker.
- Kein konkretes Beispiel.

## Positiv-Beispiel

> **Happen 1 – Was ist eine Web-App? (~10 min)**
>
> **Lernziel**: Du kannst in einem Satz erklären, was eine Web-App ist.
>
> **Sag es so** (Vortrag):
>
> > "Eine Web-App ist ein Programm, das im Browser läuft.
> > Du öffnest sie nicht wie ein Word-Dokument vom Desktop,
> > sondern über eine URL.
> >
> > [5 Sekunden warten]
> >
> > Beispiel: `https://app.example.com/dashboard`.
> >
> > Drei Dinge spielen zusammen. Der **Browser** zeigt die App an.
> > Der **Server** liefert die Daten. Die **URL** sagt dem Browser,
> > welche App er öffnen soll.
> >
> > [kurze Pause]
> >
> > Wir bauen in dieser Woche eine kleine Web-App. Sie zeigt
> > Temperatur und Luftfeuchtigkeit aus einem Sensor an.
> > Der Browser zeigt unsere App. Der Server liefert die Daten."
>
> **Zeige es** (am Beamer):
>
> 1. Öffne den Browser.
> 2. Zeige auf die Adresszeile.
> 3. Sag: "Diese URL ist das, was wir bauen."
>
> **Kein Code** in diesem Happen (kommt in Happen 2).
>
> **Häufige Frage**:
>
> > "Was ist der Unterschied zwischen Web-App und Webseite?"
>
> **Antwort**:
>
> > "Gute Frage. Eine Webseite zeigt vor allem **Informationen** –
> > Texte, Bilder, Videos. Eine Web-App **macht etwas** –
> > sie rechnet, sie speichert, sie steuert. Unsere App zeigt
> > Sensordaten an und reagiert auf Knöpfe. Das ist eher
> > eine Web-App."
>
> **Überleitung**:
>
> > "Jetzt schauen wir uns an, was im Browser passiert. Wir
> > beginnen mit dem Grundgerüst."

## Selbst-Check vor dem Einchecken

- [ ] **Zeit (Minuten)** pro Happen steht oben.
- [ ] **Lernziel** ist genau 1 Satz.
- [ ] **"Sag es so"** ist ausformuliert, kein Stichwort.
- [ ] Vortrag-Skript passt in die **angegebene Minuten-Zahl**.
- [ ] **Pausen-Anker** ("[5 Sekunden warten]") sind drin.
- [ ] **"Zeige es"** mit konkreten Handlungen (nicht "am Beamer zeigen").
- [ ] **"Code"** (falls vorhanden) 1:1 zum Mit-Tippen.
- [ ] **"Häufige Fragen"** enthält echte Fragen aus Vorgängerdurchläufen.
- [ ] **Antwort-Skripte** sind ausformuliert, nicht stichwortartig.
- [ ] **"Überleitung"** verweist auf das nächste Skript.
- [ ] Sprache folgt [Sprachstil V2](https://heiligerg.github.io/ae-raumklima-bootcamp/sprachstil-v2/).
- [ ] `textContent` statt `innerHTML` (G1).
- [ ] Keine Datumsangaben (Q8).

## Querverweise

- **Live-Coding-Skripte** folgen einem ähnlichen Muster, sind aber
  code-zentriert (siehe [`../live-coding/template-leer.md`](../live-coding/template-leer.md) – wird in T32 erstellt).
- **Sprachstil V2**:
  https://heiligerg.github.io/ae-raumklima-bootcamp/sprachstil-v2/
- **Curriculum V2** (Tagesstruktur, Lernziele):
  https://heiligerg.github.io/ae-raumklima-bootcamp/curriculum-v2/
- **Projekt-Schritt-Template** (für Tag-Ende-Sessions):
  https://heiligerg.github.io/ae-raumklima-bootcamp/projekt/projekt-schritt-template/
