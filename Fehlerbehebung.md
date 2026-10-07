# Fehlerbehebung

## Start schlägt fehl

### „Zugriff verweigert" / `HttpListenerException`
**Ursache:** `System.Net.HttpListener` erfordert Administratorrechte für die HTTP-Reservierung.

**Lösung:** PowerShell als Administrator starten (Rechtsklick → „Als Administrator ausführen"),
Exchange Management Shell öffnen, Skript erneut starten.

### Port bereits belegt
**Ursache:** Eine andere Instanz oder ein anderer Dienst nutzt `8585`.

**Lösung:**
```powershell
netstat -ano | findstr :8585
.\Exchange-MoveRequest-Dashboard.ps1 -Port 9090
```

### Cmdlets nicht gefunden (`Get-MoveRequest` unbekannt)
**Ursache:** Die Exchange Management Shell wurde nicht geladen (normale PowerShell gestartet).

**Lösung:** Die Exchange-Shell öffnen oder `Add-PSSnapin Microsoft.Exchange.Management.PowerShell.SnapIn`
nachladen. Danach das Dashboard neu starten.

---

## Dashboard lädt, Tabelle bleibt leer

1. Prüfen, ob überhaupt Aufträge existieren: `Get-MoveRequest`
2. Prüfen, ob `Get-MoveRequestStatistics -Identity <ein Auftrag>` in derselben Shell funktioniert
3. Log unter `C:\ExchangeMigrationLog` ansehen – dort stehen die Fehler der Sammlung
4. Liegt ein Batch-Filter? `-BatchName` zurücksetzen, falls der gesuchte Batch anders heißt

Existiert die Tabelle, zeigt aber `...` in der Fortschrittsspalte: Das ist der **Erstablauf** – die
Grunddaten sind da, die Details kommen mit dem nächsten Polling-Lauf (Sekunden).

---

## `maxenvelopesizekb`-Fehler

**Symptom:** `Get-MoveRequestStatistics` bricht mit einem Envelope-Fehler ab, Detailwerte fehlen.

**Lösung:** In der Exchange Management Shell ausführen und das Skript **neu starten**:

```powershell
Set-PowerShellConfig -Identity WSMan:localhost -MaxEnvelopeSizeKb 16384
```

Hinweis: Das Skript ist auch ohne diesen Wert lauffähig, da abgeschlossene Jobs nicht mehr abgefragt
werden. Der Fehler tritt vor allem bei sehr großen Statistik-Antworten (viele BadItems, lange
Journalhistories) auf.

---

## Dashboard reagiert langsam bei vielen Jobs

| Maßnahme | Wirkung |
|---|---|
| `-Parallelitaet 8` | Statistikabrufe parallel statt sequenziell |
| `-MaxDetailAbrufe 100` | Begrenzt die Abfragen je Lauf, Request-Queue bleibt kurz |
| `-CacheIntervall 10` | Weniger vollständige Sammlungen |
| `-AktualisierungsIntervall 30` | Browser pollt seltener |
| `-LeerlaufIntervall 120` | Weniger Sammlungen ohne aktive Jobs |
| `-BatchName "MBX2026Q1"` | Nur den relevanten Batch sammeln |

Bei anhaltender Last zuerst `-BatchName` und `-MaxDetailAbrufe` kombinieren – das wirkt stärker als
größere Intervalle.

---

## Browser stapelt Requests / Tabelle friert ein

Das Frontend nutzt eine `setTimeout`-Kette mit `AbortController`. Tritt das Problem trotzdem auf:

1. Browser-Console öffnen (F12) und auf Netzwerk-Fehler prüfen
2. `-AbfrageTimeout` prüfen – Standard `300` s; bei extrem langsamen Servern erhöhen
3. Prüfen, ob mehrere Browser-Tabs das Dashboard offen haben (jeder pollt selbstständig)

---

## Port bleibt dicht / „Verbindung abgelehnt" nach einiger Zeit

**Ursache:** In Version < 2.0 wurde der Response-Stream nicht in einem `finally` geschlossen,
fehlgeschlagene Requests leckten TCP-Verbindungen.

**Lösung:** Auf Version 2.0+ aktualisieren (`git pull`), Skript neu starten. Zusätzlich prüfen:

```powershell
netstat -ano | findstr :8585
```

---

## Verschiebung startet nicht

| Prüfung | Details |
|---|---|
| Ziel-Datenbank existiert und ist gemountet | Wird beim Start automatisch vorabgeprüft |
| Quelldatenbank | Darf leer bleiben – dann werden alle gewählten Postfächer verschoben |
| Vorabtest aktiv? | `Vorabtest = "nur-pruefen"` erzeugt bewusst **keine** MoveRequests |
| Rechte | Das Konto braucht Rechte auf Quell- und Ziel-Datenbank |

Die Fehlermeldung des `New-MoveRequest`-Jobs erscheint im Dashboard unter
`/api/move-status` und im Log.

---

## Systemmailbox-Prüfung (Hinweis)

In Version 2.1 gab es eine Prüfung der Systemmailbox beim Start einer Verschiebung. Sie wurde in
**v2.2 entfernt**, weil sie normale Verschiebungen fälschlich blockiert hat. Wenn ein älteres
Skript Starts verweigert mit Hinweis auf Systemmailboxen: aktualisieren.

---

## Problem melden

Bitte im Projekt als **Issue** öffnen und beilefen:

- Exchange-Version und PowerShell-Version
- Anzahl der gleichzeitigen MoveRequests
- Verwendete Parameter
- Auszug aus dem Log (`C:\ExchangeMigrationLog\LiveDashboard_*.log`) – Adressen vorher schwärzen
