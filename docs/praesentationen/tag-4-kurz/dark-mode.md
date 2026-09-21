# Slot 1 – Dark Mode (10–15 min)

> **Slot 1 von 4** an Tag 4. Freiwillig. Vor dem ersten
> Einsatz [Präsentations-Template](../template.md) lesen.

## Lernziel

Du kannst mit CSS-Variablen und `prefers-color-scheme` einen
**Dark Mode** für deine App bauen.

## Sag es so

> "Willkommen zum Slot 1 – Dark Mode.
>
> [kurze Pause]
>
> Eure App funktioniert auf einem hellen Hintergrund. Aber
> nachts ist das anstrengend. Wir bauen heute einen Dark
> Mode, der sich automatisch am Betriebssystem orientiert.
>
> [ans Beamer]
>
> Zwei Werkzeuge brauchen wir:
>
> - **CSS-Variablen** – damit wir Farben an **einer** Stelle
>   ändern können.
> - **`@media (prefers-color-scheme: dark)`** – der Browser
>   sagt uns, ob der Nutzer Dunkel will.
>
> [kurze Pause]
>
> Los geht's. Wir passen das CSS an."

## Code (Live-Coding)

**Schritt 1** – CSS-Variablen oben in `style.css`:

```css
:root {
  --background: #f5f5f5;
  --text: #222;
  --card-bg: white;
  --shadow: rgba(0, 0, 0, 0.1);
}

@media (prefers-color-scheme: dark) {
  :root {
    --background: #1e1e1e;
    --text: #f0f0f0;
    --card-bg: #2a2a2a;
    --shadow: rgba(0, 0, 0, 0.5);
  }
}
```

**Schritt 2** – Bestehende Farben ersetzen:

```css
body {
  background: var(--background);
  color: var(--text);
}

.card {
  background: var(--card-bg);
  box-shadow: 0 2px 8px var(--shadow);
}
```

## Probier es aus

Einstellungen vom Betriebssystem umschalten (z. B.
`Settings → Display → Dark`). Browser neu laden. App ist
jetzt dunkel.

## Häufige Frage

> "Kann der Nutzer auch im Betriebssystem auf Hell stehen
> und trotzdem in unserer App auf Dark wechseln?"

**Antwort**:

> "Ja, aber das ist **Stretch**. Dafür brauchen wir einen
> Toggle-Button und JavaScript, der dem `<body>` eine
> Klasse hinzufügt. Für heute reicht das
> `prefers-color-scheme`-Konzept."

## Überleitung

> "So. Das war Dark Mode. Wer mag, baut das jetzt in die
> eigene App ein. Wer lieber ein anderes Thema will: in
> Slot 2 machen wir Chart.js für hübsche Verlaufsgraphen."
