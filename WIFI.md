AP -> access point (router)
<BR>
STATION -> device connected to AP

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

Example C method connection to wifi 
```c
static bool wifi_join(const char *ssid, const char *pass, int timeout_ms)
{
    initialise_wifi();
    wifi_config_t wifi_config = { 0 };
    strlcpy((char *) wifi_config.sta.ssid, ssid, sizeof(wifi_config.sta.ssid));
    if (pass) {
        strlcpy((char *) wifi_config.sta.password, pass, sizeof(wifi_config.sta.password));
    }

    ESP_ERROR_CHECK( esp_wifi_set_mode(WIFI_MODE_STA) );
    ESP_ERROR_CHECK( esp_wifi_set_config(WIFI_IF_STA, &wifi_config) );
    esp_wifi_connect();

    int bits = xEventGroupWaitBits(wifi_event_group, CONNECTED_BIT,
                                   pdFALSE, pdTRUE, timeout_ms / portTICK_PERIOD_MS);
    return (bits & CONNECTED_BIT) != 0;
}
```

SSID is the identifier of a service set (a group of wireless network devices). Normally it is broadcast in the clear by stations in beacon packets to announce the presence of a network and seen by users as a wireless network name. In other words is the name of your wifi.