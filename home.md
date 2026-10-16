# Exchange MoveRequest Dashboard – Wiki

Willkommen im Wiki zum **Exchange-MoveRequest-Dashboard** – einem einzelnen PowerShell-Skript, das ein
Live-Dashboard für Postfachverschiebungen (MoveRequests) auf einem Exchange Server 2019 On-Premises oder Exchange SE (Subscription Edition)
bereitstellt.

## Seitenübersicht

| Seite | Inhalt |
|---|---|
| [[Installation]] | Voraussetzungen, Clone, erster Start, Autostart |
| [[Parameter]] | Alle `-Parameter` mit Standardwerten und Beispielen |
| [[API-Routen]] | HTTP-Endpoints des Mini-Webservers für eigene Auswertungen |
| [[Architektur]] | Stabilitätskern, Caches, Runspace-Pool, Logging |
| [[Fehlerbehebung]] | Häufige Fehler und deren Lösungen |

## Kurzfassung

```powershell
# Administrative Exchange Management Shell
.\Exchange-MoveRequest-Dashboard.ps1
# -> http://localhost:8585/
```

**Was es kann**

- Live-Tabelle aller MoveRequests, Aktualisierung per AJAX ohne Seiten-Reload
- Aktive Jobs (`InProgress`, `CompletionInProgress`, `Queued`) immer oben
- Suspendierte Einzelanforderung per Button **„Abschließen"** direkt in der Zeile
  (auch `AutoSuspended`), Batch- und Global-Variante zusätzlich
- **Mehrfachauswahl**: mehrere suspendierte Zeilen anhaken und mit
  **„Auswahl abschließen"** in einem Schritt fortsetzen – inklusive
  „Alle sichtbaren auswählen" (respektiert die Suche)
- Postfächer auswählen und direkt verschieben (`New-MoveRequest`) – dazu die **Postfachart**
  umschalten: *Benutzerpostfächer*, *Sonderpostfächer*, *Postfächer mit Archiv* oder *Alle*.
  Sonderpostfächer
  (**Arbitration, AuditLog, AuxAuditLog, öffentliche Postfächer, Archiv**, SystemMailbox,
  Migration, Discovery) waren vorher ausgefiltert, jetzt separat anzeigbar, auswählbar und
  verschiebbar (Health-Postfächer bleiben verborgen)
- Suspendierte Aufträge fortsetzen (`Resume-MoveRequest`)
- Abgeschlossene Aufträge aufräumen (`Remove-MoveRequest`)
- Vorabtest mit `-WhatIf`, Priorität und BadItemLimit aus der GUI wählen
- **Light-Modus** (`-Light`, Alias `-NurStatus`): nur Anzeigename, Status, Quell-/Ziel-DB und
  Batch – ganz ohne `Get-MoveRequestStatistics`, also deutlich schneller bei vielen hunderten
  Verschiebeanforderungen
- Beim Start wird geprüft, ob auf dem Port schon ein Dashboard läuft: dieses wird dann
  automatisch beendet (zweimal geprüft, direkt vor dem Start des HTTP-Servers, seit v2.8 auch
  mit einem Nachlegen bei Fehler 32)
- **Versionsnummer in der Oberfläche** (seit v2.11): Marke neben der Überschrift, im
  Seitentitel und in der Fußzeile – sie wird aus dem `.NOTES`-Block des Skripts gelesen,
  Skript und Anzeige können also nicht auseinanderlaufen
- **Sonderpostfächer wirklich abrufen** (seit v2.12): `Get-Mailbox` ohne Schalter liefert
  System- und Arbitration-Postfächer nicht (Microsoft-Verhalten) – deshalb fragt das
  Dashboard zusätzlich mit `-Arbitration`, `-AuditLog`, `-AuxAuditLog`, `-Migration`,
  `-PublicFolder` und `-Archive` ab und führt die Treffer nach der Identität zusammen.
  Jede Quelle läuft einzeln im `try`, ein Fehlschlag bleibt ohne Folgen auf die übrige
  Liste; die Schalter werden vorab über `Get-Command` auf Verfügbarkeit geprüft
- **Postfächer mit Archiv** (seit v2.12): eigene Ansicht in der Postfachart-Auswahl
  (`?typ=archiv`) – zeigt auch ganz normale Benutzerpostfächer mit aktiviertem Archiv,
  Zeilen mit eigenem Archiv-Postfach tragen die Kategorie `Archiv`
- **Fehlerdiagnose bei fehlgeschlagenen Verschiebungen** (seit v2.13): jede
  fehlgeschlagene Verschiebung nennt den Ausführungskontext des Jobs (Konto,
  Administrator-Status, PowerShell-Version und -Bitness), Exception-Typ,
  InnerException und `FullyQualifiedErrorId` – bei „Der Zugriff wurde
  verweigert" zusätzlich den Handlungshinweis (manueller EMS-Vergleichstest,
  ggf. Dashboard als Administrator starten). Beim Skriptstart steht der
  eigene Kontext im Log (`Ausfuehrungskontext:`), denn `Start-Job` läuft als
  Kindprozess mit demselben Token
- **Selbst-Elevation** (seit v2.14): startet das Skript ohne
  Administrator-Rechte, wird es automatisch mit UAC elevated neu
  gestartet – alle Parameter gehen mit, das Ausgangsfenster schliesst
  sich. Bei Ablehnung der UAC-Frage läuft es ohne Erhebung weiter,
  aber mit WARNUNG im Log und einem Hinweisdialog, denn System- und
  Arbitration-Postfächer brauchen das erhöhte Token

**Wer braucht es?**

Jede/n, die/der während einer Postfachmigration live mitverfolgen will, welche Postfächer gerade
verschoben werden, wie weit die laufenden Jobs sind – ohne sich dafür eine Exchange Management Shell
offen zu halten und von Hand `Get-MoveRequest`/`Get-MoveRequestStatistics` abzusetzen.

## Hinweise

- Das Skript muss **als Administrator** ausgeführt werden (`HttpListener`).
- Logfiles landen in `C:\ExchangeMigrationLog`.
- Lizenz: MIT, Autor: Rocco Ammon.
