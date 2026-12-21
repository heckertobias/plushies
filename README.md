# Plüschie-Kalender

[![CI](https://github.com/heckertobias/plushies/actions/workflows/ci.yml/badge.svg)](https://github.com/heckertobias/plushies/actions/workflows/ci.yml)

Selbst gehostete Web-App, die an die Geburtstage deiner Plüschtiere erinnert.

## Funktionen

- **Übersicht:** Geburtstage gruppiert nach „Heute“, „Morgen“, „Diese Woche“ bis „Später“.
- **Einträge:** Name, Geburtstag, Herkunft, Notizen, Tags und Foto.
- **Suche und Filter:** Die Suche verzeiht Tippfehler. Filtern geht nach Name, Tags, Tag/Monat und Jahrgang.
- **Kalender-Abo:** iCal-Feed mit jährlich wiederkehrenden Terminen.
- **PWA mit Push:** auf dem Home-Bildschirm installierbar, an Geburtstagen mit Benachrichtigung und Badge.
- **iOS-Widget:** kleines Widget für die App [Scriptable](https://scriptable.app/), siehe
  [`scripts/scriptable-widget.js`](scripts/scriptable-widget.js).

Es gibt ein gemeinsames Passwort für alle, keine Benutzerkonten. Die Oberfläche ist deutsch.

## Betrieb mit Docker

[`docker-compose.yml`](docker-compose.yml) nutzt das fertige Image `ghcr.io/heckertobias/plushies`:

```bash
cp .env.example .env    # Werte eintragen
docker compose up -d
```

Die App läuft dann auf Port 3000. Datenbank-Migrationen laufen beim Start automatisch. Für Push-Nachrichten und die
Installation als PWA ist HTTPS nötig, also ein Reverse-Proxy davor.

### Konfiguration

| Variable | Pflicht | Bedeutung |
|---|---|---|
| `AUTH_PASSWORD` | ja | Passwort für den Login |
| `SESSION_SECRET` | ja | Schlüssel für das Session-Cookie, mindestens 32 zufällige Zeichen |
| `ICAL_TOKEN` | für Kalender und Widget | Token, das in der URL mitgegeben wird |
| `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`, `VAPID_SUBJECT` | für Push | Alle drei setzen; Schlüssel erzeugt `npx web-push generate-vapid-keys` |
| `TZ` | nein | Zeitzone für den Tageswechsel, Standard `Europe/Berlin` |
| `PORT` | nein | Port auf dem Host (nur Compose), Standard `3000` |
| `DATABASE_URL` | nein | SQLite-Datei, in der Compose-Datei `file:/data/plushies.db` |
| `UPLOADS_DIR` | nein | Ordner für Fotos, in der Compose-Datei `/uploads` |

### Kalender abonnieren

```
https://<deine-domain>/api/ical?token=<ICAL_TOKEN>
```

Wer die URL kennt, kann alle Einträge lesen. Sie SOLLTE deshalb nicht weitergegeben werden.

### Backup

Ins Backup gehören die Volumes `plushies_db` (SQLite) und `plushies_uploads` (Fotos). Für eine konsistente Kopie der
Datenbank den Container kurz stoppen.

## Entwicklung

Voraussetzung: Node.js (das Image nutzt Version 26).

```bash
npm ci
cp .env.example .env
npm run dev         # http://localhost:3000
```

| Befehl | Zweck |
|---|---|
| `npm test` | Tests |
| `npm run typecheck` | TypeScript prüfen |
| `npm run db:generate` | Migration aus `lib/schema.ts` erzeugen |

Technik: Next.js, React, Tailwind CSS, Drizzle ORM und SQLite (libSQL).

Sicherheitslücken bitte vertraulich melden: [SECURITY.md](.github/SECURITY.md).

## Lizenz

[MIT](LICENSE) © Tobias Hecker
