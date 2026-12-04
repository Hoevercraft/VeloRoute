# CLAUDE.md

## Zweck
VeloRoute ist ein Fahrradrouten-Planer als statische Web-App/PWA (UI auf Deutsch): Karte (Leaflet), Routing, GPX-Export.

## Struktur
- `index.html` – die komplette App (HTML, CSS, JS in einer Datei). Externe Abhängigkeiten nur per CDN (Leaflet 1.9.4 über cdnjs, Google Fonts).
- `manifest.json`, `sw.js` – PWA-Manifest und minimaler Service Worker (leerer fetch-Handler, kein Caching).
- `Index-Backup` – ältere Kopie der App; nicht bearbeiten, außer ausdrücklich gewünscht.
- Externe Dienste: BRouter (Routing), Nominatim/Photon (Geocoding), Overpass, OpenTopoMap/OSM (Kacheln); optional GraphHopper/OpenRouteService mit Schlüssel, den der Nutzer im Browser eingibt (localStorage `vr_key_gh`, `vr_key_ors`).
- App-Zustand liegt in localStorage unter `vr_state`.

## Lokal starten
Kein Build, keine Abhängigkeiten. `index.html` über einen beliebigen statischen Webserver ausliefern (für Manifest/Service Worker nicht per `file://` öffnen).

## Veröffentlichung
GitHub Pages aus `main`, Root (`/`): https://hoevercraft.github.io/VeloRoute/ – jeder Push auf `main` geht live.

## Konventionen
- Alles bleibt in der einen `index.html`; keine Build-Tools oder npm einführen.
- CSS-Farben über die Variablen in `:root`.
- Dunkles Theme, Akzent `#22c55e`.

## Secrets
Secrets (Tokens, API-Keys, Passwörter, `.env`) werden nie committet; ein globaler gitleaks-pre-commit-Hook blockiert sie. Den Hook nie mit `--no-verify` umgehen; bei einem Fehlalarm den Nutzer fragen.
