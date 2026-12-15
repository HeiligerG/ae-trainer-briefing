# Tagesplanung (Trainer-Übersicht)

> **Inhalt migriert** aus V1 (`docs/trainer/tagesplanung.md`).
> Die Tag-für-Tag-Schritte sind in die **Per-Tag-Skripte**
> integriert. Diese Seite ist eine **Querverweis-Übersicht**.

## Wo finde ich was?

| Was | Wo |
|---|---|
| Tag 1 Theorie-Vortrag | [`praesentationen/tag-1.md`](praesentationen/tag-1.md) |
| Tag 1 Live-Coding-Snippets | [`live-coding/tag-1.md`](live-coding/tag-1.md) |
| Tag 1 End-of-Day-Session | [`trainer-live-coding/tag-1.md`](trainer-live-coding/tag-1.md) |
| Tag 2 Theorie-Vortrag | [`praesentationen/tag-2.md`](praesentationen/tag-2.md) |
| Tag 2 Live-Coding-Snippets | [`live-coding/tag-2.md`](live-coding/tag-2.md) |
| Tag 2 End-of-Day-Session | [`trainer-live-coding/tag-2.md`](trainer-live-coding/tag-2.md) |
| Tag 3 Theorie-Vortrag | [`praesentationen/tag-3.md`](praesentationen/tag-3.md) |
| Tag 3 Live-Coding-Snippets | [`live-coding/tag-3.md`](live-coding/tag-3.md) |
| Tag 3 End-of-Day-Session | [`trainer-live-coding/tag-3.md`](trainer-live-coding/tag-3.md) |
| Tag 4 Auswahl-Slots | [`praesentationen/tag-4-kurz/index.md`](praesentationen/tag-4-kurz/index.md) |
| Tag 4 Polish-Session | [`trainer-live-coding/tag-4.md`](trainer-live-coding/tag-4.md) |
| Tag 5 Demo-Moderation | [`praesentationen/tag-5-demo.md`](praesentationen/tag-5-demo.md) |
| Tag 5 Live-Moderation | [`trainer-live-coding/tag-5-demo.md`](trainer-live-coding/tag-5-demo.md) |
| Allgemeine Hinweise | [`hinweise.md`](hinweise.md) |
| Risiken & Fallbacks | [`risiken-und-fallbacks.md`](risiken-und-fallbacks.md) |
| Demo-Sensor-Setup | [`demo-sensor.md`](demo-sensor.md) |

## Was ändert sich zu V1?

In V2 wurden die **Tagesplanung-Schritte** in die jeweiligen
**Skripte** integriert. Statt einer separaten Übersicht pro Tag
gibt es pro Tag:

- 1 **Präsentations-Skript** für den Theorie-Block.
- 1 **Live-Coding-Skript** für die kurzen Snippets zwischendurch.
- 1 **Tag-Ende-Skript** für die 1-h-Session.

Plus für Tag 4:

- Mehrere **Auswahl-Kurzpräsentationen** (freiwillig).

Plus für Tag 5:

- 1 **Demo-Moderations-Skript**.

## Worauf pro Tag achten (Kurzfassung)

### Tag 1

- VS Code und Live Server laufen bei **allen**?
- Jede/r hat einen **eigenen Fork** geklont?
- KI-Verbot **kurz** ansagen (1 min, mit Verweis auf W3Schools)?

### Tag 2

- Mock-Daten-Schema prüfen (Push-Bundle).
- SuvaSense-Stack-Status kennen.
- Synchron/asynchron erklärt? `catch` für Fehlerfall eingebaut?

### Tag 3

- PE-Lernplattform oder getrennte Referenz vor U3 ausdrücklich
  gewählt, Umgebung und Betriebsansprechperson benannt?
- Gewählter SuvaSense-Stack läuft und ist erreichbar
  (`curl http://<host>:8080/health`)?
- Demo-Sensor publiziert?
- API-URL und Seriennummer an Lernenden verteilt?
- pgAdmin offen am Beamer vorbereitet?

### Tag 4

- Demo-Reihenfolge erstellt.
- Backup-Demo-Sensor bereit.
- Bei offenen Bugs Hilfe anbieten; Tag 4 bleibt frei, kein
  festes Bugfix-/Optional-Pflichtfenster.
- Probe-Demo und Backup-Aufnahme als freiwillige Angebote bereitstellen.

### Tag 5

- Grill organisiert.
- Kamera für Abschluss-Video bereit.
- Gewählte Plattform erst **nach** gemeinsamer Nutzung und
  Freigabe der Betriebsverantwortlichen herunterfahren. PE-
  Nachweise und Daten vorher sichern; nicht während AE-/EDB-Demos.

## Weiterführend

- [`hinweise.md`](hinweise.md) – allgemeine Trainer-Hinweise.
- [`risiken-und-fallbacks.md`](risiken-und-fallbacks.md) –
  Szenario-Pläne.
- [`demo-sensor.md`](demo-sensor.md) – Sensor-Setup.
