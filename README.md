# 🌱 Flower Killer — Smart irrigation with IoT, Flutter and AI

A complete **soil moisture monitoring and remote irrigation** system. An ESP8266 reads a capacitive sensor and publishes the readings to the **Firebase Realtime Database**. A **Flutter** app shows the data in real time, turns the water pump on with a single tap and uses **Google Gemini** to tell how much water each plant needs.

![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?logo=dart&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase%20RTDB-FFCA28?logo=firebase&logoColor=black)
![ESP8266](https://img.shields.io/badge/ESP8266-E7352C?logo=espressif&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino%20C%2B%2B-00979D?logo=arduino&logoColor=white)
![Gemini](https://img.shields.io/badge/Google%20Gemini-8E75B2?logo=googlegemini&logoColor=white)

---

## Architecture overview

```mermaid
flowchart LR
    subgraph Hardware["🔌 Hardware (NodeMCU ESP8266)"]
        S[Soil moisture sensor<br/>A0] --> MCU[ESP8266]
        MCU --> R[Relay GPIO14] --> B[💧 Water pump]
        MCU --> L[Status LEDs<br/>green / blue]
    end

    subgraph Cloud["☁️ Firebase Realtime Database"]
        DB1[("/sensor<br/>umidade · raw · timestamp")]
        DB2[("/bomba/on")]
    end

    subgraph App["📱 Flutter app"]
        H[HomeScreen<br/>moisture gauge]
        P[PlantSearch / PlantDetail]
        G[GeminiService<br/>+ local cache]
    end

    MCU -- "every 10 s" --> DB1
    DB1 -- "onValue stream" --> H
    H -- "update({on: true/false})" --> DB2
    DB2 -- "instant stream" --> MCU
    P --> G -- "REST" --> AI[[Google Gemini API]]
```

## How it works

1. **Sensor reading** — every 10 s the ESP8266 reads the analog value, converts it to a percentage using the calibration `DRY_VALUE = 1024` / `WET_VALUE = 422` and writes it to `/sensor`.
2. **Real time in the app** — the app listens to the `/sensor` node with Firebase's native stream (`onValue`) instead of HTTP polling. That lowers latency and avoids repeated requests.
3. **Pump command** — when the user taps "Irrigar" (water), the app writes `true` to `/bomba/on`, waits for the watering time and writes `false`. The firmware receives the change **instantly** through a `beginStream` and switches the relay.
4. **Visual feedback on the hardware** — the green LED lights up when moisture is ≤ 50%, and the blue LED turns off when moisture drops below 30%.
5. **AI for each plant** — in the search screen, `GeminiService` asks Gemini for the plant's needs (water, light, ideal moisture). The answer is cached with `shared_preferences` to avoid repeated calls.

```mermaid
sequenceDiagram
    actor U as User
    participant A as Flutter app
    participant F as Firebase RTDB
    participant E as ESP8266
    E->>F: set /sensor/umidade = 27
    F-->>A: stream: moisture 27%
    U->>A: taps "Irrigar"
    A->>F: update /bomba {on: true}
    F-->>E: stream /bomba/on = true
    E->>E: relay LOW → pump on
    A->>F: (after N s) update /bomba {on: false}
    F-->>E: stream /bomba/on = false
    E->>E: relay HIGH → pump off
```

## Project structure

```
.
├── firmware/
│   └── umidade_do_solo/
│       ├── umidade_do_solo.ino     # ESP8266 code
│       └── secrets.example.h       # credentials template (copy to secrets.h)
├── lib/
│   ├── main.dart                   # initializes Firebase and the MaterialApp
│   ├── models/                     # SensorData, PlantData, PlantInfo
│   ├── screens/                    # HomeScreen, PlantSearchScreen, PlantDetailScreen
│   ├── services/                   # FirebaseService, GeminiService, PlantService
│   └── widgets/                    # HumidityGauge, PlantCard, SensorInfoCard
└── pubspec.yaml
```

## How to run

### Firmware (ESP8266)

1. Install the **ESP8266** board in the Arduino IDE and the **Firebase Arduino Client Library for ESP8266 and ESP32** and **ArduinoJson** libraries.
2. Copy `firmware/umidade_do_solo/secrets.example.h` to `secrets.h` and fill in your Wi-Fi and Firebase settings. `secrets.h` is in `.gitignore`.
3. Wiring: sensor on **A0**, relay on **D5 (GPIO14)**, green LED on **GPIO5** and blue LED on **GPIO2**.
4. Upload and watch the Serial Monitor at 115200 baud.

### App (Flutter)

```bash
flutter pub get
echo "GEMINIAI_API_KEY=your-key" > .env   # key from Google AI Studio
flutter run
```

> On macOS the app needs FlutterFire configured and network permission in the sandbox. Without it, it builds but the real-time connection doesn't start.

## What I learned

- **Real-time two-way communication** between a microcontroller and an app using Firebase streams.
- Calibrating an analog sensor and driving a relay with inverted logic.
- Integrating an LLM (Gemini) with automatic model/version discovery and local caching.
- Keeping credentials out of the source code (`secrets.h` and `.env`).
