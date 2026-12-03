# SolarFlow BLE V3.0.0-dev.1

## Deutsch

Entwicklungsstand für zwei SolarFlow-Geräte auf einem ESP32-S3 mit ESPHome 2026.8.2. Slot 2 startet auf Off. Nach der WLAN-Einrichtung auf der ESPHome-Geräteseite in Home Assistant den Bluetooth-Modus des gewünschten Slots auf Scan stellen. Die fünf gemeinsamen Ergebnisse ansehen und über die Scan-Auswahl desselben Slots zuordnen. Eine gespeicherte MAC bleibt auch im Modus Off für ihren Slot reserviert. Beim erneuten Scan eines belegten Slots wird dessen bisherige Verbindung getrennt.

Die Zweigerätefassung benötigt einen Hardwaretest. Zuerst V2.0 per OTA aktualisieren und die vorhandenen HA-Entitäten, gespeicherte MAC und Node-RED-Messwerte prüfen. Danach Slot 2 einrichten, beide Sollwerte und Rückmeldungen getrennt prüfen und Slot 2 während der Regelung trennen und zurückbringen. Bei Scan, Reconnect, WLAN-Ausfall und Neustart Messlücken, Stellzeiten sowie freien internen Heap und größten freien Block vergleichen. Slot 3 ist für die nächste Ausbaustufe vorgesehen.

## English

Development firmware for two SolarFlow units on one ESP32-S3 using ESPHome 2026.8.2. Slot 2 defaults to Off. After Wi-Fi setup, open the ESPHome device in Home Assistant, set the desired slot to Scan, inspect the five shared results and select a result on that slot. Each saved MAC stays reserved while its slot is Off. Scanning on an occupied slot releases its current connection.

Hardware validation is pending. Start with an OTA upgrade from V2.0 and verify existing entities, the stored MAC and Node-RED telemetry. Then configure slot 2, verify independent setpoints and readback, disconnect the second unit during operation and bring it back. Compare telemetry gaps, command latency, free internal heap and largest free block during scanning, reconnect, Wi-Fi loss and reboot. Slot 3 is planned after two-unit validation.
