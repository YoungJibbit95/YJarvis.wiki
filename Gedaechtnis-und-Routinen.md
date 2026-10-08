<!-- YJarvis managed wiki page; edit docs/wiki/pages in the application repository. -->

# Gedächtnis und Routinen

## Was heute vorhanden ist

Nachrichten, Einstellungen und gelernte Befehle werden lokal in SQLite
gespeichert. Gesprächskontext wird begrenzt und periodisch kompakt abgelegt;
FTS/gespeicherte Memory-Inhalte liefern Kontext. Diese Legacy-Funktion ist
kein allgemeines semantisches Langzeitgedächtnis.

Explizite Lernkommandos:

```text
/learn "abendroutine" => oeffne raycast
/learn-list
/unlearn "abendroutine"
```

Ein Trigger wird einer bestehenden **einzelnen** Tool-Aktion zugeordnet.
Freigaben bleiben erforderlich. Lokale Erfolgs-/Fehler-/Latenzstatistik kann
Legacy-Routingentscheidungen beeinflussen; sie trainiert kein neues LLM und
verleiht keine pauschale autonome Ausführungserlaubnis.

## Geplantes Memory V2

YJ2-13 trennt Vorlieben, Personen, Projekte, Fakten, Korrekturen, Routine-Hinweise
und Arbeitskontext. Geplant sind Herkunft, Confidence, Gültigkeit, Ablösung und
inspizierbare/löschbare Einträge. Nicht jede Unterhaltung soll dauerhaft zu
einer Tatsache umgewandelt werden. Eine Vektordatenbank ist nicht vorausgesetzt;
FTS kann zunächst reichen.

## Geplante Routines V2

YJ2-14 wandelt gelernte Befehle verlustfrei in Planvorlagen um. Der Legacy-Fall
wird ein Plan mit einer Aktion; spätere Routinen dürfen mehrere abhängige
Aktionen enthalten. Routinen erzeugen Pläne und ersetzen keine Policy-Prüfung.
Historische Nutzungs-/Erfolgsstatistik soll erhalten bleiben.

Quellen: [Legacy-Agent](https://github.com/YoungJibbit95/YJarvis/blob/7419614bfa3ce97e038db9c0bec06f24c5b3acb6/apps/agent/jarvis_agent/agent_service.py),
[Datenhaltung](https://github.com/YoungJibbit95/YJarvis/blob/7419614bfa3ce97e038db9c0bec06f24c5b3acb6/apps/agent/jarvis_agent/db.py),
[Architekturplan](https://github.com/YoungJibbit95/YJarvis/blob/7419614bfa3ce97e038db9c0bec06f24c5b3acb6/docs/architecture/YJarvis_V2_Architecture_and_Browser_Agent_Master_Prompt.md).


---
Fachlich geprüft: 2026-10-08 · [Quellstand 7419614bfa3c](https://github.com/YoungJibbit95/YJarvis/commit/7419614bfa3ce97e038db9c0bec06f24c5b3acb6). Git-Historie veröffentlicht bis [b18434105376](https://github.com/YoungJibbit95/YJarvis/commit/b18434105376993978411d29e6b5ba40da4b14a6).
