# Smart Glasses for Visually Impaired People (ESP32-CAM + Raspberry Pi Edge AI)

![ESP32](https://img.shields.io/badge/ESP32--CAM-E7352C?style=flat&logo=espressif&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-A22846?style=flat&logo=raspberrypi&logoColor=white)
![TensorFlow Lite](https://img.shields.io/badge/TensorFlow%20Lite-FF6F00?style=flat&logo=tensorflow&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![MQTT](https://img.shields.io/badge/MQTT-660066?style=flat&logo=mqtt&logoColor=white)
![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue?style=flat)

Assistive smart glasses that help visually impaired people sense their surroundings. A camera and an ultrasonic sensor on the glasses (ESP32-CAM) stream images and obstacle alerts over Wi-Fi to a **Raspberry Pi**. The Pi runs **on-device object detection with TensorFlow Lite** and **speaks the detected objects aloud**. A separate emergency function sends the user's **GPS location by SMS** through a GSM module.

## Features

**On the glasses (ESP32-CAM)**
- OV2640 camera streamed as MJPEG over HTTP (`/` stream, `/jpg` single frame), SVGA resolution
- HC-SR04 ultrasonic distance sensing; publishes a `CLOSE` alert over MQTT when an obstacle is within **30 cm**
- Finds the Raspberry Pi on the network by mDNS and connects to its MQTT broker (port 1883)

**On the Raspberry Pi**
- Real-time object detection with **EfficientDet-Lite0** (TensorFlow Lite; Coral Edge TPU model included)
- Reads frames directly from the ESP32-CAM stream
- **Voice output:** counts the detected objects and reads them aloud with Google Text-to-Speech when the user presses a button
- **Emergency SMS:** reads the location from a GPS module (NMEA) and sends it by SMS via a GSM modem when the motion sensor triggers
- MQTT subscriber for alerts from the glasses
- Optional Tkinter GUI and a TCP communication helper

## System architecture

```
┌──────── Glasses: ESP32-CAM ────────┐          ┌────────── Raspberry Pi ──────────┐
│ OV2640 camera ── MJPEG over HTTP ──┼─ Wi-Fi ─►│ TFLite EfficientDet object       │
│ HC-SR04 ── distance ≤ 30 cm ───────┼─ MQTT ──►│ detection ─► gTTS speech (button)│
└────────────────────────────────────┘          │ GPS (UART) + GSM (UART) ─► SMS   │
                                                └──────────────────────────────────┘
```

## Hardware

| Component | Connection |
|---|---|
| ESP32-CAM (M5Stack PSRAM camera pin-out) with OV2640 | `camera_pins.h` |
| HC-SR04 ultrasonic sensor | TRIG → GPIO 13, ECHO → GPIO 4 |
| Raspberry Pi with Raspberry Pi OS | |
| GPS module (NMEA, 9600 baud) | `/dev/ttyAMA1` |
| GSM modem (AT commands, 9600 baud) | `/dev/ttyS0` |
| PIR motion sensor | Pi GPIO 27 |
| Push button | Pi GPIO 22 |
| LED | Pi GPIO 4 |
| Speaker / earphone | Pi audio output |

## Getting started

### 1. ESP32-CAM firmware

1. Install the [Arduino IDE](https://www.arduino.cc/en/software), the **ESP32 board package** and the **PubSubClient** library.
2. Open `Blind People Smart Glasses/Blind People Smart Glasses.ino`.
3. Enter your Wi-Fi network in `wifikeys.h`.
4. Select an ESP32 board with PSRAM, then upload.

> The sketch includes `battery.h` and `led.h`, which are not in this repository yet. Remove those includes and the `bat_init()` call, or add the files, before compiling.

### 2. Raspberry Pi

```bash
unzip RaspberryPi_image_processing.zip
cd RaspberryPi_image_processing
sh setup.sh                     # installs the Python requirements and models
pip install gTTS paho-mqtt pynmea2 pyserial gpiozero
sudo apt install mpg321         # audio playback for gTTS
```

1. Set the ESP32-CAM stream address in `esp32tst.py`.
2. Set the emergency phone number in `utils.py` / `GSM2.py`.
3. Run the detector:

```bash
python3 detect1.py --model efficientdet_lite0.tflite
```

## Project structure

```
.
├── Blind People Smart Glasses/
│   ├── Blind People Smart Glasses.ino   # Camera stream, ultrasonic sensor, MQTT
│   ├── camera_pins.h                    # Camera pin-outs for ESP32 camera boards
│   ├── wifikeys.h                       # Wi-Fi settings
│   └── src/                             # OV2640 driver and RTSP/MJPEG streaming classes
├── RaspberryPi_image_processing.zip     # Raspberry Pi code:
│   ├── detect1.py                       #   object detection on the ESP32-CAM stream
│   ├── utils.py                         #   drawing, speech, GPS + SMS, MQTT
│   ├── GSM2.py, gps.py                  #   GSM SMS and GPS helpers
│   ├── gui.py, wifi_communicator.py     #   GUI and TCP communication
│   └── efficientdet_lite0*.tflite       #   detection models (CPU and Edge TPU)
└── LICENSE                              # GPL-3.0
```

## Troubleshooting

| Problem | What to check |
|---|---|
| Camera init fails | Board must have PSRAM; the camera model `#define` must match your board |
| Pi shows no image | The stream URL in `esp32tst.py`; both devices on the same Wi-Fi |
| No MQTT alerts | A broker (e.g. Mosquitto) running on the Pi; its mDNS name matches `serverHostname` |
| No sound | `mpg321` installed; audio output selected with `raspi-config` |
| SMS not sent | SIM credit and signal; GSM module on `/dev/ttyS0` at 9600 baud |

## Acknowledgements

The Raspberry Pi object-detection code is adapted from the [TensorFlow Lite Raspberry Pi object detection example](https://github.com/tensorflow/examples/tree/master/lite/examples/object_detection/raspberry_pi) (Apache 2.0).

## License

This project is licensed under the **GNU General Public License v3.0**. See [LICENSE](LICENSE).
