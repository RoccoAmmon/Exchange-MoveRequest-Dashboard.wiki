# Architektur

Wie das Dashboard aufgebaut ist und warum es auch bei mehreren hundert MoveRequests stabil bleibt.

## Grobes Bild

```text
Browser (HTML/JS)
   │  GET /  ──────────────────────►  einmaliges Laden der Seite
   │  GET /api/data  (Polling)  ───►  Snapshot-Cache ──► Sammlung
   │  GET /api/databases, /api/benutzer
   │  POST /api/move, /api/move-aktion
   ▼
System.Net.HttpListener (PowerShell, Admin-Rechte erforderlich)
   │
   ├── Sammlung: Get-MoveRequest (Grunddaten)
   ├── Detailabrufe: Get-MoveRequestStatistics (Runspace-Pool, nur aktive Jobs)
   ├── Hintergrundjobs: New-/Resume-/Remove-MoveRequest
   └── Log: C:\ExchangeMigrationLog\LiveDashboard_<Zeitstempel>.log
```

## Sammlung und Caches

### Sammlungs-Snapshot (`-CacheIntervall`)
Alle überlappenden Anfragen bekommen sofort den letzten Snapshot, statt dass jede Anfrage eine
eigene Exchange-Sammlung auslöst. Das war der Hauptgrund für die wachsende Request-Queue:
vorher warte jeder Request die volle Sammlung ab – **19 s → 0,03 s** Antwortzeit.

Die TTL wird am **Ende** der Sammlung verankert, nicht am Anfang – sonst greift der Schnellpfad nie,
weil die Sammlung selbst schon länger dauelt als der Cache.

### Statistik-Cache
`Get-MoveRequestStatistics` wird nur noch für **aktive** Jobs (`InProgress`,
`CompletionInProgress`, `Queued`) abgefragt. Abgeschlossene und fehlgeschlagene Jobs kommen aus dem
Cache: **235 → 188 Abrufe** pro Sammlung.

Cache-Schlüssel: `Identity` bzw. `RequestGuid`, Fallback `DisplayName` + `BatchName`. Früher wurde
`ExchangeObjectId` verwendet – das Feld ist bei abgeschlossenen Jobs leer und nicht eindeutig,
wodurch alle Completed-Jobs dieselbe Zeile angezeigt haben. Bei Schlüsselkollisionen gibt es eine
Selbstheilung (Eintrag wird verworfen und neu aufgebaut).

### Erstablauf (v2.3)
Der erste Lauf liefert nur die Grunddaten aus `Get-MoveRequest` – das dauert Sekunden statt Minuten.
Die Detailwerte kommen im nächsten Lauf nach; bis dahin zeigt die Spalte `...` (Feld `DetailOffen`)
statt einer scheinbaren 0 %.

### Stale-Snapshot
Schlägt die Sammlung fehl, wird der letzte bekannte Stand weiter ausgeliefert – inklusive
Fehlerbanner – statt „Keine MoveRequests vorhanden". Das verhindert, dass ein temporärer
Exchange-Fehler die Sicht verschwinden lässt.

## Parallele Detailabrufe (v2.3)

Statistikabrufe laufen über einen **Runspace-Pool** (`-Parallelitaet`, Standard 4). Sequenzielle
Abrufe waren bei 300 laufenden Jobs der Hauptengpass: die Request-Queue war Minuten lang blockiert
und jede andere Anfrage (Postfächer, Datenbanken, Status) musste warten.

`-MaxDetailAbrufe` begrenzt die Anzahl der Abrufe je Sammlung (`0` = unbegrenzt). Offene Details
werden zuerst nachgeholt, damit kein Job durch die Grenze dauerhaft übersprungen wird.

## Frontend-Polling

Statt `setInterval` läuft eine **selbstkorrigierende `setTimeout`-Kette** mit `AbortController` und
In-Flight-Sperre:

- Der nächste Lauf startet erst, wenn der vorherige fertig ist (kein Stapeln bei langsamem Server).
- Läuft ein Request länger als `-AbfrageTimeout`, wird er abgebrochen und neu gestartet.
- Antworten werden per Fetch-API geholt und dynamisch in die HTML-Seite injiziert – **kein
  Seiten-Reload**.

## Connection-Handling

`Response.OutputStream.Close()` steht in einem `finally`. Ohns das leckte jeder fehlgeschlagene
Request eine TCP-Verbindung; nach etwa 10 Minuten war der Port dicht und das Dashboard nicht mehr
erreichbar (v2.0-Fix).

## Logging

| | |
|---|---|
| Verzeichnis | `C:\ExchangeMigrationLog` |
| Datei | `LiveDashboard_<Zeitstempel>.log` |
| Schreibweise | Dauerhaft offener `StreamWriter` statt `Add-Content` pro Zeile (vorher > 200 synchrone Dateioperationen pro Poll) |
| Rate-Limit | Gleiche Meldungen werden innerhalb von 5 Minuten nur gezählt, nicht erneut geschrieben |
| Rotation | Ab 10 MB, 5 Generationen werden aufbewahrt |

## Fehlerbehandlung

- `Get-StatusFarbe` / `Get-StatusPrioritaet` sind **nicht** `Mandatory` – ein Job mit leerem Status
  hätte sonst die komplette Sammlung abgebrochen (0 Zeilen).
- Zeilen ohne abrufbare Statistik werden markiert statt unterschlagen; die Tabelle zeigt damit
  alle Jobs (Gesamt = Tabellenzeilen).
- Im `catch`-Block ist `$_` der `ErrorRecord`, nicht der MoveRequest – die Fehlermeldung wird
  deshalb aus dem ErrorRecord gebaut.
