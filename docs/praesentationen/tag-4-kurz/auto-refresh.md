# Slot 4 – Auto-Refresh (10–15 min)

> **Slot 4 von 4** an Tag 4. Freiwillig. Vor dem ersten
> Einsatz [Präsentations-Template](../template.md) lesen.

## Lernziel

Du kannst mit **`setInterval`** Daten automatisch
**regelmässig neu laden**.

## Sag es so

> "Willkommen zu Slot 4 – Auto-Refresh.
>
> [kurze Pause]
>
> Bis jetzt laden wir die Daten **einmal** beim Öffnen der
> App. Was aber, wenn die Temperatur steigt? Die Nutzerin
> sieht es erst, wenn sie die Seite neu lädt. Nicht
> ideal.
>
> [ans Beamer]
>
> Lösung: **Auto-Refresh**. Wir laden die Daten alle
> **30 Sekunden** neu – im Hintergrund, ohne dass die
> Nutzerin etwas tun muss.
>
> [kurze Pause]
>
> JavaScript hat dafür **`setInterval`**. Wir übergeben
> eine Funktion und ein Zeit-Intervall in Millisekunden.
> Das gibt eine **Timer-ID** zurück. Die brauchen wir
> später zum Stoppen.
>
> Wichtig: **Aufräumen**. Wenn die Nutzerin den Sensor
> wechselt, müssen wir den alten Timer stoppen – sonst
> laufen mehrere parallel."

## Code (Live-Coding)

**Schritt 1** – Auto-Refresh-Funktion in `script.js`, vor den
Startaufrufen. Voraussetzung ist `loadAndRender` aus dem
[Tag-3-Abschluss](../../trainer-live-coding/tag-3.md): Es sperrt
die Auswahl während des ganzen Abrufs inklusive Fallback und
Darstellung, überspringt parallele Aufrufe und gibt in `finally`
auch nach Fehlern frei. Keine zusätzliche Fehler-UI nötig.

```javascript
function startAutoRefresh(intervalMs = 30000) {
  return setInterval(() => loadAndRender(select.value), intervalMs);
}
```

**Schritt 2** – Variable oben ergänzen und bisherigen
`change`-Handler **ersetzen**, nicht einen zweiten ergänzen:

```javascript
let refreshTimer = null;

select.addEventListener('change', async () => {
  if (!select.value || select.disabled) return;
  if (refreshTimer) clearInterval(refreshTimer);
  await loadAndRender(select.value);
  refreshTimer = startAutoRefresh();
});
```

Die Tag-3-Startaufrufe bleiben einmal erhalten. **Danach** einmal:

```javascript
refreshTimer = startAutoRefresh();
```

Der Timer verwendet die aktuelle Auswahl, keine veraltete
Seriennummer; auch nach dem Zurücksetzen auf Demo-/Dateidaten.

**Trainer sagt**:

> "Wenn ein Timer läuft, stoppen wir ihn mit
> `clearInterval(timerId)`. Ohne das würden sich die
> Calls stapeln."

## Probier es aus

App öffnen, Konsole beobachten. Alle 30 Sekunden erscheint
ein neuer Render. In DevTools → Network seht ihr den
fetch-Aufruf.

## Was schiefgehen kann

- **Mehrere Requests gleichzeitig**. `clearInterval`
  oder der Lade-Guard fehlt. Die gemeinsame Ladefunktion auch
  für Timer und Initialaufruf nutzen; nicht direkt `getBundles` aufrufen.
- **`setInterval is not defined`**. Browser ist zu alt –
  realistisch nicht der Fall. Falls doch: Polyfill.

## Häufige Frage

> "Was, wenn der User den Tab **schliesst** während der
> Timer läuft?"

**Antwort**:

> "JavaScript beendet sich automatisch beim Schliessen
> des Tabs. Es entsteht kein Leak. Der nächste Öffner
> startet einen frischen Timer."

## Überleitung

> "So. Das war Auto-Refresh. Morgen ist Demo-Tag – wir
> zeigen, was wir gebaut haben."
