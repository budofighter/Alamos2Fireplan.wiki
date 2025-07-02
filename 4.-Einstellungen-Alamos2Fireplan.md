# FAQ & Konfiguration

## Admin-Einstellungen

Folgende Einstellungen müssen auf der Admin-Seite durchgeführt werden:  
 [Einstellungen öffnen](http://127.0.0.1:5000/settings)

- **Initialpasswort:** `112112`
- **Admin-Passwort ändern:** Bitte ein neues Admin-Kennwort eintragen.

---

## MQTT Einstellungen

- **MQTT-Broker-Adresse:**  
  Die lokale IP-Adresse des installierten Mosquitto-Brokers (z. B. `127.0.0.1`)

- **MQTT-Port:**  
  Port des Mosquitto-Brokers (z. B. `1883`)

- **MQTT-Alarm-Topic:**  
  Das MQTT-Topic der Alarmeinheit bei Fireplan (z. B. `Alarm_Topic`)

- **MQTT-Status-Topic:**  
  Das MQTT-Topic der Statuseinheit bei Fireplan (z. B. `status`)

- **MQTT Benutzername & Passwort:**  
  Wird bei der Installation des Mosquitto-Brokers festgelegt

---

## Fireplan Einstellungen

- **Fireplan-API-Secret:**  
  Der API-Key wird in Fireplan unter *Optionen → Externer Datenzugriff* erstellt.

- **RIC Editor:**  
  Diese Einstellung muss auch für Feuersoftware ausgefüllt werden.  
  Hier muss die **ISE-Nummer** von der Leitstelle dem entsprechenden Alarm-RIC zugeordnet werden.  

  Format (eine Zuordnung pro Zeile):  

```ise1234sys00xxxxxxxxx:0123456```


> Die ISE-Nummern erhältst du von der Leitstelle. Der Wert nach dem Doppelpunkt entspricht dem **RIC bei Fireplan** oder der **AAO bei Feuersoftware**.  
> Die Daten hinter dem Doppelpunkt werden übergeben.

---

## Feuersoftware Einstellungen

- **Feuersoftware Orga-API-Token:**  
Der Orga-API-Key gilt für die gesamte Feuerwehr.  
Darüber wird der **Fahrzeugstatus** gesendet – dieser gilt **für alle Abteilungen**.

- **Abteilungs-API-Tokens:**  
Diese Tokens werden **in den jeweiligen Abteilungen** in Connect erstellt.  
Ein Alarm wird **immer an alle Abteilungen** gesendet.  
Connect prüft dann, ob es eine **dynamische AAO** gibt und ob eine Alarmierung erfolgt.

---

## Externe API

Diese Funktion ist **noch in Entwicklung**.

---
