# udp_comms Component

Reusable ESP-IDF component providing WiFi STA connectivity and two-channel UDP communication.

## Architecture

- **WiFi STA** — Connects to a configured access point with automatic retry (up to 10 attempts). Uses the v5.x `esp_netif` and instance-based event handler APIs.
- **Config RX task** — Listens on a UDP port and invokes an application callback when packets arrive. Runs as a FreeRTOS task.
- **Telemetry TX task** — Periodically calls an application packer callback and sends the resulting data via UDP broadcast/unicast. Runs as a FreeRTOS task.

## Public API

| Function | Purpose |
|---|---|
| `udp_comms_init()` | Validate and store config. Does not start WiFi or tasks. |
| `udp_comms_start()` | Connect WiFi (blocking), then start RX and TX tasks. |
| `udp_comms_stop()` | Signal tasks to exit on their next loop iteration. |

## Testing

Host-side tests compile with `-DUNIT_TEST`, which activates stub implementations that skip WiFi/sockets. Run via the top-level test CMake project.
