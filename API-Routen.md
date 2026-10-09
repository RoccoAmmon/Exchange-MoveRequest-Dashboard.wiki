# API-Routen

Der Mini-Webserver (`System.Net.HttpListener`) lauscht auf `http://localhost:<Port>/`. Alle Routen
sind auch außerhalb des Browsers nutzbar – z. B. für Monitoring, Auswertung oder eigene Frontends.

> Alle Anfragen laufen **auf demselben Port** wie das Dashboard (Standard `8585`).
> Bei einem abweichenden Port den Port entsprechend ersetzen.

## Übersicht

| Route | Methode | Zweck | Rückgabe |
|---|---|---|---|
| `/` | GET | Dashboard-Seite (einmalig laden) | HTML |
| `/api/data` | GET | Aktuelle MoveRequest-Daten | JSON |
| `/api/databases` | GET | Alle Postfachdatenbanken | JSON |
| `/api/benutzer` | GET | Postfächer einer Quelle bzw. aller Datenbanken, wahlweise Benutzer- oder Sonderpostfächer (`?typ=`) | JSON |
| `/api/move` | POST | Verschiebeanforderungen erstellen | JSON |
| `/api/move-status` | GET | Status/Ergebnisse gestarteter Aufträge | JSON |
| `/api/move-aktion` | POST | Suspendierte fortsetzen / abgeschlossene löschen | JSON |
| `/api/stop` | GET | Webserver sauber beenden | JSON |

## Details

### `GET /api/data`
Liefert den aktuellen Snapshot aller MoveRequests inklusive Detaildaten. Der Browser pollt diese
Route alle `-AktualisierungsIntervall` Sekunden.

Innerhalb von `-CacheIntervall` Sekunden wird derselbe Snapshot ausgeliefert, ohne dass eine neue
Exchange-Abfrage startet. Schlägt die Sammlung fehl, kommt der letzte bekannte Stand mit
Fehlerbanner (Stale-Snapshot).

```powershell
(Invoke-RestMethod http://localhost:8585/api/data)
```

### `GET /api/databases`
Alle Postfachdatenbanken des Servers – Grundlage für die Quell-/Ziel-Auswahl in der GUI.

### `GET /api/benutzer`

| Parameter | Wirkung |
|---|---|
| `?quelle=NAME` | Nur Postfächer der angegebenen Quelldatenbank |
| `?typ=benutzer` | *(Standard)* Normale Benutzerpostfächer |
| `?typ=sonder` | Nur Sonderpostfächer: **Arbitration, AuditLog, AuxAuditLog, öffentliche Postfächer, Archiv**, SystemMailbox, Migration, Discovery |
| `?typ=alle` | Beides zusammen (Health-/Monitoring-Postfächer bleiben in keiner Ansicht) |
| `?typ=archiv` | Alle Postfächer mit aktiviertem Archiv (auch Benutzerpostfächer); Postfächer, die nur die Archiv-Abfrage liefert, tragen zusätzlich die Kategorie `Archiv` |
| *(ohne Parameter)* | Alle Benutzerpostfächer aller Datenbanken; die Zugehörigkeit steht in der Zeile |

Jedes Objekt enthält neben `AnzeigeName`, `Adresse`, `Alias`, `Datenbank` und `Bewegt` auch
`Typ` (die Kategorie, z. B. `Arbitration` oder `PublicFolder`), die Kennung `Archiv`
(`true`, wenn das Postfach ein aktiviertes Archiv hat) und `Schluessel` – die
Identität für Auswahl und Verschiebung: zuerst die SMTP-Adresse, bei Sonderpostfächern oft
ohne eigene Adresse dann Alias, Anzeigename bzw. DN.

Die Liste wird aus mehreren `Get-Mailbox`-Abfragen zusammengeführt (Grundabfrage plus
`-Arbitration`, `-AuditLog`, `-AuxAuditLog`, `-Migration`, `-PublicFolder`, `-Archive`) –
nur so erscheinen System- und Arbitration-Postfächer überhaupt. Einzelne Schalter, die
diese Exchange-Version nicht kennt, und Quellen mit Fehlern bleiben ohne Auswirkung auf
die übrige Liste.

```powershell
Invoke-RestMethod "http://localhost:8585/api/benutzer?quelle=MBX01"
Invoke-RestMethod "http://localhost:8585/api/benutzer?typ=sonder"
```

### `POST /api/move`
Erstellt Verschiebeanforderungen. JSON-Body:

```json
{
  "Quelle": "MBX01",
  "Ziel": "MBX02",
  "Benutzer": ["user1@firma.de", "user2@firma.de"],
  "Suspend": true,
  "BatchName": "MBX2026Q1",
  "Prioritaet": "High",
  "Vorabtest": "aus",
  "BadItemLimit": 10
}
```

| Feld | Werte / Bedeutung |
|---|---|
| `Quelle` | Quelldatenbank, darf leer sein (dann werden alle gewählten Postfächer verschoben) |
| `Ziel` | Zieldatenbank – wird vorher auf Existenz und Mount geprüft |
| `Benutzer` | Array von Postfachadressen |
| `Suspend` | `true` = mit `-SuspendWhenReadyToComplete` starten |
| `BatchName` | Batch-Bezeichnung für die Filterung im Dashboard |
| `Prioritaet` | `Low` / `Normal` / `High` / `Critical` / `Emergency` |
| `Vorabtest` | `aus` / `erst-pruefen-dann-verschieben` / `nur-pruefen` (letzteres nur `-WhatIf`) |
| `BadItemLimit` | `0` / `1` / `10` / `20` / `50` / `100` |

Die Erstellung läuft in einem eigenen Hintergrund-Job – das Dashboard bleibt währenddessen
bedienbar.

### `GET /api/move-status`
Status und Ergebnisse der gestarteten Verschiebeaufträge – wird vom Frontend gepollt, solange
Hintergrundjobs (Erstellen, Resume, Remove) laufen.

### `POST /api/move-aktion`
Aktionen auf bestehende Aufträge. JSON-Body:

```json
{ "Aktion": "Resume", "BatchName": "MBX2026Q1", "Alle": false, "Identity": "" }
```

| Feld | Bedeutung |
|---|---|
| `Aktion` | `Resume` (suspendierte fortsetzen) oder `Entfernen` (abgeschlossene löschen) |
| `BatchName` | Ziel-Batch; leer = alle (wenn `Alle` true) |
| `Alle` | `true` = globale Aktion über alle passenden Aufträge |
| `Identity` | *(seit v2.4)* Identity **einer einzelnen** Anforderung – z. B. aus der `Identity`-Eigenschaft einer Detailzeile von `/api/data` |
| `Identities` | *(seit v2.7)* Array von Identities aus der **Mehrfachauswahl** – der Server macht daraus genau **einen** Hintergrund-Auftrag |

Auswahlregel: `Identities` hat Vorrang, dann `Identity`, dann `Alle`, dann `BatchName`.
Ohne alle meldet der Server einen Fehler.

```json
{ "Aktion": "Resume", "Identity": "0a1b2c3d-...\\user@firma.de" }
```

Damit lässt sich genau die eine Zeile bedienen, für die im Dashboard hinter dem Status
der Button **„Abschließen"** steht – ohne den ganzen Batch mitzuziehen.

```json
{ "Aktion": "Resume", "Identities": ["0a1b2c3d-...\\a@firma.de", "4e5f6a7b-...\\b@firma.de"] }
```

Das ist der Weg der Mehrfachauswahl: mehrere angehakte Zeilen, **ein** Auftrag mit einem
Fortschrittsbalken statt eines Requests pro Zeile. Identities, die sich nicht auflösen
lassen (z. B. zwischenzeitlich abgeschlossene Anforderungen), werden protokolliert und
übersprungen – der Rest der Auswahl läuft trotzdem.

`remove` löscht ausschließlich die MoveRequest-Einträge, die Postfächer bleiben unberührt.

### `GET /api/stop`
Beendet den Webserver sauber: Response-Stream schließen, Log-Writer finalisieren, Prozess enden.

## Hinweise

- Es gibt **keine Authentifizierung** – der Server bindet nur an `localhost` und ist ohne
  `-Port`-Wechsel nicht von außen erreichbar. Nicht auf mehreren Hosts parallel exponieren.
- Antworten sind `application/json` bzw. `text/html`; Fehler kommen als JSON mit passendem
  Statuscode.
- Zu beachten bei Umleitung/Reverse-Proxy: Das Frontend erwartet Same-Origin, eigene Endpoints
  also immer auf demselben Port.
