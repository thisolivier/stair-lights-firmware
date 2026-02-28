# Host-Side Tests

Unity-based tests that compile and run on the host machine (no ESP32 required).

## How It Works

- CMake fetches Unity v2.5.2 via `FetchContent`
- `-DUNIT_TEST` is defined, which activates stub implementations in the source files (bypassing ESP-IDF WiFi, sockets, FreeRTOS, etc.)
- Tests exercise init/validation logic, data structures, and protocol packing

## Running

```bash
cmake -S firmware/test -B firmware/test/build && cmake --build firmware/test/build
./firmware/test/build/test_udp_comms
./firmware/test/build/test_protocol
```

## Test Suites

| Binary | Tests | Covers |
|---|---|---|
| `test_udp_comms` | 9 | Config validation, null checks, init storage |
| `test_protocol` | 7 | Config handler stub, telemetry packer stub, sensor/lighting accessors |
