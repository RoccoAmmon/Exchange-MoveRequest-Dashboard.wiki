# Installation

## Voraussetzungen

| | |
|---|---|
| Betriebsserver | Windows Server mit Exchange Server **2019 On-Premises** oder **Exchange SE (Subscription Edition)** |
| Shell | Windows PowerShell 5.1 (Exchange Management Shell) |
| Rechte | **Administrator** – `System.Net.HttpListener` benötigt HTTP-Reservierungsrechte |
| Netzwerk | Zugriff auf den Exchange-Server; Localhost reicht, wenn das Skript dort läuft |
| Exchange-Cmdlets | `Get-MoveRequest`, `Get-MoveRequestStatistics`, `New-MoveRequest`, `Resume-MoveRequest`, `Remove-MoveRequest` |

Keine Module zu installieren, keine Datenbank, kein Dienst – das Skript ist eine einzelne Datei.

## Holen des Codes

```powershell
git clone https://gitlab.com/RoccoAmmon/Exchange-MoveRequest-Dashboard.git
cd Exchange-MoveRequest-Dashboard
```

Ohne Git: auf der Projektseite **Code → Download** herunterladen und entpacken.

## Erster Start

In einer **administrativen** Exchange Management Shell:

```powershell
.\Exchange-MoveRequest-Dashboard.ps1
```

Der Browser öffnet automatisch `http://localhost:8585/`.

Erste Sekunden: Die Tabelle füllt sich mit den Grunddaten aus `Get-MoveRequest`, die Detailwerte
(Fortschritt, übertragene Größe) laufen im nächsten Polling-Lauf nach – in der Spalte steht bis
dann `...`.

## Nützliche Aufrufe

```powershell
# Port und Aktualisierungsintervall anpassen
.\Exchange-MoveRequest-Dashboard.ps1 -Port 9090 -AktualisierungsIntervall 15

# Nur einen Batch beobachten
.\Exchange-MoveRequest-Dashboard.ps1 -BatchName "MBX2026Q1"

# Ohne automatischen Browserstart (Remote-Session, RDP)
.\Exchange-MoveRequest-Dashboard.ps1 -KeinBrowser

# Sehr viele laufende Jobs entlasten
.\Exchange-MoveRequest-Dashboard.ps1 -Parallelitaet 8 -MaxDetailAbrufe 100
```

## Beenden

- Schalter **„Server stoppen"** in der GUI, oder
- `Invoke-RestMethod http://localhost:8585/api/stop` aus einer zweiten Shell.

Das Skript schreibt den Log-Stream sauber zu und gibt den Port frei.

## Autostart (optional)

Das Skript ist bewusst kein Dienst. Für einen gelegentlichen Autostart reicht eine Verknüpfung mit
folgendem Ziel:

```text
powershell.exe -ExecutionPolicy Bypass -File "C:\Pfad\Exchange-MoveRequest-Dashboard.ps1" -KeinBrowser
```

Vor dem Ausführen in einen geplanten Task oder die Registry eintragen, immer unter einem Konto mit
Exchange-Administrationsrechten **und** lokalen Admin-Rechten.

## Update

```powershell
git pull
# danach Skript neu starten – die Version steht in .NOTES des Skripts und im CHANGELOG.md
```
