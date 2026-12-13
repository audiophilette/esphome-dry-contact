# esphome-dry-contact

A low-power, battery-operated wireless dry-contact sensor using ESPHome, Bluetooth LE (BTHome v2), and the Adafruit ESP32-C6 Feather. Designed for local Home Assistant integration without Wi-Fi, MQTT, or cloud services on the sensor.

Originally built to monitor toilet float switches, but suitable for door contacts, reed switches, microswitches, and isolated relay contacts.

## Features

- Wake from deep sleep on either contact transition.
- Restartable inactivity timer keeps the radio awake after the last transition.
- Periodic heartbeat and battery telemetry via the onboard MAX17048 fuel gauge.
- Detachable two-wire sensor connector.
- Native Home Assistant BTHome discovery.

## Hardware

| Component | Specification |
| --- | --- |
| Development board | Adafruit ESP32-C6 Feather, product 5933 |
| Battery | Compatible protected single-cell 3.7 V LiPo; prototype uses 3000 mAh |
| Pull-up | 100 kΩ resistor |
| Contact | Passive, voltage-free mechanical or isolated relay contact |
| Connector | Optional two-pin JST pigtail matching the switch |
| Enclosure | Optional PETG enclosure; keep electronics dry |

### Wiring

```text
Feather 3V ----[100 kΩ]----+---- GPIO7 (IO7)
                          |
                       dry contact
                          |
Feather GND --------------+
```

Solder one resistor lead to 3V and the other to IO7. Connect one switch wire to the same IO7 joint and the other to GND. The resistor has no polarity. With the contact open, GPIO7 is HIGH; with it closed, GPIO7 is LOW. The firmware inverts the input so a closed contact is ON. Prefer a contact that is open in its normal idle state to minimize current consumption.

Use the regulated **3V** pin, not BAT, for the pull-up. Never connect externally powered signals, mains voltage, or non-isolated outputs to this input. Disconnect USB and the battery before soldering. Insulate exposed leads and provide strain relief.

The Feather accepts a compatible battery through its JST-PH 2.0 mm connector or BAT/GND header. Verify connector polarity and charging compatibility before attaching a battery; third-party connectors may be wired differently. Do not connect two batteries simultaneously.

## Installation and testing

1. Assemble the circuit and verify the resistor with a multimeter.
2. Create a device in ESPHome Device Builder, paste the configuration, and compile it. Give each physical sensor a unique name.
3. Flash using USB-C and [ESPHome Web](https://web.esphome.io/) or the ESPHome CLI. There is no Wi-Fi or OTA configuration in this example.
4. If the device is sleeping or fails to connect, hold BOOT, tap RESET, then release BOOT to enter the bootloader.
5. Check logs for `Recovery: bus successfully recovered`, `IC version: 0x0012`, `Bluetooth ready`, and `Starting advertising directly`.
6. In Home Assistant, open Settings → Devices & services and add the discovered BTHome device. A Bluetooth adapter or proxy must be within range.
7. Verify the contact state, battery voltage, and battery percentage. Disconnect USB and repeat on battery power.
8. Test both switch directions after the board has been asleep longer than the inactivity interval. Also test rapid transitions while the board is awake, and verify timer wakeups and battery reports over several cycles.

USB Serial/JTAG disconnects during deep sleep. The browser log may need to reconnect when the board wakes. This is expected and does not by itself indicate a crash.

## Availability and sleepy devices

A sensor that sleeps for 15 minutes may be marked unavailable because Home Assistant observes its short bursts of one-second advertisements and expects further traffic. The prototype has exhibited this behavior.

BTHome v2 defines a trigger-based device flag for irregular/event-driven devices. Try changing `trigger_based: false` to `trigger_based: true` in the BTHome block. This is a proposed follow-up, not yet verified on this prototype; check that the external component still sends periodic heartbeats, both contact transitions, and battery telemetry. Check availability between wakeups as well. See the [BTHome packet format](https://bthome.io/format/).

If the integration retains the last state indefinitely, that does **not** mean the physical device is still alive. Configure separate stale-data monitoring based on actual received advertisements (or a reliably updated heartbeat entity). Do not use the binary sensor's `last_changed` alone because an unchanged contact may legitimately remain in the same state for days. A 45–60 minute stale threshold is a reasonable starting point for a 15-minute heartbeat, provided the chosen signal genuinely updates on each heartbeat.

## Development notes and troubleshooting

| Symptom | Resolution or diagnostic |
| --- | --- |
| `esp32_ble/ble.h` missing | Explicitly include `esp32_ble` in the YAML. |
| `GAPEventHandler` / invalid `override` | Use the patched external component branch; older code expects a removed BLE API. |
| Undefined references to `mbedtls_ccm_*` | Enable `CONFIG_MBEDTLS_CCM_C`. |
| GPIO7 used in multiple places | Set `allow_other_uses: true` in both definitions and use polling for the binary sensor. |
| Only closing the contact wakes the board | Disable automatic internal sleep resistors; the internal pull-down may fight the external 100 kΩ pull-up. Both directions worked after this change. |
| I²C recovery fails; SCL held LOW | Enable GPIO20 at setup priority 1200 and disable bus scanning. The previous scan wasted about 6.45 seconds per boot; the revised configuration recovered the bus immediately. |
| Crash in `esp_ble_tx_power_set` / `r_ble_txpwr_set` | Avoid publishing immediate advertisements before BLE initialization. Wait for `is_active()`, then request the fuel gauge update; leave immediate float-switch advertising disabled. |
| No advertisements before sleep | Verify boot-time fuel gauge updates and immediate battery advertising; temporarily extend the sleep timer. |
| Advertising interval rejected | The tested component requires at least 1000 ms. |
| Device unavailable between reports | See availability section above. |

The BLE readiness workaround is not a substitute for a proper readiness guard in the external component itself. A boot-time crash was observed before the guard was added; one subsequent complete advertise/sleep cycle was observed without a crash. Rapid contact changes while awake and long-duration operation still require validation. A persistent regression should be investigated rather than hidden by ever-longer delays.

## Power consumption

The prototype measured approximately 35–45 mA awake on battery power. Deep-sleep current was below the resolution of the meter in the range used; it was not measured accurately. A closed switch draws an additional nominal 33 µA through the 100 kΩ pull-up.

Illustrative estimates using a 3000 mAh battery, 40 mA awake, assumed 50 µA asleep, and 12 additional independent switch wakeups per day:

| Awake time per wake | Sleep interval | Approximate runtime |
| --- | --- | --- |
| 20 s | 15 min | 119 days |
| 10 s | 15 min | 228 days |
| 5 s | 15 min | 417 days |

Estimates use 96 scheduled wakeups per day plus 12 contact events, ignore overlaps, and exclude extra boot time, battery self-discharge, capacity loss, and extended activity windows. Actual life may be substantially shorter. The MAX17048 estimates state of charge; it is not a direct current meter. For accurate measurements use a suitable inline ammeter or low-current power profiler with USB disconnected.

## Limitations and next steps

- Confirm delivery of every contact transition, including transitions while already awake. Advertising is connectionless and does not provide delivery acknowledgement.
- Verify the trigger-based availability fix and periodic heartbeats in Home Assistant.
- Measure actual deep-sleep current and long-term battery life.
- Consider a bounded retry policy if BLE fails to initialize.
- Pin the external component to a verified commit and document the supported ESPHome versions.
- Add an enclosure and optional mounting designs.
- Broadcasts are unencrypted in this example. Do not use this prototype as the sole safety, security, or flood-protection mechanism.

## References

- [Adafruit ESP32-C6 Feather pinouts](https://learn.adafruit.com/adafruit-esp32-c6-feather/pinouts)
- [ESPHome deep sleep](https://esphome.io/components/deep_sleep/)
- [ESPHome scripts](https://esphome.io/components/script/)
- [ESPHome MAX17048](https://esphome.io/components/sensor/max17048/)
- [BTHome v2 format](https://bthome.io/format/)
- [Original BTHome external component](https://github.com/dz0ny/esphome-bthome)
- [BLE event handler compatibility patch](https://github.com/dz0ny/esphome-bthome/pull/8)
- [Patched component branch](https://github.com/johnrosshunt/esphome-bthome/tree/event-handler-fix)
- [Home Assistant BTHome integration](https://www.home-assistant.io/integrations/bthome/)

## License

No project license has been selected yet. Third-party components retain their respective licenses.
