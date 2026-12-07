# Geekworm X728 UPS for Home Assistant

A Home Assistant custom integration for the **Geekworm X728** UPS HAT for the Raspberry Pi.
It reads the battery fuel gauge over I²C, detects mains power loss on GPIO 6, controls battery
charging on GPIO 16 and can shut the host down safely when the battery runs low. It also ships a ready-made
dashboard card.

It was developed for a Raspberry Pi 4 running Home Assistant OS.

> **Based on [soukal24/ha_suptronics_ups_x120x](https://github.com/soukal24/ha_suptronics_ups_x120x).**
> This is an adaptation of that integration for the Geekworm X728, whose hardware is closely related
> to the Suptronics X120x. All credit for the original integration goes to soukal24; see
> [Credits](#credits). This project is not affiliated with Geekworm or Suptronics.

## Features

- Battery level (%) and battery voltage from the MAX17040-family fuel gauge (I²C `0x36`)
- Instant mains power-loss detection via GPIO edge events, not just polling
- Overall UPS status: online, charging, on battery, low battery, shutting down
- Runtime estimate, time on battery, outage counter, last power loss and restore times
- Charge control with a configurable charge window (e.g. keep the pack between 95 % and 100 %)
- Automatic, safe host shutdown below a battery level and/or after a time on battery,
  with a confirmation delay and a grace period after startup
- Set up from the UI (config flow), with options for poll interval and low-battery threshold
- A dashboard card that is registered automatically
- Diagnostics download for troubleshooting

## Hardware requirements

| | |
|---|---|
| UPS | Geekworm X728 (V2.x) |
| Host | Raspberry Pi with the 40-pin header (developed on a Pi 4) |
| OS | Home Assistant OS (other installation types should work if I²C and `/dev/gpiochip*` are available to Home Assistant) |

**Jumpers on the X728:**

- **PLD** must be inserted for power-loss detection on GPIO 6.
- **CHG Ctrl** must be **open** for software charge control on GPIO 16. Charge control only exists
  on **X728 V2.5 and later**. On older boards, or with the jumper inserted, the charging switch
  has no effect and the board always charges. Everything else still works.

**GPIO and I²C usage:**

| Line | Use | Level on the X728 |
|---|---|---|
| I²C bus 1, `0x36` | Fuel gauge (voltage, state of charge) | |
| GPIO 6 | Power-loss detect (input) | High = power lost, low = mains OK |
| GPIO 16 | Charge control (output) | High = charging enabled, low = charging disabled |

The integration keeps GPIO 6 and GPIO 16 open while it runs. Remove any other configuration that
uses these pins (for example `rpi_gpio` binary sensors or switches), otherwise setup fails with
*"Cannot claim GPIO lines"*.

## Installation

### 1. Enable I²C (Home Assistant OS)

Shut the Pi down and put the SD card into a computer. On the `hassos-boot` partition:

1. In `config.txt` in the root of the partition, add (or uncomment):
   ```
   dtparam=i2c_vc=on
   dtparam=i2c_arm=on
   ```
2. Create the file `CONFIG/modules/rpi-i2c.conf` containing a single line:
   ```
   i2c-dev
   ```

Put the card back and boot. The boot partition is not part of Home Assistant backups, so repeat
this after restoring onto a fresh card.

### 2. Copy the integration

Copy the folder `x728_integration` from this repository into `/config/custom_components/` on your
Home Assistant instance (for example via the *Samba share* or *File editor* add-on), so that you end
up with `/config/custom_components/x728_integration/manifest.json`. Keep the `frontend/` and
`translations/` subfolders. Then restart Home Assistant.

On the first start Home Assistant installs the Python packages `smbus2` and `gpiod`, so the host
needs internet access.

### 3. Add the integration

*Settings → Devices & services → Add integration →* **Geekworm X728**

## Entities

| Entity | Description |
|---|---|
| `sensor.ups_battery_level` | Battery level in % |
| `sensor.ups_battery_voltage` | Cell voltage in V |
| `sensor.ups_status` | online / charging / on_battery / low_battery / shutting_down |
| `sensor.ups_battery_state` | full / high / medium / low / critical |
| `sensor.ups_runtime_estimate` | Estimated minutes left on battery (after a few minutes of discharge) |
| `sensor.ups_time_on_battery` | Duration of the current outage |
| `sensor.ups_last_power_loss` / `sensor.ups_last_power_restored` | Timestamps of the last outage |
| `sensor.ups_power_outages` | Outage counter |
| `sensor.ups_shutdown_countdown` | Seconds until the automatic shutdown, while one is pending |
| `binary_sensor.ups_ac_power` | On while mains power is present |
| `binary_sensor.ups_power` | On while mains power is lost (polarity and device class configurable in the options) |
| `binary_sensor.ups_battery_charging` | On while the pack is charging (derived) |
| `binary_sensor.ups_battery_low` | On below the low-battery threshold |
| `switch.ups_charging_on_off` | Allow or block battery charging (X728 V2.5+) |
| `switch.ups_auto_shutdown` | Enable the automatic shutdown |
| `number.ups_charge_limit_min` / `number.ups_charge_limit_max` | Charge window |
| `number.ups_shutdown_below` | Shut down below this battery level |
| `number.ups_shutdown_after_minutes` | Shut down after this many minutes on battery (0 = off) |

Entity IDs are fixed and do not depend on the UI language. Check the device page for the exact IDs
on your system.

## Dashboard card

The card is registered as a dashboard resource automatically. Add it from the card picker or
manually:

```yaml
type: custom:suptronics-ups-card
variant: full        # full | compact | gauge
```

The card keeps the name of the project it comes from. If it does not show up, reload the browser
page or clear the cache.

## Automatic shutdown

When enabled, the integration calls `hassio.host_shutdown` once the battery level or the time on
battery has crossed your limit for a full minute without a break. It does nothing in the first
minutes after Home Assistant starts, so a Pi booted on a nearly empty battery can still be reached.
Use either this feature or your own shutdown automation, not both.

**Limitation:** after the Pi has halted, the X728 keeps powering it until the battery is empty.
A full power-off from the X728 needs a pulse on GPIO 26 after shutdown, which this integration does
not send.

## Troubleshooting

| Message in the log | Cause |
|---|---|
| `Cannot open I2C bus 1` | I²C is not enabled, or `i2c-dev` is not loaded (see installation step 1) |
| `No reply from the fuel gauge at 0x36` | UPS not seated correctly or I²C wiring/contact problem |
| `Cannot claim GPIO lines 6/16` | Another integration (e.g. `rpi_gpio`) or add-on uses these pins |
| Power status is inverted | PLD jumper missing, or a board revision with different logic. Please open an issue. |

*Settings → Devices & services → Geekworm X728 → ⋮ → Download diagnostics* produces a report
that helps with issues.

## Credits

- **[soukal24/ha_suptronics_ups_x120x](https://github.com/soukal24/ha_suptronics_ups_x120x)**
  (MIT): the integration this project is based on. The X728 adaptation changes the domain, the
  device information and the GPIO logic levels.
- **[mesgas/Suptronics-X120x-homeassistant](https://github.com/mesgas/Suptronics-X120x-homeassistant)**
  (MIT): used by soukal24 as a reference for the coordinator, the charge window, the shutdown
  rules, the resource registration and the dashboard card.
- Hardware details: [Geekworm X728 wiki](https://wiki.geekworm.com/X728).

See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for the full notices.

## License

[MIT](LICENSE). You may use, modify and redistribute this code, including commercially, as long as
you keep the copyright notices and the license text. The software comes without any warranty. A UPS
protects your system, so test the shutdown behaviour on your own hardware before relying on it.
