# 🚨 HA-Universeller-Feueralarm

Ein herstellerunabhängiges **Home Assistant Blueprint** für den Ernstfall. Reagiert zuverlässig auf Rauchmelder (z. B. Homematic IP, Zigbee, Z-Wave, MQTT), sichert vorab den aktuellen Hauszustand und führt danach parallel alle konfigurierten Sicherheitsaktionen, Benachrichtigungen und Sprachdurchsagen aus.

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fspeddy2222%2FHA-universeller-feueralarm%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fsicherheit%2Funiverseller_feueralarm.yaml)

---

## ✨ Features

- **Herstellerunabhängig:** Unterstützt `binary_sensor` mit `device_class: smoke` sowie Status-Sensoren wie `*_alarmstatus` (z. B. Homematic IP `primary_alarm`).
- **Automatische Zustandssicherung:** Erstellt vor dem Auslösen eine temporäre `scene` für Lichter, Rollläden, Schlösser und Schalter – ein optionaler `input_boolean`-Helfer verhindert
