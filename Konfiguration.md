## ⚙️ Konfiguration von Alamos, Fireplan & Feuersoftware

### 🔸 Alamos

> Zwei Einheiten erforderlich: **Alarmeinheit** & **Statuseinheit**

#### 1. Alarmeinheit
 → **JSON-Plugin**
   - Modul: *JSON in Alarmtext schreiben*
   - Version: `v2`
   - Zusätzliche Parameter:
   - `alarmState`
   - `city_abbr`
   - `COBRA_DEVICE_alerted_codes`
   - `COBRA_DEVICE_alerted`
   - `COBRA_DEVICE_alerted_semicolon`
   - `COBRA_keyword_diagnosis`
   - `COBRA_comment`
   
   →→ **MQTT-Plugin**
          - Broker, Username, Passwort gemäß deiner Mosquitto-Konfiguration
          - Topic muss mit `MQTT_TOPIC` in Alamos2Fireplan übereinstimmen

#### 2. Statuseinheit
→ **JSON-Plugin**
  - Modul: *JSON in Alarmtext schreiben*
  - Version: `v2`

  →→ **MQTT-Plugin**
        - Gleich wie oben

---

### 🔸 Fireplan

- RICs müssen exakt mit den RICs aus der **ISE-Zuordnung** übereinstimmen  
➤ *Führende Nullen beachten*  
➤ Es werden nur **A-SubRICs** übergeben

- Fahrzeuge benötigen eine exakte FMS-Kennung, z. B.:  
`FL-BAS 1/10`  
➤ Ggf. alte Fahrzeuge ausblenden und neu anlegen

---

### 🔸 Feuersoftware

- Die FMS-Kennung muss **bereinigt** übergeben werden (da per URL übergeben):  
➤ z. B.: `FLBAS110`
