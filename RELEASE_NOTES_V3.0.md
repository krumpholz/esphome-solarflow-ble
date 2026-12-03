# SolarFlow BLE Controller V3.0

## Deutsch

Ein ESP32-S3 steuert bis zu zwei SolarFlow-Geräte unabhängig voneinander. Der zweite Platz startet auf **Off**. Stelle in Home Assistant **SolarFlow 2 Bluetooth Mode** auf **Scan**, prüfe die fünf gemeinsamen Treffer und wähle das zweite Gerät unter **SolarFlow 2 BLE Scan Selection**. Sobald **SolarFlow 2 BLE Control Ready** eingeschaltet ist, kannst du Sollwerte senden. Jeder Platz speichert seine eigene Adresse. **Off** gibt das jeweilige Gerät für die App frei. Trenne die App und wähle **On**, um die gespeicherte Verbindung wiederherzustellen. Ein Scan auf einem belegten Platz trennt dessen Verbindung.

Behalte beim OTA-Update den bisherigen ESPHome-Knotennamen und API-Schlüssel bei. Gerät 1 behält die Entitätsnamen aus V2.0. Prüfe bei Node-RED die tatsächlichen IDs in Home Assistant, besonders wenn deine bisherigen IDs deutsche Namen enthalten.

Mit zwei Geräten geprüft: getrennte Sollwerte und Rückmeldungen, App-Übergabe am zweiten Gerät und Wiederverbindung beider Geräte nach ESP-Neustart.

## English

One ESP32-S3 can control two SolarFlow units independently. Slot 2 defaults to **Off**. In Home Assistant, set **SolarFlow 2 Bluetooth Mode** to **Scan**, inspect the five shared results and choose the second unit in **SolarFlow 2 BLE Scan Selection**. Wait for **SolarFlow 2 BLE Control Ready** before sending a setpoint. Each slot stores its own address. Select **Off** to release that unit for the app, then close the app connection and select **On** to reconnect. Scanning an occupied slot disconnects that slot.

For OTA upgrades, keep the existing ESPHome node name and API encryption key. Slot 1 retains the V2.0 entity names. Check the actual entity IDs in Home Assistant when updating Node-RED flows, especially if your previous IDs used German names.

Tested with two units: independent setpoints and telemetry, app handover on slot 2 and reconnection of both units after ESP restart.
