# ESP32-S3 Super Mini with SH1106 OLED

Board configuration for an ESP32-S3 Super Mini module with 4 MB flash and
2 MB quad-SPI PSRAM, a 1.3-inch 128x64 SH1106 I2C OLED, an INMP441 microphone,
and a MAX98357A I2S amplifier.

| Function | GPIO |
| --- | --- |
| OLED SDA / SCL | 7 / 8 |
| INMP441 WS / SCK / SD | 4 / 5 / 6 |
| MAX98357A DIN / BCLK / LRC | 1 / 2 / 3 |
| BOOT button | 0 |

Build with:

```bash
python scripts/build.py main/boards/esp32-s3-super-mini --language en-US
```

The board configuration uses the 4 MB partition table and enables quad-mode
PSRAM. The module's PSRAM capacity is determined by the installed hardware.
