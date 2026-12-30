# SS-Alpha

[SS-Alpha](https://github.com/CountParadox/SS-Alpha) is a wired audio receiver: an
ESP32-S3-WROOM-1U-N8R8 with a W5500 Ethernet port and a PCM5102A line-level output.

| Function | GPIO |
| --- | :-: |
| I2S BCK | 18 |
| I2S WS (LRCK) | 16 |
| I2S DO | 17 |
| W5500 CLK | 12 |
| W5500 MOSI | 11 |
| W5500 MISO | 13 |
| W5500 CS | 10 |
| W5500 INT | 9 |
| W5500 RST | 14 |
| WS2812 status LED | 38 |

Current boards have no WS2812 fitted. GPIO38 is header J5 pin 2, so one can be wired there.

## Building

```bash
idf.py -DIDF_TARGET=esp32s3 \
  -DSDKCONFIG_DEFAULTS="config/sdkconfig.defaults;config/sdkconfig.defaults.ss-alpha" build
```

With PlatformIO, use `pio run -e ss-alpha` and upload both `upload` and `uploadfs`.
