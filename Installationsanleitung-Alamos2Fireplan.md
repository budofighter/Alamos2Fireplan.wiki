# Alamos2Fireplan – Installationsanleitung

## Systemvoraussetzungen

* Windows 10/11 oder Windows Server
* Adminrechte **nur für die Installation** (Dienst-Registrierung)
* **Kein separates Python nötig** – ist im Paket enthalten (kein PATH, kein venv)
* Ein MQTT-Broker (lokal per install.bat einrichtbar, siehe Mosquitto-Anleitung)

## Installation

1. Release-ZIP in einen beliebigen Ordner entpacken (z. B. Downloads).
2. **`install.bat`** doppelklicken (fragt automatisch nach Adminrechten). Das Skript:
   * kopiert die Dateien nach **`C:\Alamos2Fireplan`** (fester Installationsort),
   * registriert den Dienst **`Alamos2Fireplan`** (Autostart, Konto `LocalSystem`),
   * fragt optional, ob ein lokaler **Mosquitto-Broker** eingerichtet werden soll
     (siehe Mosquitto-Anleitung),
   * startet den Dienst.
3. Nach der Installation:
   * Weboberfläche: **http://localhost:5000**
   * Standard-Passwort: **`112112`** – bitte nach dem ersten Login unter
     *Einstellungen* ändern!

> **Hinweis:** `install.bat` immer aus dem **entpackten Ordner** starten, nicht aus
> `C:\Alamos2Fireplan`.

## Update

Der Ablauf ist identisch zur Installation:

1. Neue Version herunterladen und entpacken.
2. **`install.bat`** aus dem entpackten Ordner starten.

Das Skript erkennt die bestehende Installation automatisch, **sichert vorher `config/`,
`alarme.db` und `logs/`** (nach `C:\Alamos2Fireplan\backups\`), ersetzt nur den Code und
startet den Dienst neu. **Einstellungen und Datenbank bleiben erhalten.**

## Deinstallation

1. `uninstall.bat` als Administrator starten (bzw. doppelklicken).
2. Es wird gefragt:
   * ob der lokale **Mosquitto-Broker** mitentfernt werden soll,
   * ob der **Installationsordner** `C:\Alamos2Fireplan` (inkl. Config, Datenbank,
     Backups) komplett gelöscht werden soll.

## Autostart beim Boot

Der Dienst ist registriert mit:

* Starttyp: **Automatisch**
* Konto: **LocalSystem** (kein Benutzerlogin nötig)

## Fehlerbehebung

* Logs im Installationsordner:
  * `logs/app.log` – Anwendung (Alarme, MQTT, API)
  * `logs/service.log` – Dienst-Ausgabe
  * `logs/setup.log` – Installations-/Update-Protokoll
* Dienststatus prüfen:
  ```powershell
  Get-Service -Name Alamos2Fireplan

Datenbank: C:\Alamos2Fireplan\alarme.db

Hinweise für Administratoren

Dienst manuell bearbeiten:
C:\Alamos2Fireplan\tools\nssm.exe edit Alamos2Fireplan

Firewall: Port 5000 nur öffnen, wenn die Weboberfläche von anderen Rechnern erreichbar sein soll.


