<div align="center">

<img src="assets/readme/banner.svg" alt="Mechabot: a 4WD mecanum rover on an ESP32-S3 with compass heading hold and a built-in web controller" width="100%"/>

<br/>

<img src="https://img.shields.io/badge/MCU-ESP32--S3-D98A3D?style=for-the-badge&labelColor=0F1F33&logo=espressif&logoColor=white" alt="ESP32-S3"/>
<img src="https://img.shields.io/badge/Compass-HMC5983-D98A3D?style=for-the-badge&labelColor=0F1F33" alt="HMC5983"/>
<img src="https://img.shields.io/badge/Build-PlatformIO-D98A3D?style=for-the-badge&labelColor=0F1F33&logo=platformio&logoColor=white" alt="PlatformIO"/>
<img src="https://img.shields.io/badge/Framework-Arduino-D98A3D?style=for-the-badge&labelColor=0F1F33&logo=arduino&logoColor=white" alt="Arduino"/>
<img src="https://img.shields.io/badge/License-MIT-A9B7C9?style=for-the-badge&labelColor=0F1F33" alt="MIT licence"/>

**[Features](#-features) · [How it works](#-how-it-works) · [Hardware](#-hardware--pinout) · [Getting started](#-getting-started) · [Controls](#-driving-it) · [HTTP API](#-http-api)**

</div>

---

## ◆ What it is

Mechabot is a four-wheel mecanum rover built on an **ESP32-S3**. The board runs its own Wi-Fi hotspot and serves a touch controller page, so a phone is all you need to drive it. An **HMC5983** compass feeds a 50 Hz heading loop that keeps the rover pointing the same way while it strafes, and the rover can also turn by an exact number of degrees and stop on target.

## ✦ Features

| | |
| :-- | :-- |
| **Omni-directional drive** | Mecanum X kinematics mix forward, sideways and rotation into four wheel speeds, so it can drive, strafe, move diagonally and spin on the spot. |
| **Compass heading hold** | While translating with no rotation input, a P-controller (Kp 0.02, output limited to ±0.5) corrects drift towards the locked heading. Any manual rotation re-locks the heading. |
| **Precise turns** | `/turn_angle` rotates by a relative angle and stops within ±2°, slowing down as it gets close. |
| **Compass calibration** | An 8-second spin records the magnetometer's min/max and applies hard-iron offsets. |
| **Self-hosted controller** | The ESP32-S3 opens the `4WD-Car` access point and serves the web app from `ESPAsyncWebServer`. No bridge, router or app install needed. |
| **Twin-joystick web app** | Left stick translates, right stick rotates, with a live compass HUD, power slider and emergency stop. |

## ⚙ How it works

```mermaid
flowchart LR
    Phone["📱 Phone browser<br/>http://192.168.4.1"] -- "/vector, checked every 50 ms<br/>and sent when the sticks change" --> Web
    Phone -. "/heading poll every 150 ms" .-> Web
    subgraph ESP["ESP32-S3 firmware"]
        Web["ESPAsyncWebServer"] --> State["Drive state<br/>vector · turn · calibrate"]
        State --> Loop["50 Hz control loop<br/>heading P-control"]
        Compass["HMC5983 over I²C"] --> Loop
        Loop --> Mix["Mecanum mixer<br/>+ normalise"]
    end
    Mix -- "PWM 1 kHz, 8-bit" --> Drivers["2× L298N"] --> Wheels["FL · FR · RL · RR"]
```

<details>
<summary><b>Mecanum mixing used in the firmware</b></summary>

```text
FL = vy + vx + wz        FR = vy − vx − wz
RL = vy − vx + wz        RR = vy + vx − wz
```

The four values are scaled down together if any exceeds 1, then multiplied by the speed setting (PWM duty, 0 to 255).
Seen from above, the rollers should form an **X** pattern.

</details>

## ⌁ Hardware & pinout

| Part | Notes |
| :-- | :-- |
| ESP32-S3 DevKitC-1 | `esp32-s3-devkitc-1`, Arduino framework |
| 2× L298N motor driver | One per side, each driving two motors |
| 4× DC motor with mecanum wheel | Rollers in an X pattern |
| HMC5983 compass | I²C on SDA `GPIO 1`, SCL `GPIO 2` |

<details>
<summary><b>Motor pins (LEDC PWM, 1 kHz, 8-bit)</b></summary>

| Motor | IN A | IN B | EN (PWM) | LEDC channel | Driver |
| :-- | :-- | :-- | :-- | :-- | :-- |
| Front-left (FL) | `GPIO 4` | `GPIO 5` | `GPIO 15` | 0 | L298N #1 (left) |
| Rear-left (RL) | `GPIO 7` | `GPIO 6` | `GPIO 16` | 1 | L298N #1 (left) |
| Front-right (FR) | `GPIO 17` | `GPIO 18` | `GPIO 10` | 2 | L298N #2 (right) |
| Rear-right (RR) | `GPIO 8` | `GPIO 9` | `GPIO 11` | 3 | L298N #2 (right) |

</details>

## ▶ Getting started

1. Open the folder in VS Code with the **PlatformIO** extension.
2. Connect the ESP32-S3 and flash it:
   ```bash
   pio run -t upload
   pio device monitor -b 115200   # optional: see the AP and IP printout
   ```
3. Join the **`4WD-Car`** Wi-Fi network from your phone or laptop (it has no password).
4. Open **http://192.168.4.1** in the browser.
5. Tap **Calibrate Compass** once and let the rover spin for about 8 seconds before relying on heading hold.

Libraries (fetched by PlatformIO): `AsyncTCP`, `ESPAsyncWebServer`, `Adafruit Unified Sensor`, `Adafruit HMC5883 Unified`.

## 🕹 Driving it

| Control | What it does |
| :-- | :-- |
| **Translate** stick (left) | Forward, back, sideways and diagonal movement |
| **Rotation** stick (right) | Spin left or right |
| **Compass HUD** | Live heading and mode, with a *NOT CALIBRATED* badge until calibration runs |
| **PA-Lock** | Turns compass heading hold on or off |
| **Cruise** | Keeps the last translation running after you let go of the left stick |
| **Calibrate Compass** | Starts the 8-second calibration spin |
| **Reactor Output** | Speed limit slider, PWM 80 to 255 |
| **E-STOP** | Stops all motors immediately |

## ⇄ HTTP API

All endpoints are `GET` on `http://192.168.4.1` and return JSON.

| Endpoint | Parameters | Purpose |
| :-- | :-- | :-- |
| `/` | | Serves the controller page |
| `/vector` | `vx`, `vy`, `wz` (−1 to 1), `speed` (0 to 255) | Sets the motion vector |
| `/stop` | | Stops and re-locks the current heading |
| `/turn_angle` | `angle` (degrees, + or −) | Precise relative turn (no button for it in the current UI) |
| `/compass_toggle` | | Toggles compass heading hold |
| `/heading` | | `{heading, compass, calibrated, mode}` where mode is `idle`, `driving`, `turning` or `calibrating` |
| `/calibrate` | | Starts the 8-second hard-iron calibration |

```bash
curl "http://192.168.4.1/vector?vx=0.5&vy=0&wz=0&speed=180"   # strafe right
curl "http://192.168.4.1/turn_angle?angle=90"                   # turn 90° and stop
curl "http://192.168.4.1/stop"
```

## ▣ Project layout

```text
src/main.cpp            Wi-Fi AP, HTTP routes, 50 Hz control loop, calibration
include/motor_control.h Pin map, LEDC PWM setup, mecanum mixer
include/compass.h       HMC5983 reading, heading and hard-iron offsets
include/web_ui.h        The controller page (HTML, CSS and JS in PROGMEM)
include/ultrasonic.h    HC-SR04 helper (TRIG 12, ECHO 13), not used by main.cpp yet
bridge/                 Older Flask + HC-05 Bluetooth bridge for a 2WD Arduino Uno car
platformio.ini          ESP32-S3 build environment
```

<details>
<summary><b>About <code>bridge/</code></b></summary>

The `bridge/` folder is from an earlier 2WD version of the car that used an Arduino Uno with an HC-05 Bluetooth module. `server.py` runs on a laptop or Raspberry Pi, opens the HC-05 serial port and serves a web controller on port 5000. It needs `flask` and `pyserial` (see `bridge/requirements.txt`). The ESP32-S3 firmware above does not need it.

</details>

## License

MIT, see [LICENSE](LICENSE).

<div align="center">
<br/>
<a href="https://github.com/pxn-ai"><img src="assets/readme/footer.svg" alt="More projects by Pasan at pxn-ai.github.io and github.com/pxn-ai" width="100%"/></a>
</div>
