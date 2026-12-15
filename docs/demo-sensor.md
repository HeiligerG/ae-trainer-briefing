# Demo-Sensor einrichten (Trainer-Anleitung)

> Migriert aus V1 (`docs/trainer/demo-sensor.md`). Inhalt hat
> sich für V2 kaum geändert (rein technisch).
> **Vor Tag 3** mindestens einen Demo-Sensor im Schulungsraum
> zum Laufen bringen, damit Lernende am Tag 3 sofort Live-Daten
> sehen.

## Zwei Varianten

Vor U3 mit dem PE-Trainer die **Zielplattform** wählen und
Umgebung, API-Adresse, Demo-Serial und Zuständigkeit festhalten.
PE-Lernplattform und getrennte Referenz nicht als denselben
Nachweis ausgeben. Aufbau/Betrieb stehen im aktiven
[PE-Kursstand](https://github.com/HeiligerG/pe-raumklima-bootcamp/blob/master/docs/tag-3/hands-on-docker-stack.md);
die folgenden Schritte betreffen nur den Demo-Sensor.

### Variante A: Echtes ESP32 mit SuvaSense-Firmware

Wenn die Plattformentwickler ESP32-Boards geflasht haben:

1. ESP32 mit USB verbinden, Serial-Monitor öffnen (115200 baud).
2. Bei bereits provisioniertem Gerät Seriennummer prüfen; die
   vorbereitete `DEMO-001` erhalten. Nur wenn das dafür vorgesehene
   Demo-Gerät diese Serial noch nicht hat, im passenden Factory-State setzen:

   ```
   {"action":"set_serial","value":"DEMO-001"}
   ```

   Ein frisches Factory-Gerät braucht zuerst die Serial-Provisionierung;
   nicht jeden Start wie einen Werksreset behandeln. Bereits laufende
   PE-Geräte nicht umnummerieren. Details zur Zustandsfolge im aktiven PE-Kursstand.

3. Reboot, im 5-Sekunden-Fenster:

   ```
   {"action":"bootloader"}
   ```

4. MQTT-Broker konfigurieren:

   ```
   {"action":"set","target":"broker","value":"<laptop-ip>"}
   {"action":"set","target":"port","value":"1883"}
   {"action":"set","target":"ssid","value":"<wlan-ssid>"}
   {"action":"set","target":"wifi_password","value":"<passwort>"}
   {"action":"set","target":"publish_interval","value":"10000"}
   {"action":"reboot"}
   ```

5. Im Normalbetrieb (grüne Heartbeat-LED) prüfen:

    - `mosquitto_sub -h <laptop-ip> -t 'suva/DEMO-001/data' -v`
      zeigt Messages.
    - `docker compose -f SuvaSense/docker-compose.yml logs backend
      | grep DEMO-001` zeigt `ingest ok`.

### Variante B: Manuell via `mosquitto_pub` (kein ESP nötig)

Falls kein ESP32 verfügbar ist, simuliert ein Skript die
Messages:

```bash
# Eine einzelne Message senden:
docker compose -f SuvaSense/docker-compose.yml exec mosquitto \
  mosquitto_pub -t suva/DEMO-001/data \
  -m '{"bme680":{"temp":23.4,"hum":51,"press":1013.2,"gas":145.6}}'
```

Dauer-Loop (alle 10 Sekunden, realistische Schwankungen):

```bash
docker compose -f SuvaSense/docker-compose.yml exec mosquitto sh -c '
  while true; do
    TEMP=$(awk "BEGIN{printf \"%.1f\", 22 + rand()*3}")
    HUM=$(awk "BEGIN{printf \"%d\", 45 + rand()*15}")
    mosquitto_pub -t suva/DEMO-001/data \
      -m "{\"bme680\":{\"temp\":$TEMP,\"hum\":$HUM,\"press\":1013,\"gas\":145}}"
    sleep 10
  done'
```

!!! tip "Mehrere Demo-Sensoren"
    Für die Admin-Seite der Lernenden lohnt es sich, **2–3
    Sensoren** zu simulieren. Einfach das Skript mehrfach mit
    anderer Seriennummer starten:

    ```bash
    docker compose -f SuvaSense/docker-compose.yml exec \
      -e SERIAL=DEMO-002 -e TEMP=18 -e HUM=70 mosquitto sh -c '
      while true; do
        mosquitto_pub -t suva/${SERIAL}/data \
          -m "{\"bme680\":{\"temp\":$TEMP,\"hum\":$HUM,\"press\":1013,\"gas\":145}}"
        sleep 10
      done'
    ```

## Vor Tag 3 verifizieren

Checkliste 5 Minuten vor Tag 3:

- [ ] `docker compose ps` – alle vorgesehenen Dienste laufen;
      Healthchecks je Dienst auswerten, nicht pauschal «4 healthy» behaupten.
- [ ] `curl http://localhost:8080/health` – `{"status":"ok"}`.
- [ ] `curl http://localhost:8080/api/v1/sensors` – DEMO-Sensor
      in der Liste.
- [ ] `mosquitto_sub -h localhost -t 'suva/+/data' -v` – Messages
      kommen rein.
- [ ] pgAdmin `http://localhost:5050` ist offen (Server `postgres`,
      DB `suvasense`, Tabelle `readings`).
- [ ] API-URL und Demo-Seriennummer auf Flipchart / Beamer
      sichtbar.

## Während Tag 3 (Joint-Session)

Demonstration am Beamer:

```bash
# Terminal 1: MQTT-Traffic beobachten
mosquitto_sub -h localhost -t 'suva/+/data' -v

# Terminal 2: Backend-Logs beobachten
docker compose -f SuvaSense/docker-compose.yml logs -f backend | grep ingest

# Browser: App eines Lernenden zeigen
```

Falls ein/e Lernende/r Probleme hat:

```bash
# Eigene Testserial verwenden, keine aktiven Demo-Werte überschreiben:
mosquitto_pub -t suva/AE-TEST-001/data \
  -m '{"bme680":{"temp":99,"hum":1,"press":1013,"gas":145}}'
# → AE-TEST-001 bewusst auswählen: 99 °C ist nach R1 "schlecht"
```

## Aufräumen nach dem Bootcamp

Erst nach Ende der gemeinsamen AE-/PE-/EDB-Nutzung und Freigabe
der Betriebsverantwortlichen aufräumen. Vorhandene Nachweise und
Daten nach PE-Kursstand sichern; `down -v` ist destruktiv und
kein normaler Demo-Schritt.

```bash
# Alle Demo-Sensoren stoppen (Ctrl+C im jeweiligen Terminal)

# Stack herunterfahren, Daten behalten:
docker compose -f SuvaSense/docker-compose.yml down

# Stack herunterfahren, alle Daten löschen:
docker compose -f SuvaSense/docker-compose.yml down -v
```

## Bei Problemen

- `mosquitto_pub` zeigt `Connection refused` → Broker nicht auf
  `<host>:1883` erreichbar.
- Backend-Log zeigt `mqtt subscribe error` → `docker compose
  restart backend`.
- Sensor in `/api/v1/sensors` fehlt → `docker compose logs backend
  | grep ingest` zeigt, ob Messages ankommen.
- Alles steht → Lernende haben mindestens den V2-Fallback und
  können mit `data.json` weiterarbeiten.

## Hinweis für V2

In V2 nutzen wir den **2-stufigen Fallback** (API → `data.json`).
Bei API-Fehlern greift `data.json`, solange lokaler Server und
Datei erreichbar bleiben. Fehlende neue Sensor-Publishes können
auch eine erfolgreiche API-Antwort mit alten Werten ergeben;
das ist kein automatischer Fallback. Kein `localStorage` im Pflichtpfad.
