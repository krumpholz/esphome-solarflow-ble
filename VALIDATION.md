# V3.0 validation

Hardware test base: `b7ea368ee0bb3684ba1ca74182f091108861b755`. Compared with that revision, the release YAML changes only the version in the file header and internal-heap log message.

Two physical SolarFlow units reported separate SOC and battery power. Slot 2 accepted an output setpoint while slot 1 continued regulating. Slot 2 was released for app access with Off and reconnected using On without a new scan. Both units reconnected after an ESP restart.

CI checks the release configuration with ESPHome 2026.8.2 and compiles the ESP32-S3 firmware. The hardware observations cover two units. They do not establish universal device power ratings or maximum command latency.
