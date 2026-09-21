# Slot 3 – Animationen (10–15 min)

> **Slot 3 von 4** an Tag 4. Freiwillig. Vor dem ersten
> Einsatz [Präsentations-Template](../template.md) lesen.

## Lernziel

Du kannst mit **CSS `@keyframes`** und **`transition`** kleine
Animationen in deine App einbauen.

## Sag es so

> "Willkommen zu Slot 3 – Animationen.
>
> [kurze Pause]
>
> Bis jetzt ist eure App **statisch**. Heute bringen wir
> etwas **Bewegung** rein – aber bitte **dezent**. Niemand
> will eine App, die nervt.
>
> [ans Beamer]
>
> Zwei Werkzeuge brauchen wir:
>
> - **`@keyframes`** für wiederholende Animationen.
> - **`transition`** für Übergänge bei Hover oder
>   Status-Wechseln.
>
> [kurze Pause]
>
> Wir machen heute **drei** Sachen:
>
> 1. Karten schweben leicht nach oben bei Hover.
> 2. Der Status pulsiert, wenn er wechselt.
> 3. Beim ersten Laden faden die Karten ein."

## Code (Live-Coding)

**Schritt 1** – Hover-Effekt in `style.css`:

```css
.card {
  transition: transform 0.2s, box-shadow 0.2s;
}

.card:hover {
  transform: translateY(-4px);
  box-shadow: 0 8px 16px rgba(0, 0, 0, 0.15);
}
```

**Schritt 2** – Pulsierender Status:

```css
@keyframes pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.6; }
}

.status.kritisch,
.status.schlecht {
  animation: pulse 1.5s ease-in-out infinite;
}
```

**Schritt 3** – Fade-In beim Laden:

```css
@keyframes fadeIn {
  from { opacity: 0; }
  to   { opacity: 1; }
}

.card {
  animation: fadeIn 0.5s ease-out;
}
```

## Probier es aus

Browser neu laden. Karten faden ein. Mit Maus über die
Karte fahren → schwebt hoch. Status pulsiert wenn
kritisch/schlecht.

## Was schiefgehen kann

- **Nichts pulsiert**. Status-Klasse ist falsch geschrieben.
  DevTools → Element inspizieren, Klassen prüfen.
- **Hover funktioniert nicht auf Touch-Geräten**. Auf
  Smartphones gibt es kein Hover – Effekt bleibt aus. Das
  ist OK so.

## Überleitung

> "So. Das war Bewegung. Wer automatisieren will: Slot 4 ist
> Auto-Refresh – Daten jede Minute neu laden."
