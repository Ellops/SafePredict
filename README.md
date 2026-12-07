# SafePredict — RP2040 Predictive Motor Monitoring Firmware

Embedded C firmware for the **Raspberry Pi Pico W (RP2040)** that monitors motor health in real time using vibration, temperature/humidity, current sensing, and proximity alerts, displaying live telemetry on an SSD1306 OLED and streaming filtered metrics to **ThingSpeak** over Wi-Fi.

---

## Architecture

```mermaid
flowchart LR
    subgraph Sensors
        MPU["MPU6050 (I2C) — Vibration"]
        DHT["DHT11 (GPIO 17) — Temp & Humidity"]
        ADC["Current Sensor (ADC2 / GPIO 28)"]
        SR04["HC-SR04 Ultrasonic — Proximity Alarm"]
    end

    subgraph RP2040["RP2040 Firmware (SafePredict.c)"]
        MAF["Moving-Average Filters (Window = 10)"]
        SAFE["Safety Logic (Brake GPIO 8, Buzzer GPIO 21, RGB LED)"]
        OLED["SSD1306 OLED (I2C1, 128x32)"]
        TIM["Repeating Timers (15.2s / 15.5s Queue)"]
    end

    subgraph Cloud
        HTTP["lwIP + mbedTLS HTTP Client"]
        TS["ThingSpeak Cloud"]
    end

    MPU --> MAF
    DHT --> MAF
    ADC --> MAF
    SR04 --> SAFE
    MAF --> OLED
    MAF --> TIM --> HTTP --> TS
```

---

## Key Features

- **Multi-Sensor Acquisition & Filtering:** Non-blocking `1000 ms` sampling loop (`TIME_TO_UPDATE_DATA`) with 10-sample moving-average smoothing (`DHT_WINDOW_SIZE = 10`, `CURRENT_WINDOW_SIZE = 10`) for temperature, humidity, current, and MPU6050 vibration magnitude.
- **Local Safety Actuation:** Ultrasonic proximity threshold check (`alarm_distance()`) triggers motor brake (`MOTOR_PIN = 8`), PWM buzzer alert (`BUZZ_PIN = 21`, `400 Hz`), and RGB status LED (`U32_RED` / `U32_GREEN`).
- **Rate-Limited Cloud Telemetry:** Hardware `repeating_timer` enqueue/dequeue callbacks (`15.2 s` / `15.5 s`) respect ThingSpeak's 15-second rate limit while decoupling sensor acquisition from HTTP requests (`lwip` + `mbedtls`).
- **Hardware-in-the-Loop / Standalone BitDogLab Mode:** Compile with `SAFEPREDICT_ONLY_BITDOG_MODE=1` to run with bounded random-walk simulated sensor data when external probes are disconnected.

---

## Repository Structure

| Path | Purpose |
| :--- | :--- |
| `SafePredict.c` | Main acquisition loop, moving-average filtering, safety interlocks, and telemetry timers |
| `config/main_config.h` | Pinout, OLED geometry, filter window sizes, and `SAFEPREDICT_ONLY_BITDOG_MODE` flags |
| `config/lwipopts.h`, `mbedtls_config.h` | lwIP TCP/IP and mbedTLS configuration for Pico W |
| `libs/pico_mpu6050` | MPU6050 accelerometer/gyroscope driver |
| `libs/pico_sr04` | HC-SR04 ultrasonic distance driver |
| `libs/pico_buzzer` | PWM buzzer driver |
| `libs/pico_rgb_digital` | Digital RGB status LED driver |
| `libs/pico_wifi_manager` | Pico W Wi-Fi STA connection manager |
| `libs/pico_http_request` | HTTP client for ThingSpeak telemetry |
| `libs/dht`, `libs/pico-ssd1306` | Third-party DHT11 and SSD1306 I2C OLED drivers |

---

## Build & Configuration

1. **Install the Raspberry Pi Pico SDK** (configured for `PICO_BOARD=pico_w`, Pico SDK `2.1.0`, C11 / C++17).
2. **Create `config/.env`** with your Wi-Fi and ThingSpeak credentials (parsed automatically by `CMakeLists.txt`):
   ```env
   WIFI_SSID="your-ssid"
   WIFI_PASSWORD="your-password"
   THINGSPEAK_API_KEY="your-api-key"
   ```
3. **Build with CMake:**
   ```bash
   cmake -B build -DPICO_BOARD=pico_w
   cmake --build build
   ```
   Flash the generated `build/SafePredict.uf2` onto the Raspberry Pi Pico W in BOOTSEL mode.

---

**Author:** Ewerton Vasconcelos Lopes
