# jk-bms-ble

ESPHome paketas JK-BMS per BLE (ESP32 → Home Assistant).

```yaml
packages:
  jk_bms:
    url: https://github.com/sys2eco-ha/jk-bms-ble
    ref: main
    files:
      - path: jk-bms-ble.yaml
```

`secrets.yaml` reikia `bms_mac` (BMS BLE MAC) ir `wifi_ssid`/`wifi_password`.
Protokolas: `JK02_32S` (senam BMS su hw < 11 → `JK02_24S`).
