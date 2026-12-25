# ESP32 device control with RFID and MQTT

ESP32 firmware that controls two fans and two LEDs from an MQTT broker (Adafruit IO) or a Nextion touch display. It also has drivers for an RFID reader, servos and sensors.

## Features

- Control fans and LEDs over MQTT
- Control and settings on a Nextion display
- Device states saved in flash (NVS)
- Drivers for RC522 RFID, DHT11, MQ135, a rain sensor and two servos

The DHT11, MQ135 and rain sensor tasks are commented out in `app_main`. Enable them in `main/main.c` if you need them.

## Wiring

| Part | ESP32 GPIO |
|---|---|
| Fan 1, Fan 2 | 26, 27 |
| LED 1, LED 2 | 32, 33 |
| Servo 1, Servo 2 | 2, 4 |
| DHT11 | 5 |
| Rain sensor | 18 |
| RC522 MISO, MOSI, CLK, CS, RST | 25, 23, 19, 22, 14 |
| Nextion TX, RX (UART2) | 17, 16 |

Fan and LED outputs are active low. All pins are in `main/common.h`.

## Settings

Copy the example file, then fill in your own values. `secrets.h` is ignored by Git.

```bash
cp main/secrets.example.h main/secrets.h
```

The MQTT topics are in `main/common.h`. Change the user name in them to match your account.

## Requirements

- ESP-IDF v4.x. The code uses older driver APIs.

## Build and flash

```bash
idf.py set-target esp32
idf.py build
idf.py -p PORT flash monitor
```

## License

See [LICENSE](LICENSE).
