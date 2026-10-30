# TinyWifiDongle

Documentation of the [TinyWifiDongle](https://github.com/pschatzmann/TinyWifiDongle) library: an ESP32-S2/S3 or Raspberry Pi Pico W / Pico 2 W that appears to the PC as a USB network adapter and bridges it to WiFi.

- [Examples](Examples)
- [Setup](Setup): WiFi setup in a browser (`TinyWifiDongleSetup`)
- [Configuration](Configuration)
- [Logging](Logging) (`TWD_LOGGER`: output, log levels)
- [Behaviour](Behaviour) (addresses, status line, stall watchdog)
- [Host Setup](Host-Setup) (route priority, NetworkManager, MTU, reading the counters, Wake-on-LAN)
- [Status](Status) (per platform, throughput) and [Known Issues](Known-Issues)
- [Architecture](Architecture) (classes, bridge rules, analysis of the USB stall)
