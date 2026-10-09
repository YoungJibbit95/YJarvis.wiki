<!-- YJarvis managed wiki page; edit docs/wiki/pages in the application repository. -->

# Aktuelle Funktionen nach Kategorien

Stand dieser Einordnung ist der fachlich geprüfte Commit in der Fußzeile.
[Roadmap](https://github.com/YoungJibbit95/YJarvis/wiki/Roadmap) beschreibt zukünftige Funktionen separat.

| Kategorie | Aktueller Inhalt | Status / Grenze |
|---|---|---|
| Gespräch | lokale Ollama-Antworten, Sitzungen, Nachrichtenhistorie, Streaming, deterministische Antworten | aktiver Legacy-Pfad; Ollama/Modell erforderlich |
| Desktop | Electron/React, responsive Anwendungshülle, Navigation, Tokens/Primitive | integriert; große Legacy-UI-Verantwortlichkeiten bleiben |
| Einrichtung | Readiness-Anzeige, erster Setup-Zugang, erneuter Check | integriert, lesend; keine Installation |
| Modelle | kuratierter Offline-Katalog und Kategorienbrowser | integriert, beschreibend; keine Auswahl/Activation/Downloads |
| Hardware | OS, Architektur, CPU-Anzahl, RAM, Runtime-Speicher | integriert, lesend; keine Performance-Bewertung |
| Windows-Grafikadapter | DXGI-Beschreibungen, dedizierter Speicher, Shared-Memory-Limit, Klassifikation | integriert, lesend; kein Nachweis verfügbarer KI-Beschleunigung |
| Sprache | Mikrofonsegmentierung, Whisper-STT, Piper/`say`-TTS, Text-only, Echo-Unterdrückung | Legacy; macOS-Pfad, Windows-Audio unbestätigt |
| Apps/Browser | URL/App-Öffnen, Raycast öffnen/Kommandos | native Legacy-macOS-Tools mit Freigabe |
| Zwischenablage | Text lesen und ersetzen | Legacy `pbpaste`/`pbcopy`; keine produktive Windows-Verdrahtung |
| Produktivität | Erinnerungen, Kalender, Notizen, Mailentwurf, Nachrichten, Kontakte, Musik | AppleScript/macOS; keine Windows-Parität |
| Dateien | Text lesen, überschreiben, anhängen | Legacy mit erlaubten Pfaden; keine Windows-Mutationsfreigabe |
| Lernen | explizite Trigger, gespeicherte Einzelaktionen, Erfolgs-/Latenzstatistik | Legacy; keine allgemeinen autonomen Lernprozesse |
| Gedächtnis | lokale Gesprächshistorie und Kompaktierung/FTS-Kontext | Legacy; keine semantischen V2-Memory-Objekte |
| Freigaben | ausstehende Aktionen genehmigen/ablehnen; lokale Protokolle | Legacy; jedes Tool weiterhin mit Freigabe |
| Smart Home | Entitäten, lokale Zustandsänderung, UI/API | **Stub**, keine tatsächliche Home-Assistant-Anbindung |
| Persistenz | SQLite, sichere Baseline-Migration/Legacy-Adoption | integriert; neue Plan-/Trust-Tabellen nicht eingeführt |
| V2-Verträge | Turn, Action, Plan, PolicyDecision, Observation, typed ToolSpec/Inputs/Outputs | isolierte Domain-Verträge; kein neuer Produktions-Wire-Vertrag |
| V2-Runtime | semantischer Katalog, Runtime-Kernel, explizite Provider-Registry | isoliert; keine Auto-Discovery, Timeout-Enforcement oder Policy |
| Windows URL-Provider | typisierte HTTP(S)-Übergabe an `os.startfile` | isoliert; kein Browser-Ladebeweis, keine Chat-Freischaltung |
| Windows Clipboard-Read-Provider | Unicode-Text über eine lesende Win32-Grenze | isoliert; kein Clipboard-Schreiben, keine Chat-Freischaltung |

Mehr Details: [Chat/Desktop](https://github.com/YoungJibbit95/YJarvis/wiki/Chat-und-Desktop),
[Tools](https://github.com/YoungJibbit95/YJarvis/wiki/Tools-und-Integrationen), [Sprache](https://github.com/YoungJibbit95/YJarvis/wiki/Sprache-und-Audio),
[Gedächtnis](https://github.com/YoungJibbit95/YJarvis/wiki/Gedaechtnis-und-Routinen), [Architektur](https://github.com/YoungJibbit95/YJarvis/wiki/Architektur).
„Implementiert“ belegt Quellcode, keine durch diesen Dokumentationszyklus
ausgeführte native Integration.


---
Fachlich geprüft: 2026-10-08 · [Quellstand 7419614bfa3c](https://github.com/YoungJibbit95/YJarvis/commit/7419614bfa3ce97e038db9c0bec06f24c5b3acb6). Git-Historie veröffentlicht bis [2374d4d5bb06](https://github.com/YoungJibbit95/YJarvis/commit/2374d4d5bb0636a36faf0df94a10b3e5b18e079d).
