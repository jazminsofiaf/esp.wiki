ESP32 can be configurated
* Scanning for access points (active & passive scanning)
* Station mode (aka STA mode or Wi-Fi client mode). ESP32 connects to an access point.
* AP mode (aka Soft-AP mode or Access Point mode). Stations connect to the ESP32.

### Scan

**WIFI_INIT_CONFIG_DEFAULT** macro to init the config to default values

```c
wifi_init_config_t cfg = WIFI_INIT_CONFIG_DEFAULT();
ESP_ERROR_CHECK(esp_wifi_init(&cfg));
```