# WorkForm – Arbeitsnachweis · Downloads

Hier liegen die fertigen Versionen von **WorkForm** (Paradise Server IT Solutions).
Der Quellcode ist privat; dieses Repository enthält nur die Releases. Installierte WorkForm-Versionen
holen sich Updates von hier automatisch.

## Installation

1. **[WorkForm-Setup.exe herunterladen](https://github.com/lucerado-labs/workform-updates/releases/latest/download/WorkForm-Setup.exe)** (neueste Version) und starten.
   - Windows SmartScreen meldet evtl. „Unbekannter Herausgeber“ → **Weitere Informationen** → **Trotzdem ausführen**.
2. **Installationsordner** wählen (Standard: `%LOCALAPPDATA%\Programs\WorkForm`, keine Admin-Rechte nötig).
3. **Datenbankserver:**
   - **Bestehenden Datenbankserver eintragen** – Rechnername oder IP des Servers, auf dem die WorkForm-Datenbank läuft (normaler Arbeitsplatz).
   - **Ordner „Datenbankserver“ anlegen** – nur auf dem **einen** Rechner, auf dem die Datenbank mit Docker laufen soll. Danach im Ordner `docker compose up -d` ausführen (Anleitung `LIESMICH.md` im Ordner).
   - **Überspringen** – später in WorkForm unter „Einstellungen“ eintragen.
4. Fertig. Beim ersten Start in WorkForm unter **Einstellungen** ggf. Benutzer/Passwort der Datenbank eintragen,
   „Speichern & verbinden“ klicken und je Stadt die Excel-Liste auswählen.

Ohne Installation: `WorkForm-<Version>-portable.exe` direkt starten (keine automatischen Updates).

## Updates

Nichts zu tun: WorkForm prüft alle 4 Stunden, lädt neue Versionen im Hintergrund und spielt sie beim nächsten
Programmstart ein. Ein grüner Punkt am Zahnrad „Einstellungen“ zeigt ein bereitliegendes Update; dort auch
„Nach Updates suchen“ und „Jetzt installieren und neu starten“.

## Ältere Version (Downgrade)

Unter **[Releases](https://github.com/lucerado-labs/workform-updates/releases)** beim gewünschten Release
`WorkForm-Setup-<Version>.exe` herunterladen und ausführen. Der Installer fragt nach; automatische Updates
überspringen danach die fehlerhafte Version.

## Für Administratoren

| Aufgabe | Befehl |
|---|---|
| Installation ohne Fragen | `WorkForm-Setup.exe /SILENT /SERVER=192.168.1.20:5432` |
| mit Datenbankserver-Ordner | `WorkForm-Setup.exe /SILENT /DATENBANKSERVER` |
| Downgrade ohne Fragen | `WorkForm-Setup-<Version>.exe /SILENT /DOWNGRADE` |
| Deinstallieren | Windows → Einstellungen → Apps → „WorkForm – Arbeitsnachweis“ |

Alle Dateien eines Releases sind über `version.json` (SHA-256-Prüfsummen) und `version.json.sig`
(ECDSA-Signatur) abgesichert.
