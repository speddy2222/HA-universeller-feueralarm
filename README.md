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

## ✅ To-do: Optionale Helfer anlegen

Die Helfer sind **optional** – das Blueprint läuft auch ohne sie. Du brauchst sie nur, wenn du verhindern möchtest, dass ein zweiter Rauchmelder die Sicherung überschreibt, oder wenn du die Lautstärken deiner Sprachassistenten nach dem Alarm wiederherstellen willst.

### 1. Helfer „Feueralarm aktiv“ (`input_boolean`)
- **Wo anlegen:** *Einstellungen → Geräte & Dienste → Helfer → + Helfer erstellen → Toggle*
- **Name:** `Feueralarm aktiv`
- **Symbol (optional):** `mdi:fire-alert`
- **Zweck:** Verhindert, dass die gesicherte Szene beim Auslösen eines zweiten Melders überschrieben wird.

### 2. Helfer „Lautstärken Sprachassistenten“ (`input_text`)
- **Wo anlegen:** *Einstellungen → Geräte & Dienste → Helfer → + Helfer erstellen → Text*
- **Name:** `Lautstärken Sprachassistenten`
- **Maximale Länge:** **`255` Zeichen** (wichtig: bei vielen Lautsprechern kann JSON sonst abgeschnitten werden – alternativ per `input_text` nur wenige Player sichern oder ein eigenes Skript/Template nutzen)
- **Format:** `Text`
- **Zweck:** Speichert die ursprünglichen Lautstärken als JSON unter der jeweiligen `entity_id` (z. B. `{"media_player.wohnzimmer": 0.3}`).

### 3. Scene-ID prüfen (`scene.create`)
- Im Blueprint ist standardmäßig `vor_brandalarm_zustand` hinterlegt.
- Nur Kleinbuchstaben und Unterstriche verwenden (keine Leerzeichen oder Sonderzeichen).

### 4. Nach dem Anlegen im Blueprint verknüpfen
- Automation aus dem Blueprint erstellen/bearbeiten.
- **Helfer "Feueralarm aktiv"** → `input_boolean.feueralarm_aktiv` auswählen.
- **Helfer "Lautstärken Sprachassistenten"** → `input_text.lautstarken_sprachassistenten` auswählen.
- **Verifikation:** Beim Test-Auslösen (oder probeweisen Ausführen) prüfen, ob der `input_boolean` auf `on` springt und im `input_text` unter *Entwicklerwerkzeuge → Zustände* gültiges JSON steht.

---

## 📝 Template-Platzhalter für Nachrichten

In **Titel** und **Nachrichtentext** kannst du folgende Platzhalter verwenden:

- `{{ name }}` – Benutzerdefinierter Gerätename des auslösenden Melders
- `{{ area }}` – Zugewiesener Bereich (Raum) des auslösenden Melders

---

## 📄 Lizenz & Autor

Erstellt von [speddy2222](https://github.com/speddy2222).
