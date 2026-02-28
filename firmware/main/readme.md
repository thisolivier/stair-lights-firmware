# Main Application

Application entry point and domain modules for the stair lights firmware.

## Modules

| File | Purpose | Status |
|---|---|---|
| `main.c` | Entry point — initializes NVS, wires udp_comms callbacks, starts all subsystems | Working |
| `app_config.h` | All compile-time constants (GPIO pins, network, tuning) | Working (placeholder pin values) |
| `protocol.c/h` | Config parse callback + telemetry pack callback for udp_comms | Stub — Phase 2 |
| `sensor.c/h` | CD4067 mux + ADC oneshot reading, 200Hz FreeRTOS scan task, rolling peak buffer | Stub — Phase 2 |
| `lighting.c/h` | PCA9685 I2C driver, FreeRTOS push task for LED brightness | Stub — Phase 2 |

## Data Flow

```
Piezo sensors -> CD4067 mux -> ADC (sensor) -> telemetry packer (protocol) -> UDP TX (udp_comms)
UDP RX (udp_comms) -> config parser (protocol) -> lighting/sensor adjustments
```

## Phase 2 API Notes

- ADC: Use `esp_adc/adc_oneshot.h` — not the legacy `driver/adc.h`
- I2C: Use `driver/i2c_master.h` with `i2c_new_master_bus()` — not the legacy `driver/i2c.h`
- GPIO: Use `gpio_config()` for bulk setup, `gpio_set_level()` for mux selection
