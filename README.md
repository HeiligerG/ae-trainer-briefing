# ae-trainer-briefing

Trainer-Material für das AE-Bootcamp (V2).

> **Status**: Die V2-Inhalte liegen auf `master`. Die aktive
> Trainer-Dokumentation steht unter `docs/`; historische
> V2-Planungsdateien ersetzen diese Anleitungen nicht.

## Was ist hier drin?

Trainer-Material für die Trainerinnen und Trainer des AE-Bootcamps:
Präsentationen, Live-Coding-Skripte, Anweisungen, Hinweise.

Das Material ist **ausserhalb** des Lernleitfadens
(`ae-raumklima-bootcamp/`), weil:

- Trainer-Sprache darf anders sein als Lernenden-Sprache.
- Trainer-Material darf mehr Kontext und Varianten enthalten.
- Lernende sehen das Material **nicht** – sie sehen nur
  [`ae-raumklima-bootcamp`](https://github.com/HeiligerG/ae-raumklima-bootcamp).

## Inhalte

- **Präsentationen** für jeden Tag (1–3): Skripte zum Vortragen.
- **Auswahl-Kurzpräsentationen** für Tag 4 (mehrere Slots à 10–15 min).
- **Live-Coding-Skripte** pro Happen (5–15 min).
- **Trainer-Anweisungen** für jede Projekt-Lösung am Ende des Tages.
- **Demo-Moderations-Skript** für Tag 5.
- **Allgemeine Hinweise**, Risiken, Fallbacks, Sensor-Setup.

## Aufbau der Doku

Die Doku wird mit **MkDocs Material** gebaut.

- `mkdocs.yml` – Konfiguration
- `requirements.txt` – Python-Abhängigkeiten
- `.github/workflows/deploy.yml` – GitHub Pages Deployment
- `docs/` – Markdown-Quellen
- `CODE_OF_CONDUCT.md` – Verhaltenskodex für Trainer

## Lokal bauen

```bash
pip install -r requirements.txt
mkdocs serve
```

Dann im Browser: http://localhost:8000

## Lizenz

Internes Suva-Material. Alle Rechte vorbehalten.
