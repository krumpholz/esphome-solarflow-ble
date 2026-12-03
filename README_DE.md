# ESPHome SolarFlow BLE Controller – V3.0

Inoffizieller ESPHome-BLE-Controller für Zendure-SolarFlow-Geräte mit `ZenHA...`-Bluetooth-Namen.

Die primäre Projektdokumentation ist [README.md](README.md). Diese Datei fasst Installation und Bedienung auf Deutsch zusammen.

> Dieses Projekt ist nicht mit Zendure verbunden und wird weder von Zendure gesponsert noch unterstützt.

## Unterstützung

Wenn dir dieses Projekt hilft, kannst du die Pflege und Weiterentwicklung unterstützen:

[![Support on Ko-fi](https://img.shields.io/badge/Support-Ko--fi-ff5f5f?logo=ko-fi&logoColor=white)](https://ko-fi.com/krumpholzopensource)

Deine Unterstützung hilft dabei, das Projekt zu pflegen, zu testen, zu dokumentieren und frei verfügbar zu halten.

## Zwei Geräte einrichten

Ein ESP32-S3 steuert bis zu zwei SolarFlow-Geräte unabhängig voneinander. Der zweite Platz startet auf **Off**. Stelle in Home Assistant **SolarFlow 2 Bluetooth Mode** auf **Scan**, prüfe die fünf gemeinsamen Treffer und wähle das zweite Gerät unter **SolarFlow 2 BLE Scan Selection**. Sobald **SolarFlow 2 BLE Control Ready** eingeschaltet ist, kannst du Sollwerte senden. Jeder Platz speichert seine eigene Adresse. **Off** gibt das jeweilige Gerät für die App frei. Trenne die App und wähle **On**, um die gespeicherte Verbindung wiederherzustellen. Ein Scan auf einem belegten Platz trennt dessen Verbindung.

Behalte beim OTA-Update den bisherigen ESPHome-Knotennamen und API-Schlüssel bei. Gerät 1 behält die Entitätsnamen aus V2.0. Prüfe bei Node-RED die tatsächlichen IDs in Home Assistant, besonders wenn deine bisherigen IDs deutsche Namen enthalten.

Die getestete V3.0 sendet **keine `deviceId`** mehr. Das Zielgerät wird bereits durch die ausgewählte BLE/GATT-Verbindung bestimmt. `getAll` und alle Schreibbefehle arbeiten in dieser Releasefassung ohne gerätespezifische ID.

## Installation

1. `solarflow_ble_controller.yaml` nach ESPHome kopieren.
2. `secrets.example.yaml` als `secrets.yaml` kopieren.
3. Eigene Werte für `api_encryption_key` und `wifi_setup_password` eintragen.
4. ESP32-S3 kompilieren und flashen.
5. Mit **SolarFlow Wi-Fi Setup** verbinden und im Captive Portal das Ziel-WLAN einrichten.
6. Gerät in Home Assistant hinzufügen.
7. **SolarFlow Bluetooth Mode** auf **Scan** stellen.
8. Einen Eintrag aus **SolarFlow BLE Scan Selection** auswählen.
9. Warten, bis **SolarFlow BLE Control Ready** auf EIN steht.

Die ausgewählte BLE-MAC und der Address Type werden dauerhaft gespeichert.

## BLE-Betriebsarten

| Modus | Funktion |
|---|---|
| Off | Auto-Connect für diesen Platz aus, SolarFlow-Verbindung getrennt, Ready-Status zurückgesetzt. |
| Scan | Sucht nach Geräten, deren BLE-Name mit `ZenHA` beginnt. |
| On | Verbindet sich mit der gespeicherten Auswahl. |

Vor der Übergabe an eine App oder einen zweiten ESP-Controller zuerst **Off** wählen.

## LED

| Zustand | Farbe | Verhalten |
|---|---|---|
| Start | Blau | dauerhaft |
| WLAN nicht verbunden | Gelb | langsam pulsierend |
| WLAN verbunden | Grün-Blau | 5 s dauerhaft |
| BLE Off | Rot | dauerhaft |
| BLE Scan | Blau | langsam pulsierend |
| BLE On, Verbindung/Handshake | Grün | langsam pulsierend |
| BLE Steuerung bereit | Grün | dauerhaft |
| Fehler/BLE-Recovery | Rot | schnell pulsierend |

## Wichtige Leistungszuordnung

Die Protokollnamen sind absichtlich nicht direkt als physikalische Richtung übernommen:

- `packInputPower` → **SolarFlow Output Pack Power**
- `outputPackPower` → **SolarFlow Pack Input Power**
- Batterieleistung = `outputPackPower - packInputPower`

Damit gilt: **positiv = Laden**, **negativ = Entladen**.

## Hardware

Getestetes Profil: ESP32-S3 DevKitC-1 kompatibel, 16 MB Flash, ESP-IDF, WS2812 auf GPIO48, PSRAM aus. Bei anderen Board-Revisionen kann die RGB-LED auf einem anderen GPIO liegen.

## OTA

Die getestete V3.0 verwendet ESPHome-OTA ohne Passwort. Ein OTA-Passwort kann optional nach der Anleitung im englischen README ergänzt werden.

Weitere Details stehen in `docs/`.
