# 🚨 HA-Universeller-Feueralarm

Ein herstellerunabhängiges **Home Assistant Blueprint** für den Ernstfall. Reagiert zuverlässig auf Rauchmelder (z. B. Homematic IP, Zigbee, Z-Wave, MQTT), sichert vorab den aktuellen Hauszustand und führt danach parallel alle konfigurierten Sicherheitsaktionen, Benachrichtigungen und Sprachdurchsagen aus.

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fspeddy2222%2FHA-universeller-feueralarm%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fsicherheit%2Funiverseller_feueralarm.yaml)

---

## ✨ Features

- **Herstellerunabhängig:** Unterstützt `binary_sensor` mit `device_class: smoke` sowie Status-Sensoren wie `*_alarmstatus` (z. B. Homematic IP `primary_alarm`).
- **Automatische Zustandssicherung:** Erstellt vor dem Auslösen eine temporäre `scene` für Lichter, Rollläden, Schlösser und Schalter – ein optionaler `input_boolean`-Helfer verhindert das Überschreiben bei einem zweiten auslösenden Melder.
- **Lautstärken-Sicherung:** Speichert die ursprüngliche Lautstärke deiner Sprachassistenten / Media Player als JSON in einem optionalen `input_text`-Helfer für eine spätere Entwarnungs-Automation.
- **Parallele Sicherheitsaktionen (alle optional):**
  - Türschlösser aufschließen (nur falls `locked`)
  - Alle Rollläden & Seitenmarkisen öffnen
  - Innen- und Außenbeleuchtung auf 100 % einschalten
  - Klimaanlagen / Schalter ausschalten
  - Mähroboter zur Ladestation zurückschicken
- **Flexible Benachrichtigungen:**
  - Integrierte Telegram-Unterstützung (optional mit spezifischer Chat-ID)
  - Mehrere `notify`-Dienste gleichzeitig (Home Assistant App, WhatsApp, E-Mail etc.)
  - Freier Aktions-Slot für beliebige weitere Dienste (z. B. Signal, Pushover, Skripte)
- **Sprachdurchsagen:** Setzt die Lautstärke aller gewählten Player auf einen definierten Alarmwert und führt deine eigenen TTS-/Durchsage-Aktionen aus.

---

## 🚀 Installation

### Option 1: 1-Klick-Import (empfohlen)
Klicke einfach oben auf den blauen **„Open in Home Assistant“**-Button und bestätige den Import des Blueprints.

### Option 2: Manuell
1. Kopiere die Datei `blueprints/automation/sicherheit/universeller_feueralarm.yaml` in deinen Home-Assistant-Ordner unter:
   `/config/blueprints/automation/sicherheit/`
2. Lade unter **Entwicklerwerkzeuge → YAML** die **Automationen** neu.

---

## ⚙️ Optionale Helfer

Für die vollständige Zustandssicherung kannst du unter **Einstellungen → Geräte & Dienste → Helfer** zwei Helfer anlegen:

| Typ | Beispiel-Name | Funktion |
| :--- | :--- | :--- |
| `input_boolean` | `Feueralarm aktiv` | Verhindert, dass der Ursprungszustand bei einem zweiten Rauchmelder überschrieben wird. |
| `input_text` | `Lautstärken Sprachassistenten` | Speichert die vorherigen Lautstärken als JSON unter der jeweiligen `entity_id`. |

---

## 📝 Template-Platzhalter für Nachrichten

In **Titel** und **Nachrichtentext** kannst du folgende Platzhalter verwenden:

- `{{ name }}` – Benutzerdefinierter Gerätename des auslösenden Melders
- `{{ area }}` – Zugewiesener Bereich (Raum) des auslösenden Melders

---

## 📄 Lizenz & Autor

Erstellt von [speddy2222](https://github.com/speddy2222).
