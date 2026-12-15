# Allgemeine Trainer-Hinweise

> Diese Seite ist die migrierte und aktualisierte Version der
> V1-Hinweise. Sie gilt für **alle** Trainer-Tage.

## Deine Rolle

Als Trainer begleitest du die Lernenden durch die Woche.
Du bist Coach, **nicht** Dozent. Dein Ziel: Jede/r Lernende
baut **alleine** eine funktionierende Web-App.

Du verwaltest zusätzlich:

- **Die Zielwahl für die Live-Integration**: PE baut seine
  Lernplattform; eine Trainer-Referenz bleibt davon getrennt.
  Vor U3 Umgebung, API-Adresse, Seriennummer, Quelle und
  Betriebsansprechperson festhalten. Referenzerfolg ist kein PE-Nachweis.
- **Übergaben mit PE/EDB** im bestehenden Rahmen: U2 übergibt
  MQTT-Nachricht und Quelle an EDB/AE-Trainer; U3 ergänzt den
  nachgewiesenen DB-/API-Weg. Keine zusätzlichen AE-Pflichtsessions.
- **Den Notfall-Backstop** (wenn etwas crasht, bist du die
  Hotline).

!!! warning "Einzelarbeit + KI-Verbot"
    Lernende arbeiten **alleine** in ihrem eigenen Fork.
    Keine Teams, kein Pair-Programming.
    **KI ist verboten** – siehe
    [`docs/projekt/quellen.md`](https://heiligerg.github.io/ae-raumklima-bootcamp/projekt/quellen/).

    Deine Aufgabe ist es, das **durchzusetzen**:

    - Bei Tag 1 klar ansagen, dass KI nicht erlaubt ist.
    - Auf W3Schools und MDN als Quellen hinweisen.
    - Bei Verdacht auf KI-Nutzung: ansprechen, nicht
      blossstellen.

## Grundhaltung

**Fragen stellen, statt Antworten geben**.

- "Was hast du schon probiert?"
- "Was zeigt die Konsole?"
- "Was müsste passieren, damit es funktioniert?"

**Ermutigen, nicht loben für falsche Sachen**.

- "Gute Idee, probier es aus" statt "Nein, so geht das nicht".
- Fehler sind Lernchancen.

**Nicht die Lösung vorgeben**.

- Hilf beim Denken, nicht beim Tippen.
- Zeig, **wie** man die Lösung findet, nicht die Lösung selbst.

## Worauf achten?

### Technisch (am Tag 1)

- [ ] VS Code und Live Server laufen bei allen.
- [ ] Git ist installiert.
- [ ] **Jede/r hat einen eigenen Fork** des Codebase-Repos.
- [ ] Lernende können committen und pushen.
- [ ] (ab Tag 3) **Zielplattform gewählt** (PE-Lernplattform oder
      getrennte Referenz). URL, Demo-Serial und Zuständigkeit sind bereit.

### Lernfortschritt (Einzelperson!)

- [ ] Versteht jede/r die Grundkonzepte?
- [ ] Kommt jede/r mit dem Tempo mit?
- [ ] Gibt es jemanden, der abgehängt wird?
- [ ] Gibt es jemanden, der sich langweilt?

### Sozial

- [ ] Arbeiten alle konzentriert?
- [ ] Gibt es Konflikte?
- [ ] Trauen sich alle zu fragen?

## Frag-Hierarchie (für Lernende)

1. **Selbst** – DevTools, Konsole, Logs lesen.
2. **W3Schools** – die zentrale Quelle.
3. **MDN** – für Tiefergehendes.
4. **Trainer** – bei Konzept-Fragen, wenn Debugging feststeckt.

Diese Hierarchie gilt **nicht** in Notfällen (z. B.
"Plattform ist down, morgen ist Demo"). Dann direkt zum Trainer.

## Trainer-Werkzeuge

Lösungen und Referenz-Material liegen **lokal** auf deinem
Laptop (nicht in Git, nicht in einem Repo).

```
Test-Frontend/loesungen/
├── README.md
├── tag-1/
├── tag-2/
├── tag-3/
└── tag-4/
```

!!! info "Nicht im Lern-Repo"
    Lösungen sind **nicht** im `ae-raumklima-bootcamp`-Repo
    und **nicht** im `ae-trainer-briefing`-Repo. Sie leben
    nur lokal. Niemand ausser dir sollte diesen Ordner sehen.

## Was tun, wenn...

### ...die Lernenden nicht weiterkommen?

1. Erst die Lernenden fragen, was sie schon probiert haben.
2. Konsole zeigen lassen (DevTools → Console).
3. W3Schools-Checkliste durchgehen.
4. Erst dann: selbst am Code arbeiten, aber **gemeinsam**,
   nicht "ich mach das mal eben".

### ...die Lernenden stark unterschiedlich schnell sind?

**Schnelle Lernende**: Optionale Features anbieten (Dark Mode,
Chart.js, Auto-Refresh). Auswahl-Slots an Tag 4 zeigen.

**Langsame Lernende**: Fokus auf Pflichtumfang. Du kannst auch
bei 5 von 7 Anforderungen ankommen.

**Völlig feststeckend**: 1:1-Coaching (5–10 min), MVP-Fokus.

Wichtig: **Keine Lernende wird wegen anderer Geschwindigkeit
abgestempelt.** Jede/r arbeitet im eigenen Tempo.

### ...jemand die KI nutzt?

1. Ruhig ansprechen, nicht blossstellen.
2. Auf W3Schools und MDN verweisen.
3. Erklären, warum KI den Lerngewinn zerstört.
4. Beim nächsten Mal: kontrollieren, ob sie aus W3Schools
   zitieren statt aus KI.

### ...der Plattform in der Joint-Session nicht funktioniert?

1. Erst die AE-Lernenden beruhigen: "Wir schauen das gleich an".
2. Im Hintergrund prüfen: `docker compose ps`, Backend-Log,
   pgAdmin.
3. Falls Bug: gemeinsam debuggen, Demo fortsetzen.
4. Falls Hard-Crash: Backup-Video zeigen, nach der Session
   beheben.

### ...die Demo-Show katastrophal läuft?

1. Ruhe bewahren.
2. Backup-Video zeigen.
3. "Live-Systeme sind live" – entschuldige dich nicht.
4. Nach der Show: gemeinsam debuggen.

## Checkliste vor jedem Tag

- [ ] Raum vorbereitet (Stühle, Tische, Beamer).
- [ ] Beamer funktioniert.
- [ ] WLAN läuft.
- [ ] Laptops der Lernenden sind im WLAN.
- [ ] Gewählte SuvaSense-Plattform ist erreichbar (ab Tag 3);
      Betrieb mit PE-Trainer abgestimmt, keine parallele Betriebsanleitung.
- [ ] Theorie-Folien bereit (oder Link zur Doku).
- [ ] Tagesplan im Kopf.
- [ ] GitHub erreichbar (Lernende forken und pushen).
- [ ] KI-Verbot nochmal erwähnt (vor allem Tag 1, dann bei Bedarf).
- [ ] (Tag 5) Backup-Video der Demo bereit.

!!! tip "Wichtig für Tag 1"
    Am Tag 1 nochmal klar ansagen:

    - Jede/r arbeitet **alleine** (keine Teams, keine
      Pair-Programming-Sessions).
    - **KI ist verboten** – W3Schools und MDN sind die Quellen.
    - Jede/r hat einen **eigenen Fork** des Codebase-Repos.
    - Jede/r arbeitet auf einem **eigenen Branch** im Fork.

## Checkliste nach jedem Tag

- [ ] Tagesabschluss mit den Lernenden gemacht (Selbst-Check).
- [ ] Offene Fragen notiert (für morgen).
- [ ] Snapshot der VM (vor grösseren Änderungen).
- [ ] `pg_dump` der DB (vor destruktiven Änderungen).

## V2-spezifische Hinweise

V2 hat ein paar Änderungen gegenüber V1, die deinen Alltag
als Trainer betreffen:

| Bereich | V1 | V2 |
|---|---|---|
| Theorie | Lange V1-Seiten zum Selber-Lesen | Kurze Happen + Live-Coding |
| Übungen | Vorbereitete Skeletons | WOW-Effekt (leeres Repo) |
| Fallback | 3-stufig inkl. localStorage | 2-stufig ohne localStorage |
| Tag 4 | Pflicht + Theorie gemischt | Polish + Auswahl-Slots |
| Tag 5 | Demo + Abschluss | Nur Demo + Abschluss |
| Doku-Ort | Alles hier drin | Lernende: ae-raumklima-bootcamp, Trainer: ae-trainer-briefing |

**Wichtig**: das Fallback in V2 hat **kein** `localStorage`.
Wenn Lernende danach fragen: richtig so, das ist gewollt.

## Weiterführend

- [`risiken-und-fallbacks.md`](risiken-und-fallbacks.md) – bei
  konkreten technischen Problemen.
- [`demo-sensor.md`](demo-sensor.md) – wie der Demo-Sensor
  vor Tag 3 eingerichtet wird.
- [`praesentationen/`](praesentationen/index.md) – Tag-für-Tag
  Vortrags-Skripte.
- [`trainer-live-coding/`](trainer-live-coding/index.md) – die
  1-h-Sessions am Ende jedes Tages.
