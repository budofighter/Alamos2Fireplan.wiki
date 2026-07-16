# Mosquitto MQTT-Broker – Installation & Konfiguration (Windows)

Alamos2Fireplan empfängt Alarme und Fahrzeugstatus über **MQTT**. Dafür wird ein
Mosquitto-Broker benötigt – lokal auf demselben Rechner oder auf einem anderen Server.

---

## Empfohlen: automatische Einrichtung über Alamos2Fireplan

Am einfachsten richtet **`install.bat`** den lokalen Broker mit ein. Beantworte während der
Installation die Frage **„Lokalen Mosquitto-Broker einrichten? (j/n)"** mit **`j`**. Danach
läuft alles automatisch:

* Mosquitto wird heruntergeladen und **still installiert**,
* du wirst nach **Benutzername** und **Passwort** gefragt,
* die Passwortdatei und `mosquitto.conf` werden korrekt angelegt (ohne BOM),
* der Broker-Dienst wird über **NSSM** registriert (Autostart) und die Passwortdatei
  für das Dienst-Konto lesbar gemacht,
* optional wird **Port 1883 in der Firewall** freigegeben,
* am Ende werden dir die **MQTT-Zugangsdaten für Alamos** angezeigt.

Nach der Einrichtung prüft die Routine selbst, ob der Broker auf Port 1883 lauscht.

### Zugangsdaten notieren

Am Ende der Einrichtung erscheint ein Block wie dieser:

```
==================== MQTT-ZUGANGSDATEN FUER ALAMOS ====================
  Broker (dieser Rechner): 10.114.10.130   (bzw. 127.0.0.1, wenn Alamos lokal laeuft)
  Port                   : 1883
  Benutzername           : mqtt
  Passwort               : ********
  Alarm-Topic            : Alarm_Topic
  Status-Topic           : status
======================================================================
```

* **In Alamos** trägst du als Broker die **LAN-IP** dieses Rechners ein (z. B.
  `10.114.10.130`) – oder `127.0.0.1`, falls Alamos auf demselben Rechner läuft.
* **In Alamos2Fireplan** bleibt der Broker auf **`127.0.0.1`** (nicht auf die LAN-IP
  ändern – A2F verbindet sich lokal).
* Benutzername/Passwort müssen in **Alamos**, in **Alamos2Fireplan** (Einstellungen) und im
  Broker identisch sein.

Damit ist Mosquitto fertig – die manuellen Schritte unten brauchst du nur bei einer
**manuellen Einrichtung**, einem **externen Broker** oder zur **Fehlersuche**.

---

## Manuelle Einrichtung (Referenz / externer Broker)

### 1. Mosquitto herunterladen und installieren

1. [https://mosquitto.org/download](https://mosquitto.org/download) öffnen und die
   **Windows-x64-Installer-Version** herunterladen (z. B.
   `mosquitto-2.0.x-install-windows-x64.exe`).
2. Installation ausführen (Komponente „Service" mit installieren).

### 2. mosquitto.conf anlegen

Im Installationsordner (`C:\Program Files\mosquitto`) die Datei `mosquitto.conf` mit
folgendem Inhalt anlegen/ergänzen:

```conf
allow_anonymous false
password_file C:\ProgramData\mosquitto\pwfile.txt
listener 1883
```

> ⚠️ **Wichtig – keine BOM speichern!** Wenn du die Datei mit Windows-Notepad als „UTF-8"
> speicherst, fügt Notepad ein **BOM** ein. mosquitto liest dann die erste Zeile als
> `\uFEFFallow_anonymous` und meldet
> `Error: Unknown configuration variable` → der Broker startet nicht.
> Speichere die Datei als **„UTF-8 ohne BOM"** oder **ANSI** (z. B. mit Notepad++ oder
> VS Code).

> ⚠️ Der Pfad zur `password_file` sollte **keine Leerzeichen** enthalten (also nicht
> `C:\Program Files\...`).

### 3. MQTT-Benutzer anlegen

Eingabeaufforderung (CMD) **als Administrator**:

```cmd
mkdir C:\ProgramData\mosquitto
cd "C:\Program Files\mosquitto"
mosquitto_passwd -c C:\ProgramData\mosquitto\pwfile.txt deinBenutzername
```

Passwort zweimal eingeben.

> ⚠️ **Berechtigung für den Dienst!** `mosquitto_passwd` legt die Datei nur mit den Rechten
> deines Benutzers an. Der Broker läuft aber als Dienst unter dem Konto **LocalSystem** und
> kann die Datei sonst **nicht lesen** (`Error: Unable to open pwfile`) → der Broker startet
> nicht. Gib dem System-Konto Leserecht:
> ```cmd
> icacls "C:\ProgramData\mosquitto\pwfile.txt" /grant *S-1-5-18:R
> ```
> (`*S-1-5-18` ist die sprachunabhängige Kennung für LocalSystem/SYSTEM.)

### 4. Broker als Dienst starten (zuverlässig via NSSM)

> ⚠️ Der **native** mosquitto-Dienst (`mosquitto.exe run`) lädt die `mosquitto.conf` unter
> Windows **nicht zuverlässig** (Arbeitsverzeichnis `System32`): Der Dienst „läuft", aber
> lauscht **nicht** auf 1883. Am zuverlässigsten läuft mosquitto als Dienst über **NSSM**
> (liegt in Alamos2Fireplan unter `tools\nssm.exe`).

Admin-CMD (Pfad zu `nssm.exe` ggf. anpassen):

```cmd
sc stop mosquitto
sc delete mosquitto
"C:\Alamos2Fireplan\tools\nssm.exe" install mosquitto "C:\Program Files\mosquitto\mosquitto.exe" -c mosquitto.conf
"C:\Alamos2Fireplan\tools\nssm.exe" set mosquitto AppDirectory "C:\Program Files\mosquitto"
"C:\Alamos2Fireplan\tools\nssm.exe" set mosquitto Start SERVICE_AUTO_START
net start mosquitto
```

Prüfen, ob der Broker lauscht:

```cmd
netstat -ano | findstr :1883
```
→ Es sollte `0.0.0.0:1883 ... ABHÖREN` erscheinen.

---

## Fehlersuche

Wenn der Broker nicht startet, zeigt der Vordergrundstart die **genaue** Ursache:

```cmd
net stop mosquitto
cd "C:\Program Files\mosquitto"
mosquitto -c mosquitto.conf -v
```

Typische Meldungen:

| Meldung | Ursache / Lösung |
| --- | --- |
| `Unknown configuration variable "?allow_anonymous"` | BOM in `mosquitto.conf` → ohne BOM speichern (siehe oben) |
| `Error: Unable to open pwfile ...` | Datei fehlt **oder** Dienst-Konto (SYSTEM) hat kein Leserecht → `icacls ... /grant *S-1-5-18:R` |
| `Error: Address already in use` | Port 1883 doppelt belegt → `netstat -ano \| findstr :1883` |
| Dienst „läuft", aber `netstat` zeigt nichts auf 1883 | Config wird nicht geladen → NSSM-Methode oben verwenden |

Bei laufendem NSSM-Dienst lässt sich die Broker-Ausgabe in ein Log umlenken:

```cmd
"C:\Alamos2Fireplan\tools\nssm.exe" set mosquitto AppParameters "-c mosquitto.conf -v"
"C:\Alamos2Fireplan\tools\nssm.exe" set mosquitto AppStdout C:\ProgramData\mosquitto\broker.log
"C:\Alamos2Fireplan\tools\nssm.exe" set mosquitto AppStderr C:\ProgramData\mosquitto\broker.log
"C:\Alamos2Fireplan\tools\nssm.exe" restart mosquitto
type C:\ProgramData\mosquitto\broker.log
```

---

## Test & Netzwerk

* Verbindung testen mit **MQTT Explorer** oder `mosquitto_sub`/`mosquitto_pub`
  (Benutzer/Passwort angeben).
* Läuft **Alamos auf einem anderen Rechner**, muss **Port 1883** in der Windows-Firewall
  freigegeben sein (das automatische Setup fragt das ab):
  ```powershell
  New-NetFirewallRule -DisplayName "Mosquitto MQTT 1883" -Direction Inbound -Protocol TCP -LocalPort 1883 -Action Allow
  ```
* MQTT Explorer im Dauerbetrieb wieder schließen – als GUI-Tool belastet es den Rechner
  unnötig.
