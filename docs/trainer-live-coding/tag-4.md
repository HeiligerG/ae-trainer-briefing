# Trainer-Live-Coding-Anweisung Tag 4

> Folgt [`template.md`](./template.md). **Optionale End-of-
> Day-Session** am Tag 4.

Tag 4 ist **freiwillig**. Diese Session findet **nur** statt,
wenn Lernende aktiv **dabei sein wollen**. Wer fertig ist,
kann weitermachen. Diese Session behandelt **Polish** und
**optionale Features**.

## Einleitung (2 min)

**Trainer sagt**:

> "Tag 4 ist frei. Wer hier ist, will etwas **verfeinern**.
> Wir machen heute zwei Sachen:
>
> 1. **Bug-Fix-Routine** – wir gehen typische Probleme durch.
> 2. **Optional: Dark Mode und Auto-Refresh** – die zwei
>    populärsten Features.
>
> Wer etwas anderes machen will (Chart.js, Animationen):
> siehe Tag-4-Auswahl-Slots im Trainer-Repo."

---

## Schritt 1 – Bug-Fix-Routine (5 min)

**Lernziel**: Trainer zeigt, wie man typische Bugs findet.

### Datei

Browser DevTools (F12).

### Was passiert

Wir gehen die häufigsten Fehlerquellen durch.

### Trainer sagt (was zu prüfen ist)

> "1. **Konsole prüfen**: gibt es rote Fehler?
> 2. **Network-Tab**: gibt es 4xx- oder 5xx-Responses?
> 3. **Edge-Cases probieren**:
>    - Sensor wechseln?
>    - Browser-Refresh?
>    - Nur API-Anfragen blockieren oder temporär falsche
>      API-Basisadresse setzen? Live Server und Datei erreichbar
>      lassen, nach Live-Lauf und frisch ohne Sensorliste prüfen;
>      danach Blockierung entfernen bzw. Originaladresse wiederherstellen.
>    - Mit sehr kleinem Wert / sehr grossem Wert testen?
> 4. **Verschiedene Sensoren anschauen**: sieht es überall
>    gleich aus?"

### Häufige Fundstellen

- **Vergessene ID im HTML**. Refresh zeigt's nicht.
- **Tippfehler in der Konstante**. Konsole zeigt
  `ReferenceError`.
- **CSS nicht eingebunden**. Sieht aus wie 1995.

### Andeutungen

- **Nur "es geht nicht" sagen**. Wir brauchen **konkrete
  Fehlermeldungen** – Konsole zeigen.

---

## Schritt 2 – Polish: Fusszeile (5 min)

**Lernziel**: Trainer zeigt, wie man die App **fertig** wirken
lässt.

### Was der Trainer tippt

In `app/index.html`, **nach** `<main>`:

```html
<footer>Raumklima Monitor · <span id="footer-name">[Dein Name]</span></footer>
```

In `app/style.css`:

```css
footer {
  background: #00695c;
  color: white;
  text-align: center;
  padding: 12px;
  font-size: 0.85rem;
}
```

### Trainer sagt

> "Eine kleine Fusszeile mit dem eigenen Namen. Sieht
> **fertig** aus."

### Andeutungen

- **Footer vor `</body>`**, nicht im `<head>`.

---

## Schritt 3 – Optional: Dark Mode (10 min)

**Lernziel**: Trainer zeigt CSS-Variablen und
`prefers-color-scheme`.

### Datei

`app/style.css`.

### Was der Trainer tippt

**Oben** (vor dem restlichen CSS):

```css
:root {
  --background: #f5f5f5;
  --text: #222;
  --card-bg: white;
  --shadow: rgba(0, 0, 0, 0.1);
  --header-bg: #00695c;
}

@media (prefers-color-scheme: dark) {
  :root {
    --background: #1e1e1e;
    --text: #f0f0f0;
    --card-bg: #2a2a2a;
    --shadow: rgba(0, 0, 0, 0.5);
    --header-bg: #004d40;
  }
}
```

Im bestehenden CSS, die Farben ersetzen:

```css
body {
  background: var(--background);
  color: var(--text);
}

header {
  background: var(--header-bg);
}

.card {
  background: var(--card-bg);
  box-shadow: 0 2px 8px var(--shadow);
}
```

### Trainer sagt

> "CSS-Variablen sind die Schlüssel. Eine Definition, viele
> Anwendungen. Bei Dark-Mode **überschreiben** wir sie im
> `@media`-Block."

### Andeutungen

- **`var(--name)` vergessen**. Dann greift die Variable
  nicht, und die App bleibt hell.
- **`--card-bg` ohne `--`**. Funktioniert nicht.

---

## Schritt 4 – Optional: Auto-Refresh (10 min)

**Lernziel**: Trainer zeigt `setInterval` und
`clearInterval`.

### Datei

`app/script.js` (oben ergänzen).

### Was der Trainer tippt

```javascript
let refreshTimer = null;

function startAutoRefresh(intervalMs = 30000) {
  return setInterval(() => {
    loadAndRender(select.value);
  }, intervalMs);
}
```

Den bestehenden `change`-Handler aus Tag 3 **ersetzen**, nicht
einen zweiten ergänzen. `loadAndRender` aus Tag 3 beibehalten;
es sperrt während des gesamten Abrufs inklusive Fallback und
gibt die Auswahl in `finally` auch bei Fehlern frei:

```javascript
select.addEventListener('change', async () => {
  if (!select.value || select.disabled) return;

  if (refreshTimer) clearInterval(refreshTimer);

  await loadAndRender(select.value);
  refreshTimer = startAutoRefresh();
});
```

Die Startaufrufe von Tag 3 einmal behalten. Danach einmal starten:

```javascript
refreshTimer = startAutoRefresh();
```

### Trainer sagt

> "`setInterval` ruft die Funktion alle 30 Sekunden auf.
> Beim Sensor-Wechsel stoppen wir den alten Timer mit
> `clearInterval`. Sonst laufen mehrere parallel. Der Timer liest
> jedes Mal die aktuelle Auswahl; nach einem Datei-Fallback also
> den Demo-/Dateieintrag. Der Guard in `loadAndRender` überspringt
> Ticks während des Ladens, statt überlappende Antworten zu erzeugen."

### Andeutungen

- **`let` statt `const`**. `refreshTimer` muss neu zugewiesen
  werden können.
- **`clearInterval` vergessen**. Mehrere Timer laufen
  parallel, Daten flackern.

---

## Schritt 5 – Fragen & Aufräumen (15 min)

**Trainer sagt**:

> "Wer noch Fragen hat, jetzt.
>
> Wer eine Idee hat, die nicht hier drin ist: gerne
> ausprobieren – wir helfen 1:1.
>
> **Morgen Demo!**"
>
> "Heute Nachmittag: Backup-Video aufnehmen, Skript
> notieren, Tag 5 vorbereiten."

## Häufige Fragen

- **"Wie nehme ich ein Backup-Video auf?"** "OBS (kostenlos)
  oder QuickTime (Mac). 5 min reichen."
- **"Was, wenn mein Code kaputt geht?"** "git log zeigt deine
  letzten Commits. `git checkout <commit>` rettet dich."
- **"Muss ich heute Abend noch was machen?"** "Nein, du kannst
  entspannen. Morgen früh: App starten, prüfen, dann Demo."

## Zusammenfassung Tag 4

- **Polish**: Fusszeile, sauberes Layout.
- **Optionale Features**: Dark Mode, Auto-Refresh (oder was
  du lieber willst).
- **Demo-Vorbereitung**: Backup-Video, Skript.

**Commit** am Ende.

## Wo gibt's Hilfe?

- [Tag-4-Auswahl-Slots im Trainer-Repo](../praesentationen/tag-4-kurz/index.md).
- [Trainer-Template](./template.md).
