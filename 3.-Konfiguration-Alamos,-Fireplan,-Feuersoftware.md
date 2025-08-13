# Konfiguration von Alamos, Fireplan & Feuersoftware

## Alamos

Zwei Einheiten erforderlich: **Alarmeinheit** und **Statuseinheit**

### 1. Alarmeinheit
Die Alarmeinheit wird in der Regel automatisch angelegt. Unter "Einheiten" --> "AE - ILS Waldshut" --> "Bearbeiten" kann der Alarmablauf eingestellt werden.

**1. JSON-Plugin**

* Modus: *JSON in Alarmtext schreiben*
* Version: `v2`
* Zusätzliche Parameter:

  * `alarmState`
  * `city_abbr`
  * `COBRA_DEVICE_alerted_codes`
  * `COBRA_DEVICE_alerted`
  * `COBRA_DEVICE_alerted_semicolon`
  * `COBRA_keyword_diagnosis`
  * `COBRA_comment`
  * `COBRA_LOCATION_property`


**1. MQTT-Plugin** (Achtung! Muss unter JSON-Plugin eine Stufe nach rechts eingerückt sein)

* Broker, Username, Passwort gemäß deiner Mosquitto-Konfiguration
* Broker mit tcp:// und Port angeben: z.B. tcp://127.0.0.1:1883
* Topic muss mit `MQTT_TOPIC` in Alamos2Fireplan übereinstimmen (z.B. Alarm_Topic)

### 2. Statuseinheit

Die Statuseinheit muss im Alamos zunächst angelegt werden. Diese Einheit ist für die Statusauswertung der Fahrzeuge zuständig.
Angelegt werden kann dies unter "Administration" --> "Organisationen" --> Admin auswählen --> "Einheiten" --> neue Statuseinheit

Anschließend kann unter "Einheiten" der Alarmablauf für den Fahrzeugstatus definiert werden.


**MQTT-Plugin**

* Gleiche Konfiguration wie bei der Alarmeinheit
Lediglich das Topic ist hier z.b. "status" --> muss mit den Einstellungen in Alamos2Fireplan übereinstimmen.

## Fireplan

### Alarmierung

* RICs müssen exakt mit den RICs aus der **ISE-Zuordnung** übereinstimmen
* Führende Nullen beachten
* Es werden nur **A-SubRICs** übergeben

### Fahrzeugstatus

* Fahrzeuge benötigen eine exakte FMS-Kennung nach folgendem Format:

  * `FL-BAS 1/10`
* Ggf. alte Fahrzeuge ausblenden und neu anlegen

## Feuersoftware

### Alarmierung

* Es werden alle RICs übergeben (siehe ISE-Zuordnung in Alamos2Fireplan)
* Die dynamische AAO muss auf die RICs angepasst werden

### Fahrzeugstatus

* Die FMS-Kennung muss **bereinigt** übergeben werden (da per URL gesendet)
* In der Feuersoftware müssen Fahrzeuge entsprechend folgendem Format angepasst sein, z. B.:

  * `FL-BAS110`
