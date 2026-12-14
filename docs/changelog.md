# Changelog

Alle relevanten Änderungen am Trainer-Briefing werden hier nach
[Keep a Changelog](https://keepachangelog.com/de/1.1.0/) festgehalten.

## [Unreleased]

### Fixed

- Gemeinsame Ladefunktion sperrt die Auswahl beim Start, Sensorwechsel
  und optionalen Timer über den gesamten Abruf inklusive Fallback;
  `finally` gibt sie auch bei Fehlern frei. Demo-Serial-Anpassung vollständig erklärt.
- Optionale Timer ersetzen den vorhandenen Handler und verwenden die
  aktuelle Auswahl; Charts lesen Bundle-Felder und werden nach dem Laden aktualisiert.
- PE-Lernplattform und getrennte Referenz, Übergaben U2/U3, freiwillige
  Tag-4-Angebote und Abschalten erst nach gemeinsamer Nutzung klargestellt.
- Demo-Sensor-Hinweise zu Factory-State, Container-Umgebungsvariablen,
  Dienststatus und eigener Testserial berichtigt, ohne zusätzliche Betriebsdoku.
- V2-Status und Edit-Link auf `master` berichtigt; überzähligen Codezaun
  im Tag-5-Moderationstext entfernt.
- Der Tag-1-Abschluss zeigt die im Projekt verlangten Funktionen
  `updateTemp`, `updateHum`, `addHistory` und beide Verlaufsbeispiele
  innerhalb des bestehenden Sessionrahmens.
- DOM-Beispiele ändern das Wertelement; das verwendete Statuselement
  wird vor seinem Zugriff ausdrücklich angelegt.
- Tag-2-/Tag-3-Pendants verwenden das verschachtelte Bundle-Format
  und API-Adressen mit Port 8080 sowie `/api/v1`.
- Der Tag-3-Pflichtpfad startet unabhängig von der Sensorliste,
  erhält einen passenden Demo-/Dateieintrag und benötigt keinen Timer.
- Fallbacktests blockieren nur die API, prüfen den frischen Start ohne
  Sensorliste und lassen lokalen Live Server sowie Datei erreichbar.
