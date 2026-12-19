# System Architecture & Safety Design

## 1. Control & Telemetry Flow
```text
[ Sensors & Camera ] ---> [ ESP32-S3 Core ] <===(TLS / MQTT)===> [ Cloud Broker & Mobile App ]
                                 |
                    (Optocoupler Isolation)
                                 v
                  [ 4-Channel Relay + 3A/5A Fuse ]
                                 |
             +-------------------+-------------------+
             |                   |                   |
        [ Heater ]          [ Air Pump ]        [ Lighting ]
```

## 2. Fail-Safe & Security Layers
* **15-Second Network Watchdog:** If cloud heartbeat packets time out for more than 15 seconds, the controller reverts to local NVS schedule rules so oxygenation and heating continue uninterrupted.
* **Optical Isolation:** Optocouplers separate the 3.3V ESP32-S3 GPIO pins from high-voltage relay coils to prevent inductive flyback resets.
* **Encrypted Transport:** Telemetry and remote commands use TLS encryption with device-level PIN authentication.
