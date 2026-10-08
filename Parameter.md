# Parameter

Alle Parameter sind optional. Aufrufbeispiel:

```powershell
.\Exchange-MoveRequest-Dashboard.ps1 -Port 9090 -BatchName "MBX2026Q1"
```

## Übersicht

| Parameter | Typ | Standard | Beschreibung |
|---|---|---:|---|
| `-Port` | `int` | `8585` | Port des lokalen Webservers. URL: `http://localhost:<Port>/` |
| `-AktualisierungsIntervall` | `int` | `10` | Sekunden zwischen zwei Polling-Läufen des Browsers (`/api/data`) |
| `-CacheIntervall` | `int` | `5` | Sekunden, für die ein bereits gesammelter Snapshot ohne neue Exchange-Abfrage ausgeliefert wird |
| `-AbfrageTimeout` | `int` | `300` | Sekunden, nach denen der Browser einen laufenden `/api/data`-Request abbricht |
| `-LeerlaufIntervall` | `int` | `60` | Sekunden zwischen zwei Sammlungen, wenn keine aktiven Jobs mehr laufen |
| `-BatchName` | `string` | `""` | Filter auf einen Move-Batch (leer = alle) |
| `-Parallelitaet` | `int` | `4` | Anzahl paralleler `Get-MoveRequestStatistics`-Abrufe über einen Runspace-Pool (`1` = sequenziell) |
| `-MaxDetailAbrufe` | `int` | `0` | Maximale Statistikabrufe pro Sammlung, `0` = unbegrenzt |
| `-KeinBrowser` | `switch` | aus | Browser nicht automatisch öffnen |
| `-KeinAutoStopp` | `switch` | aus | Andere Instanz auf demselben Port **nicht** automatisch beenden |

## Empfehlungen nach Szenario

| Szenario | Vorschlag |
|---|---|
| Wenige Jobs (< 50) | Standardwerte |
| Viele Jobs (200–500) | `-Parallelitaet 8 -MaxDetailAbrufe 100` |
| Nur ein Migration-Wellenfang | `-BatchName "MBX2026Q1"` |
| Lange Intervalle gewünscht | `-AktualisierungsIntervall 30 -LeerlaufIntervall 120` |
| Remote-/RDP-Session | `-KeinBrowser` |

## Details

### `-Port`
Der `HttpListener` meldet den Port beim Start. Die Reservierung `http://localhost:<Port>/`
erfordert Administratorrechte.

Läuft auf diesem Port **bereits eine Instanz dieses Dashboards, wird sie beim Start automatisch
beendet** (v2.6): erst wird per HTTP geprüft, ob dort schon jemand antwortet, dann die fremde
Instanz über ihre eigene `/api/stop`-Route sauber gestoppt, im Notfall per `Stop-Process`.
Damit fällt der bekannte Fehler 32 („Datei wird von einem anderen Prozess verwendet") gar nicht
mehr auf. Mit `-KeinAutoStopp` bleibt die andere Instanz unangetastet – dann scheitert der Start
allerdings, solange das URL-Präfix belegt ist. Instanzen auf anderen Ports werden nie angerührt.

### `-KeinAutoStopp`
Schaltet das automatische Beenden anderer Instanzen ab (siehe `-Port`). Sinnvoll, wenn mehrere
Dashboards parallel laufen sollen oder ein anderer Prozess bewusst auf dem Port bleiben soll.
Im Log erscheint dann nur eine Warnung mit den laufenden Instanzen.

### `-CacheIntervall`
Steuert den Sammlungs-Snapshot: überlappende Anfragen bekommen sofort den letzten Stand, statt die
Exchange-Sammlung erneut anzufragen. Werte unter `5` erhöhen die Last auf den Server deutlich.

### `-Parallelitaet`
Runspace-Pool für `Get-MoveRequestStatistics`. Ab ca. 4–8 ist der Pool ausgelastet; höhere Werte
bringen bei langsamem Speicher (große MDBs) nichts und erhöhen die Exchange-Last.

### `-MaxDetailAbrufe`
Begrenzt, wie viele Statistikabfragen ein Lauf ausführt. Offene Details werden immer zuerst
nachgeholt, sodass kein Job dauerhaft übersprungen wird. Hilfreich, um die Request-Queue kurz zu
halten, wenn hunderte Jobs gleichzeitig laufen.

### `-AbfrageTimeout`
Browserseitig: Stoppt hängende Requests, bevor sich der Browser Stapel bildet. `0` deaktiviert den
Abbruch nicht empfohlen.

### `-BatchName`
Filtert bereits beim Sammeln – es werden nur MoveRequests dieses Batches abgefragt. Das reduziert
Laufzeit und Loggröße erheblich.
