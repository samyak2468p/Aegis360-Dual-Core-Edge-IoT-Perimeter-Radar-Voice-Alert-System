# 🛡️ Aegis360: Dual-Core Edge IoT Perimeter Radar & Voice Alert System

**Aegis360** is a real-time, dual-core embedded perimeter security system built on the **ESP32**. It combines ultrasonic proximity detection, 400 kHz I2C OLED radar telemetry, dynamic PWM motor sweeping, multi-frequency acoustic lock-on feedback, and non-blocking Telegram cloud alerts with automated mobile Text-to-Speech (TTS) voice announcements.

---

## ✨ Key Features

- **Dual-Core FreeRTOS Architecture:** Offloads blocking HTTPS TLS Telegram requests to **Core 0** (`xTaskCreatePinnedToCore`), leaving **Core 1** 100% dedicated to deterministic sensor polling, OLED rendering, and audio/visual alerts.
- **Zero-Conflict Hardware PWM / LEDC:** Isolates the 360° servo motor (`Channel 0`) and passive buzzer (`Channel 4` via `ledcAttachChannel`) to prevent ESP32 Core 3.x timer collisions.
- **Sci-Fi Acoustic & Visual Feedback:** Plays a rising-frequency target lock-on sweep (`600 Hz → 2400 Hz`) followed by a dual-tone tactical alarm synchronized with an alternating Red/Green LED strobe.
- **Noise Filtering & Hysteresis:** Uses `< 20 cm` alert activation, `>= 24 cm` clear hysteresis, `< 3 cm` motor back-EMF noise spike rejection, and a 3-sample consecutive confirmation filter.
- **Cloud & Mobile Voice Telemetry:** Sends real-time distance alerts via the Telegram Bot API, integrated with Android MacroDroid TTS for instant spoken voice warnings.

---

## 🛠️ Hardware Components & Pinout

| Component | ESP32 Pin | Protocol / Signal | Notes |
| :--- | :--- | :--- | :--- |
| **HC-SR04 Trig** | `GPIO 15` | Digital Output | 10 µs ultrasonic trigger pulse |
| **HC-SR04 Echo** | `GPIO 4` | Digital Input | Pulse-echo duration measurement |
| **360° Servo Motor** | `GPIO 13` | PWM (50 Hz, Ch 0) | Slow sweep (`75`) when armed; fast (`165`) on alert |
| **0.96" OLED (SSD1306)** | `GPIO 21` (SDA), `GPIO 22` (SCL) | I2C (400 kHz) | 25 FPS animated radar sweep & distance HUD |
| **Red Alert LED** | `GPIO 18` | Digital Output | Driven via 220Ω–330Ω current-limiting resistor |
| **Green Status LED** | `GPIO 5` | Digital Output | Solid ON when armed; strobes with Red on alert |
| **Passive Buzzer** | `GPIO 23` | LEDC PWM (Ch 4) | Sci-fi lock-on chirp & dual-tone tactical alarm |

---

## ⚙️ System States

1. **ARMED (`Distance >= 20 cm`):**
   - Green LED solid ON, Red LED OFF.
   - Servo sweeps slowly at low speed (`75`).
   - OLED renders a smooth expanding radar pulse and `ARMED` status.
2. **LOCKED / ALERT (`Distance < 20 cm`):**
   - Servo accelerates immediately (`165`).
   - Buzzer executes a `600 Hz → 2400 Hz` lock-on sweep followed by a `1480 Hz / 980 Hz` alternating alarm synchronized with Red/Green LED strobing.
   - OLED switches to `LOCKED!` with live target distance in centimeters.
   - Core 0 dispatches a Telegram alert (with a 15-second cooldown) spoken aloud via mobile TTS.

---

## 🚀 Setup & Installation

1. **Install Required Libraries** in Arduino IDE:
   - `ESP32Servo`
   - `Adafruit GFX Library` & `Adafruit SSD1306`
   - `UniversalTelegramBot` & `ArduinoJson`
2. **Configure Credentials:**
   Open the `.ino` sketch and replace the placeholder credentials at the top of the file:
   ```cpp
   const char* WIFI_SSID = "YOUR_WIFI_SSID";
   const char* WIFI_PASS = "YOUR_WIFI_PASSWORD";
   const String BOT_TOKEN = "YOUR_TELEGRAM_BOT_TOKEN";
   const String CHAT_ID   = "YOUR_TELEGRAM_CHAT_ID";
   ```
3. **Upload Settings (ESP32 Dev Module):**
   - **Board:** `ESP32 Dev Module` (ESP32 Arduino Core `3.0.x`)
   - **Upload Speed:** `115200`
   - *(Tip: Temporarily disconnect the servo's 5V red wire while flashing if powered via USB.)*
4. **Mobile Voice Alert Setup (Optional):**
   - Configure **MacroDroid** on Android with a *Notification Received (Telegram)* trigger filtering for `"Aegis"` and a *Speak Text (`{notification}`)* action on the media/alarm audio stream.
