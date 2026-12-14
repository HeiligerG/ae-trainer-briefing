# Risiken & Fallbacks (Trainer-Sicht)

> Migriert und aktualisiert aus V1
> (`docs/trainer/risiken-und-fallbacks.md`).
> Inhalt an V2 angepasst: **kein `localStorage`** mehr, dafür
> 2-stufiger Fallback API → `data.json`.

## Risiko-Matrix

| Risiko | Wahrscheinlichkeit | Auswirkung | Massnahme |
|---|---|---|---|
| WLAN fällt aus | Mittel | Mittel | Datei-Fallback, sofern lokaler Live Server und `data.json` erreichbar bleiben |
| SuvaSense-Backend nicht erreichbar | Mittel | Mittel | Zuständige Plattformbetreuung prüft Logs; AE nutzt Datei-Fallback |
| MQTT-Broker nicht erreichbar | Mittel | Hoch | Broker/Netzweg durch Plattformbetreuung prüfen; kein Publish gegen ausgefallenen Broker |
| Postgres nicht erreichbar | Niedrig | Hoch | Zuständige Betreuung folgt PE-Betriebsanleitung, Daten erhalten |
| Lernende überfordert | Mittel | Hoch | Aufgaben vereinfachen, MVP-Fokus |
| Lernende unterfordert | Mittel | Niedrig | Optionale Features (Tag 4 Auswahl-Slots) |
| Git-Konflikte | Hoch | Niedrig | Kleine Commits im eigenen Arbeitsbranch; kein Branch pro Tag nötig |
| Laptop-Probleme | Niedrig | Hoch | Ersatz-Laptop bereit haben |
| Zeit reicht nicht | Hoch | Mittel | MVP-Fokus, DoD rigoros anwenden |
| Demo schlägt fehl | Niedrig | Hoch | Datei-Fallback gezielt prüfen, Backup bereithalten |

## Fallback-Pläne

### Szenario 1: WLAN-Ausfall

1. Ruhe bewahren – der Datei-Fallback garantiert keinen vollständigen
   Offlinebetrieb. Lokaler Live Server und `data.json` müssen erreichbar sein.
2. **V2-Fallback greift unter dieser Voraussetzung**: App holt Daten aus `data.json`
   (siehe [Präsentationen](praesentationen/index.md) →
   Fallback-Strategie und
   [`heiligerg.github.io/ae-raumklima-bootcamp/projekt/fallback-strategie/`](https://heiligerg.github.io/ae-raumklima-bootcamp/projekt/fallback-strategie/)).
3. Auto-Refresh schlägt zwar fehl, aber die Werte bleiben
   sichtbar.
4. Git funktioniert nicht → lokale Commits, später pushen.
5. Dateidaten als solche zeigen; wenn App oder Datei nicht erreichbar
   sind, auf das vorbereitete Backup ausweichen.

!!! info "V2 hat KEIN localStorage mehr"
    In V1 wurde im WLAN-Ausfall ein `localStorage`-Snapshot
    gezeigt. In V2 nutzen wir stattdessen direkt `data.json`.
    Das ist **bewusst** so – siehe
    [Sprachstil V2](https://heiligerg.github.io/ae-raumklima-bootcamp/sprachstil-v2/).

### Szenario 2: SuvaSense-Backend nicht erreichbar

1. V2-Fallback greift (sichtbar im Browser, kein UI-Change nötig).
2. Benannte Umgebung und Betriebsansprechperson prüfen: PE-
   Lernplattform oder getrennte Trainer-Referenz? Logs gemeinsam lesen.
3. Neustart nur mit den Plattformverantwortlichen abstimmen;
   Betriebsschritte stehen im aktiven PE-Kursstand.
4. Kein ungefragtes Stoppen oder Neubauen des gemeinsamen Stacks.
5. Dateidaten als solche zeigen, sofern lokaler Server und Datei erreichbar bleiben.

### Szenario 2b: MQTT-Broker nicht erreichbar

1. Benannte Plattformbetreuung prüft Brokerstatus und Netzweg nach
   dem aktiven PE-Kursstand. Ein Publish ersetzt keinen laufenden Broker.
2. Wenn Broker erreichbar, eine ausdrücklich eigene Testserial verwenden:

   ```bash
   docker compose -f SuvaSense/docker-compose.yml exec mosquitto \
      mosquitto_pub -t suva/AE-TEST-001/data \
     -m '{"bme680":{"temp":22,"hum":50,"press":1013,"gas":100}}'
   ```

3. Falls Messages empfangen werden, aber nicht in der API erscheinen:
   Ingest-/DB-Pfad mit den Verantwortlichen prüfen, nicht ungefragt restarten.

### Szenario 2c: Postgres nicht erreichbar

1. Zuständige Plattformbetreuung prüft Status und Postgres-/Backend-Logs.
2. Betriebsschritte im aktiven
   [PE-Kursstand](https://github.com/HeiligerG/pe-raumklima-bootcamp/blob/master/docs/tag-3/hands-on-docker-stack.md)
   verwenden, keine zweite AE-Betriebsanleitung aufbauen.
3. Daten und Nachweise erhalten; kein ungefragtes `down -v`,
   `prune` oder Neubauen des gemeinsamen Stacks.

### Szenario 3: Lernende/r hängt stark hinterher

1. Fokus auf absolutes Minimum:

    - Dashboard mit statischen Werten (Tag 1).
    - Daten aus JSON laden (Tag 2).
    - Status anzeigen (Tag 2).
    - Admin-Seite weglassen.
    - Verlauf stark vereinfachen (nur 3 Push-Bundles).

2. An Tag 4 freiwillige Hilfe für offene Pflichtaufgaben anbieten;
   keine zusätzliche gemeinsame Pflichtzeit einführen.
3. Zusätzliches Coaching (Trainer setzt sich 20 min dazu).
4. Code-Qualität nicht erzwingen – Hauptsache es funktioniert.

!!! tip "Bestehenden Stand vor Zusatzfeatures stabilisieren"
    Lieber eine App ohne Charts/Dark-Mode, deren Pflichtstand
    funktioniert, als eine App mit allem, die bei der Präsentation
    versagt. Tag 4 bleibt frei; Bugfixhilfe und Probe-Demo sind
    Angebote, keine neuen Pflichtblöcke.

### Szenario 4: Lernende/r ist zu schnell fertig

1. Optionale Features anbieten (siehe auch Tag-4-Auswahl-Slots):

    - Dark Mode (schnell, sichtbar).
    - Chart.js / Diagramm (anspruchsvoll, cool).
    - Auto-Refresh (technisch interessant).
    - Online-Indikator (SuvaSense-spezifisch).
    - Weitere Sensortypen anzeigen (Lux aus VEML7700).

2. Peer-Teaching: Diese Person hilft einer langsameren.
3. Eigene Ideen umsetzen lassen.

### Szenario 5: Demo schlägt fehl

1. **Vorbeugen**: Datei-Fallback gezielt prüfen, nicht garantieren.
2. **Vorbeugen**: Eine freiwillige Probe-Demo anbieten (inkl.
   Fallback-Demo: nur API-Anfragen an `http://<host>:8080/api/v1/*`
   blockieren oder temporär falsche API-Basisadresse setzen).
   Lokalen Live Server und `data.json` erreichbar lassen. Nach einem
   Live-Lauf und bei frischem Start ohne Sensorliste prüfen:
   Karten, Verlauf und Status zeigen Dateidaten, die Auswahl den
   Demo-/Dateieintrag. Danach Blockierung entfernen bzw.
   Originaladresse wiederherstellen und Live-Aufruf erneut prüfen.
3. Wenn doch: Trainer moderiert ("zeigt uns einfach den Code").
4. Positiv bleiben: Beim nächsten Mal klappt's.

### Szenario 6: PE-Integration an Tag 3 funktioniert nicht

1. AE-Lernende zeigen App gegen V2-Fallback – Demo-tauglich.
2. PE-Team zeigt ESP + MQTT-Publishes separat.
3. Trainer publiziert **manuell** via `mosquitto_pub` und
   demonstriert so den Live-Datenfluss.
4. **Niemand muss «die eine Live-Integration» zeigen** – das
   ist ein Bonus, nicht die Pflicht.
5. V2-Fallback ist die eigentliche Demo-Heldentat.

## Kommunikation

### Bei Problemen

- Immer transparent kommunizieren.
- Keine Panik verbreiten.
- Lösungen anbieten, nicht Probleme beschreiben.
- Positiv framen: «Das ist eine gute Gelegenheit, den Fallback
  zu zeigen».

### Mit Lernenden

- «Das ist normal, das passiert jedem am Anfang».
- «Genau dafür haben wir den Fallback».
- «Fehler sind gut – daran lernt man am meisten».

## Checkliste vor dem Bootcamp

- [ ] Daten-Seed für `data.json` ist vorbereitet (JSON validiert,
      Push-Bundle-Schema).
- [ ] **Drei Repositories** sind lokal geklont und auf dem
      neusten Stand.
- [ ] **SuvaSense-Stack wurde getestet** (`docker compose up -d
      --build`, dann `curl http://localhost:8080/health`).
- [ ] **Demo-Sensor wurde getestet** (`mosquitto_pub` einer
      Test-Message, im Backend-Log sichtbar).
- [ ] pgAdmin ist erreichbar (`http://localhost:5050`).
- [ ] API-URL und Demo-Seriennummer stehen im Trainer-Briefing.
- [ ] WLAN ist stabil (Laptops können den SuvaSense-Host
      erreichen).
- [ ] Beamer funktioniert.
- [ ] Ersatz-Laptop ist bereit.
- [ ] VS Code + Extensions sind auf dem neusten Stand.

## V1 → V2 Unterschiede (Risiko-Sicht)

| Bereich | V1 (alt) | V2 (neu) |
|---|---|---|
| Fallback | API → localStorage → data.json | API → data.json |
| Sensor-WLAN-Reihenfolge | alles neu aufsetzen | gleich, aber weniger Stellen, wo es klemmt |
| Theorie-Stoff | grosses Vor-Selbst-Lernen | Happen + Live-Coding (Trainer muss öfter reden) |
| Demo-Backup | Snapshot im localStorage | Selbst angelegte data.json, sofern lokal erreichbar |
