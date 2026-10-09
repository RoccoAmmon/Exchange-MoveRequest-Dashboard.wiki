# Fehlerbehebung

## Start schlägt fehl

### „Zugriff verweigert" / `HttpListenerException`
**Ursache:** `System.Net.HttpListener` erfordert Administratorrechte für die HTTP-Reservierung.

**Lösung:** PowerShell als Administrator starten (Rechtsklick → „Als Administrator ausführen"),
Exchange Management Shell öffnen, Skript erneut starten.

### Fehler 32 beim Start – „… da sie von einem anderen Prozess verwendet wird"

**Symptom** im Log (Zeile `$Listener.Start()`):

```text
[FEHLER] KRITISCHER FEHLER: Ausnahme beim Aufrufen von "Start" mit 0 Argument(en):
"Der Prozess kann nicht auf die Datei zugreifen, da sie von einem anderen Prozess verwendet wird"
```

**Ursache:** Das ist **kein** belegter TCP-Port, sondern die URL-Präfix-Registrierung
`http://localhost:8585/` bei `http.sys` (Win32-Fehler 32 = `ERROR_SHARING_VIOLATION`).
Nur ein `HttpListener` kann ein Präfix belegen – verursacht hat es also fast immer ein
**zweites Dashboard**, nämlich:

- eine zweite Instanz desselben Skripts (doppelt gestartet, Fenster noch offen), oder
- die alte Version `live_moverequest_statistik.ps1` (gleicher Standard-Port 8585).

**Warum `netstat` danach nichts zeigt:** Die gescheiterte Registrierung wird sofort wieder
freigegeben. Ein Port-Check *nach* dem Fehler ist also ohne Aussagekraft – die Spur ist kalt.

**Lösung:**
```powershell
# 1. Andere Instanz suchen (Pfadangabe im CommandLine verrät es)
Get-CimInstance Win32_Process |
    Where-Object { $_.CommandLine -match 'Moverequest-Dashboard|live_moverequest_statistik' } |
    Select-Object ProcessId, CommandLine

# 2. Beenden, z. B.
Stop-Process -Id <PID>

# 3. Oder mit abweichendem Port starten
.\Exchange-MoveRequest-Dashboard.ps1 -Port 9090
```

**Seit v2.6 muss das nicht mehr von Hand passieren:** Vor dem Start prüft das Skript per HTTP,
ob auf dem Ziel-Port schon ein Dashboard antwortet, und beendet diese Instanz dann automatisch –
zuerst sauber über deren `/api/stop` (das gibt das URL-Präfix sofort frei), erst danach notfalls
per `Stop-Process`. Die Prozesssuche allein reicht dafür nicht: eine in einer *offenen Konsole*
gestartete Instanz trägt den Skriptnamen nicht in der Kommandozeile ihrer `powershell.exe` –
genau die war bisher der blinde Fleck. Mit `-KeinAutoStopp` bleibt die andere Instanz
unangetastet; bleibt das Präfix belegt, bricht der Start mit den oben genannten Hinweisen ab.

**Seit v2.5** erledigt das Skript diese Diagnose selbst: es meldet weitere laufende Instanzen
bereits beim Start und schreibt beim Fehlschlag die zum Fehlerzeitpunkt laufenden Prozesse,
die Port-Listener (PID/Prozess) und die `netsh`-Reservierungen ins Log – dazu drei Abhilfen.

**Seit v2.8** ist auch der Timing-Fleck geschlossen. Die Prüfung lief bisher nur *einmal* – und
zwar **vor** Snap-In und erster Sammlung. Genau diese rund 11 Sekunden dauert es, bis der eigene
`$Listener.Start()` kommt; wird das Präfix dazwischen übernommen, kam der Fehler 32 trotz
Auto-Stopp (Praxistest: Port um 12:00:22 frei, um 12:00:33 belegt). Jetzt:

1. Prüfung beim Start (wie bisher),
2. Prüfung erneut **unmittelbar vor jedem** `$Listener.Start()`,
3. bei einem Fehler-32-Konflikt **ein Nachlegen** – mit frischem `HttpListener`, höchstens
   3 Versuche.

Der Zwischenraum auf den Millisekundenbereich verkleinert, und das Nachlegen fängt auch die
verbleibende Race-Condition ab. Ohne `-KeinAutoStopp` wird nicht nachgelegt, damit sich zwei
Instanzen nicht im Kreis gegenseitig beenden.

**Zusätzlich:** Ein Comma-Bug (`return , $Treffer`) erzeugte zusammen mit der `@()`-Umbruchung
ein Phantom-Element ohne Felder. Dadurch kam im Log die Fehlwarnung „Es läuft bereits eine
weitere Dashboard-Instanz" samt der leeren Zeile `PID  (), Port :` – obwohl der Port frei war.
Diese Wraps sind entfernt.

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

## Warnung beim Stoppen: „Der angegebene Netzwerkname ist nicht mehr verfügbar"

**Symptom** im Log, sobald Sie im Dashboard auf **„Server stoppen"** klicken:

```text
[WARNUNG] HTTP-Listener Fehler: Ausnahme beim Aufrufen von "Write" mit 3 Argument(en): "Der angegebene Netzwerkname ist nicht mehr verfügbar"
[WARNUNG] Server-Stop angefordert.
[INFO] HTTP-Server sauber heruntergefahren.
[INFO] === Live-Dashboard beendet ===
```

**Ursache:** Der Klick bricht die laufende Browser-Anfrage ab (Tab zu, Polling beendet), während
das Skript gerade in deren Response-Stream schreibt – Win32-Fehler 64. Formal eine
`HttpListenerException`, inhaltlich nur der Weg des Clients. Der Stopp selbst funktioniert
einwandfrei, wie die folgenden drei Zeilen zeigen.

**Seit v2.9** erkennt das Skript solche Client-Abbrüche (Funktion
`Test-BrowserVerbindungsabbruch`, Codes 64, 995, 1225, 1236, 10053, 10054, 10058) und
protokolliert stattdessen:

```text
[STILL] Verbindung vom Browser geschlossen - Anfrage abgebrochen (beim Stoppen oder Schliessen des Tabs ganz normal).
```

Diese Zeile landet nur in der Datei, nicht auf der Konsole. Echte Listener-Fehler – etwa
„Zugriff verweigert" (5) oder 10061 (Verbindung abgelehnt) – bleiben weiterhin eine WARNUNG.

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
