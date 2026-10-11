<!-- YJarvis managed wiki page; edit docs/wiki/pages in the application repository. -->

# YJarvis Wiki

YJarvis ist ein privater, lokal ausgerichteter Desktop-Assistent für deutsche
Text- und Sprachinteraktion. Der Agent nutzt FastAPI, SQLite und Ollama; die
Oberfläche nutzt Electron, React und TypeScript. Windows 11 x64 ist das primäre
aktuelle Ziel, macOS Apple Silicon bleibt ein eigenständiges Ziel. Linux dient
der automatisierten Headless-Prüfung.

## Einstieg

1. [Dependencies und Systemvoraussetzungen](https://github.com/YoungJibbit95/YJarvis/wiki/Dependencies) prüfen.
2. [Windows installieren](https://github.com/YoungJibbit95/YJarvis/wiki/Installation-Windows) oder
   [macOS installieren](https://github.com/YoungJibbit95/YJarvis/wiki/Installation-macOS).
3. [Setup und Modelle konfigurieren](https://github.com/YoungJibbit95/YJarvis/wiki/Setup).
4. [Aktuelle Funktionen](https://github.com/YoungJibbit95/YJarvis/wiki/Funktionen) und
   [Plattformgrenzen](https://github.com/YoungJibbit95/YJarvis/wiki/Plattformstatus) beachten.
5. Bei Problemen: [Troubleshooting](https://github.com/YoungJibbit95/YJarvis/wiki/Troubleshooting).

## Orientierung

| Bereich | Inhalt |
|---|---|
| [Dokumentationsindex](https://github.com/YoungJibbit95/YJarvis/wiki/YJarvis-Documentation-and-Wiki) | Alle technischen Seiten und Lesepfade |
| [Architektur](https://github.com/YoungJibbit95/YJarvis/wiki/Architektur) | Laufender Legacy-Pfad, isolierte V2-Bausteine und Zielarchitektur |
| [API](https://github.com/YoungJibbit95/YJarvis/wiki/API) | Aktuelle HTTP-, Audio-, Setup- und WebSocket-Schnittstellen |
| [Sicherheit und Daten](https://github.com/YoungJibbit95/YJarvis/wiki/Sicherheit-und-Daten) | Freigaben, lokale Speicherung und Sicherung |
| [Roadmap](https://github.com/YoungJibbit95/YJarvis/wiki/Roadmap) | Geplante Funktionen nach Kategorien und Migration |
| [Release Notes](https://github.com/YoungJibbit95/YJarvis/wiki/Release-Notes) | Fachliche Einordnung gemergter Änderungen |
| [Changelog](https://github.com/YoungJibbit95/YJarvis/wiki/Changelog) | Vollständige Commit-Nachweise mit Dateiänderungen |
| [Entwicklung](https://github.com/YoungJibbit95/YJarvis/wiki/Entwicklung) | Tests, Builds und externer Review-Prozess |
| [Dokumentationspflege](https://github.com/YoungJibbit95/YJarvis/wiki/Dokumentationspflege) | Quellen, Veröffentlichung und automatische Historie |

## So liest du den Funktionsstatus

- **Legacy implementiert:** Code ist im aktiven Anwendungspfad vorhanden;
  Betriebsfähigkeit hängt von OS, Modellen und Berechtigungen ab.
- **Integriert:** Der neue Baustein wird tatsächlich von der Anwendung verwendet.
- **Isoliert:** Gemergter, getesteter Baustein ohne Freischaltung in Chat/Planner.
- **Stub:** Oberfläche/API existiert, die echte Integration fehlt.
- **Geplant:** Architekturziel ohne veröffentlichte Implementierung.
- **Offen:** Ein PR oder lokale Arbeit ist noch kein veröffentlichter Stand.

Ein Katalogeintrag oder importierbarer Provider ist **keine** Verfügbarkeitszusage.
CI-Erfolg belegt die ausgeführten Checks, keine native Audio-/Automationsprüfung.
Die Fußzeile trennt den fachlich geprüften Stand von der automatisch erfassten
Git-Historie. Die Architektur ist ein Migrationsziel, kein Feature-Katalog des
laufenden Produkts.

Grundlage: [Entwicklungsanleitung](https://github.com/YoungJibbit95/YJarvis/blob/7419614bfa3ce97e038db9c0bec06f24c5b3acb6/docs/development.md),
[Cross-Platform-Addendum](https://github.com/YoungJibbit95/YJarvis/blob/7419614bfa3ce97e038db9c0bec06f24c5b3acb6/docs/architecture/02_WINDOWS_CROSS_PLATFORM_ARCHITECTURE_ADDENDUM.md).


---
Fachlich geprüft: 2026-10-08 · [Quellstand 7419614bfa3c](https://github.com/YoungJibbit95/YJarvis/commit/7419614bfa3ce97e038db9c0bec06f24c5b3acb6). Git-Historie veröffentlicht bis [bad64ef4b9ce](https://github.com/YoungJibbit95/YJarvis/commit/bad64ef4b9ce67a11b72f11d930e6bf5603ec761).
