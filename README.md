# 🥚 Raf — ESP32 Virtual Pet

A modern Tamagotchi-style virtual pet running on an **ESP32-C3**, with an animated **OLED face**, **capacitive touch interaction**, and a **mobile-friendly web dashboard** served straight from the device over its own Wi‑Fi access point. No cloud, no backend — the ESP32 *is* the server.

<p align="center">
  <img src="1.png" width="180" alt="Idle face">
  <img src="2.png" width="180" alt="Blinking">
  <img src="3.png" width="180" alt="Affectionate">
  <img src="4.png" width="180" alt="Hearts animation">
  <img src="5.png" width="180" alt="Happy">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-ESP32--C3-blue" alt="Platform">
  <img src="https://img.shields.io/badge/framework-Arduino-00979D" alt="Framework">
  <img src="https://img.shields.io/badge/build-PlatformIO-orange" alt="PlatformIO">
  <img src="https://img.shields.io/badge/display-SSD1306%20128x64-lightgrey" alt="Display">
</p>

---

## Table of Contents

- [What it does](#what-it-does)
- [Features](#features)
- [Hardware](#hardware)
- [Wiring](#wiring)
- [Build & flash](#build--flash)
- [How to play](#how-to-play)
- [Web API reference](#web-api-reference)
- [Game mechanics](#game-mechanics)
- [Project structure](#project-structure)
- [Configuration](#configuration)
- [Notes & caveats](#notes--caveats)
- [Roadmap](#roadmap)
- [License](#license)

---

## What it does

Your pet starts life as an **egg** displayed on the OLED. To hatch it, you connect to the ESP32's Wi‑Fi network, open the dashboard in a browser, and tap the egg ten times. After hatching you give the pet a name — it's saved to EEPROM and survives reboots.

From then on, the pet is alive. Four stats — **hunger, petting, attention, cleanliness** — slowly decay over time. You keep the pet happy by:

- **Touching** the capacitive sensor (raises *petting* and *attention*)
- **Feeding** it from the web dashboard (raises *hunger*)
- **Cleaning** it from the web dashboard (raises *cleanliness*)

Each interaction triggers a matching animation on the OLED. Neglect the pet and its overall mood drops, switching the face to tired expressions.

## Features

- **Hatch sequence** — egg state, click-to-hatch, custom naming
- **OLED animations** — idle, blinking, eating, showering, petting, tired, plus randomized secondary animations
- **Self-hosted Wi‑Fi AP** — no router or internet required
- **Mobile-friendly web dashboard** — live stat bars, overall health, action buttons
- **EEPROM persistence** — stats, name, and hatched state survive power loss
- **Capacitive touch input** — physical interaction on a single GPIO
- **Time-based stat decay** — independent decay rates per stat
- **Random idle animations** — keeps the face from feeling static

## Hardware

| Component | Notes |
|---|---|
| ESP32‑C3 board | The included `platformio.ini` targets `esp32-c3-devkitm-1`. Other ESP32 boards work but require pin/board changes. |
| SSD1306 OLED, 128×64, I²C | Address `0x3C` (Adafruit default) |
| Capacitive touch pad / wire | Connected to a digital input pin |
| USB cable or 5V supply | For power and flashing |
| Jumper wires | A handful |

## Wiring

Pin assignments are defined at the top of `src/main.cpp`:

```cpp
#define SDA_PIN   21
#define SCL_PIN   10
#define TOUCH_PIN  7
```

| ESP32‑C3 pin | Connects to |
|---|---|
| `GPIO 21` (SDA) | OLED `SDA` |
| `GPIO 10` (SCL) | OLED `SCL` |
| `3V3` | OLED `VCC` |
| `GND` | OLED `GND` |
| `GPIO 7` | Touch pad / wire (digital `INPUT`) |

> The touch input uses `digitalRead` on `GPIO 7`, so it expects a module that outputs a logic level (e.g. a TTP223 capacitive touch breakout) — not the ESP32's analog `touchRead()` API. Adjust the pin defines if your board doesn't expose these pins.

## Build & flash

This project is set up as a **PlatformIO** project, so the cleanest path is the [PlatformIO IDE](https://platformio.org/) (VS Code extension) or the `pio` CLI.

```bash
# Clone
git clone https://github.com/yourusername/esp32-webpet.git
cd esp32-webpet

# Build & upload (with the ESP32-C3 connected over USB)
pio run -t upload

# Open the serial monitor (115200 baud)
pio device monitor
```

`platformio.ini` already pins the dependencies, so libraries are fetched automatically:

```ini
[env:esp32-c3-devkitm-1]
platform     = espressif32
board        = esp32-c3-devkitm-1
framework    = arduino
upload_speed = 921600
monitor_speed = 115200
build_flags =
    -DARDUINO_USB_CDC_ON_BOOT=1
    -DARDUINO_USB_MODE=1
lib_deps =
    adafruit/Adafruit Unified Sensor
    adafruit/Adafruit GFX Library
    adafruit/Adafruit SSD1306
```

<details>
<summary>Building with the Arduino IDE instead</summary>

1. Install the **ESP32 board package** via Boards Manager.
2. Install **Adafruit GFX**, **Adafruit SSD1306**, and **Adafruit Unified Sensor** via Library Manager.
3. Select board: **ESP32C3 Dev Module** (or your specific C3 variant).
4. Copy `src/main.cpp` into a new sketch (rename to `.ino`) and upload.
</details>

## How to play

1. **Power up the ESP32.** The OLED shows `LOADING`, then the egg.
2. **Connect to its Wi‑Fi.** On your phone or laptop, join the open network:
   ```
   SSID: Raf
   ```
3. **Open the dashboard:**
   ```
   http://192.168.4.1
   ```
4. **Hatch the egg** — tap it 10 times in the browser.
5. **Name your pet** when prompted. The name is saved to EEPROM.
6. **Take care of it.** Touch the sensor, feed it, clean it. Watch the bars and the face react.

The egg/hatched state is sticky — once hatched, your pet stays alive across reboots. To start over, clear EEPROM (call `clearEEPROM()` once on boot or reflash with that change).

## Web API reference

The ESP32 hosts a tiny HTTP server on port 80. All responses are UTF‑8.

| Method | Path | Purpose | Response |
|---|---|---|---|
| `GET` | `/` | Renders the egg page (pre‑hatch) or the main dashboard (post‑hatch). | `text/html` |
| `GET` | `/eggClick` | Increments the hatch counter (capped at 10). | `{"clicks": <n>}` |
| `GET` | `/saveName?name=<NAME>` | Stores the chosen name (≤ 15 chars), marks the pet as hatched, persists to EEPROM. | `OK` |
| `GET` | `/status` | Current stat values. | `{"hunger":<n>,"petting":<n>,"attention":<n>,"clean":<n>}` |
| `GET` | `/feed` | Triggers eating animation, raises *hunger* by 25 (capped at 100). | `OK` |
| `GET` | `/clean` | Triggers shower animation, raises *cleanliness* by 25. | `OK` |

The dashboard polls `/status` periodically to keep the bars in sync with the device state.

## Game mechanics

### The four stats

```cpp
struct Factors {
    unsigned int hunger;     // raised by /feed
    unsigned int petting;    // raised by touch
    unsigned int attention;  // raised by touch (smaller boost)
    unsigned int clean;      // raised by /clean
};
```

Overall mood is the **average** of all four. Below ~30 % the OLED face switches to tired/sad expressions.

### Decay rates

Every `FACTOR_DECREASE_PERIOD` (default **1 hour**), each stat is multiplied by its decay rate:

| Stat | Decay multiplier per hour |
|---|---|
| Hunger | × 0.80 |
| Attention | × 0.70 |
| Petting | × 0.90 |
| Cleanliness | × 0.95 |

So *attention* and *hunger* drain fastest — your pet wants to be visited.

### Idle animations

Every `SECONDARY_ANIMATION_PERIOD` (10 min) the firmware rolls a `SECONDARY_ANIMATION_PROB` chance to play a random secondary animation, so the pet doesn't feel frozen between actions.

## Project structure

```
esp32-webpet/
├── platformio.ini      # PlatformIO config (board, libs, build flags)
├── src/
│   ├── main.cpp        # Firmware: animations, web server, EEPROM, game loop
│   └── backup.h        # (legacy snapshot — not built)
├── include/            # Header dir (currently unused)
├── lib/                # Local libs dir (currently unused)
├── 1.png … 5.png       # Reference frames of the OLED face
└── README.md
```

The single `main.cpp` is split into logical sections:

- **EEPROM layer** — `saveFactors` / `loadFactors` / `saveConfig` / `loadConfig`, each guarded by a 32‑bit signature so corrupt reads fall back to defaults.
- **`class Panel`** — generates the HTML/CSS/JS for the dashboard and egg page (`render()` / `renderEgg()`).
- **`class Animations`** — owns all PROGMEM bitmaps and plays sequences on the SSD1306.
- **`APsetup()`** — brings up the access point and registers HTTP routes.
- **`setup()` / `loop()`** — wiring, boot sequence, frame timing, touch polling, decay, server tick.

## Configuration

Compile‑time tweaks at the top of `src/main.cpp`:

```cpp
#define EEPROM_SIZE                 256
#define BLINK_PERIOD               3500   // ms between blinks
#define BLINK_TIME                  175   // ms eyelid is closed
#define FACTOR_DECREASE_PERIOD  3600000   // 1 hour
#define PETTING_DECREASE_RATE      0.90
#define HUNGER_DECREASE_RATE       0.80
#define CLEAN_DECREASE_RATE        0.95
#define ATTENTION_DECREASE_RATE    0.70
#define SECONDARY_ANIMATION_PERIOD 600000 // 10 min
#define SECONDARY_ANIMATION_PROB    0.5
```

The AP name is set in `APsetup()`:

```cpp
WiFi.softAP("Raf", nullptr, 1, 0);   // open network
```

Pass a password as the second argument if you want to lock it down.

## Notes & caveats

- **Web UI is in Russian** (e.g. *Общее состояние* = *Overall condition*). Translating is a matter of swapping strings inside `Panel::render()` / `Panel::renderEgg()`.
- **The Wi‑Fi AP is open by default.** Anyone in radio range can connect and feed/clean your pet. Pass a password to `WiFi.softAP` if that bothers you.
- **Stale credentials in source.** `main.cpp` declares `ssid` / `password` constants near the top that aren't used by the AP setup (the device only runs in AP mode). They look like residue from earlier station‑mode experimentation — safe to delete, and you should before publishing the repo.
- **GPIO 7 is the touch pin** — if you're on a different ESP32 variant where GPIO 7 is reserved (strapping pin, flash, etc.), pick another and update `TOUCH_PIN`.
- **Single source file.** The whole firmware lives in `main.cpp`. Splitting `Panel`, `Animations`, and the EEPROM layer into separate translation units would make the project a lot easier to navigate.

## Roadmap

Ideas that would be nice to add:

- **Sleep / play** actions
- Piezo or I²S **sound feedback**
- **Battery-powered** standalone build with deep sleep
- **Multiple pet profiles** stored in EEPROM
- **Evolution stages** based on care quality
- **Mood-based expressions** beyond the binary tired/normal split
- **OTA updates** so you don't have to retether for every tweak
- **Modular code** split into multiple `.h`/`.cpp` files

## License

No license file is currently included. Add one (MIT is a common, permissive choice) before sharing the repo publicly.
