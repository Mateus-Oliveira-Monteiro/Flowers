# 🌱 Flower Killer — Irrigação inteligente com IoT, Flutter e IA

Sistema completo de **monitoramento de umidade do solo e irrigação remota**: um ESP8266 lê um sensor capacitivo e publica as leituras no **Firebase Realtime Database**; um app **Flutter** mostra os dados em tempo real, liga a bomba d'água com um toque e usa o **Google Gemini** para dizer quanto de água cada planta precisa.

![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?logo=dart&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase%20RTDB-FFCA28?logo=firebase&logoColor=black)
![ESP8266](https://img.shields.io/badge/ESP8266-E7352C?logo=espressif&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino%20C%2B%2B-00979D?logo=arduino&logoColor=white)
![Gemini](https://img.shields.io/badge/Google%20Gemini-8E75B2?logo=googlegemini&logoColor=white)

---

## Visão geral da arquitetura

```mermaid
flowchart LR
    subgraph Hardware["🔌 Hardware (NodeMCU ESP8266)"]
        S[Sensor de umidade<br/>A0] --> MCU[ESP8266]
        MCU --> R[Relé GPIO14] --> B[💧 Bomba d'água]
        MCU --> L[LEDs de status<br/>verde / azul]
    end

    subgraph Cloud["☁️ Firebase Realtime Database"]
        DB1[("/sensor<br/>umidade · raw · timestamp")]
        DB2[("/bomba/on")]
    end

    subgraph App["📱 App Flutter"]
        H[HomeScreen<br/>gauge de umidade] 
        P[PlantSearch / PlantDetail]
        G[GeminiService<br/>+ cache local]
    end

    MCU -- "a cada 10 s" --> DB1
    DB1 -- "stream onValue" --> H
    H -- "update({on: true/false})" --> DB2
    DB2 -- "stream instantâneo" --> MCU
    P --> G -- "REST" --> AI[[Google Gemini API]]
```

## Como funciona

1. **Leitura do sensor** — a cada 10 s o ESP8266 lê o valor analógico, converte para porcentagem com a calibração `DRY_VALUE = 1024` / `WET_VALUE = 422` e grava em `/sensor`.
2. **Tempo real no app** — o app escuta o nó `/sensor` com o *stream* nativo do Firebase (`onValue`), sem polling HTTP. Assim a latência fica menor e não sobram requisições repetidas.
3. **Comando da bomba** — ao tocar em "Irrigar", o app grava `true` em `/bomba/on`, espera o tempo de irrigação e grava `false`. O firmware recebe a mudança **instantaneamente** por um `beginStream` e aciona o relé.
4. **Feedback visual no hardware** — o LED verde acende com umidade ≤ 50% e o LED azul apaga quando a umidade fica abaixo de 30%.
5. **IA para cada planta** — na busca, o `GeminiService` pergunta ao Gemini as necessidades da planta (água, luz, umidade ideal). A resposta fica guardada em cache com `shared_preferences` para não repetir chamadas.

```mermaid
sequenceDiagram
    actor U as Usuário
    participant A as App Flutter
    participant F as Firebase RTDB
    participant E as ESP8266
    E->>F: set /sensor/umidade = 27
    F-->>A: stream: umidade 27%
    U->>A: toca em "Irrigar"
    A->>F: update /bomba {on: true}
    F-->>E: stream /bomba/on = true
    E->>E: relé LOW → bomba liga
    A->>F: (após N s) update /bomba {on: false}
    F-->>E: stream /bomba/on = false
    E->>E: relé HIGH → bomba desliga
```

## Estrutura do projeto

```
.
├── firmware/
│   └── umidade_do_solo/
│       ├── umidade_do_solo.ino     # código do ESP8266
│       └── secrets.example.h       # modelo de credenciais (copie para secrets.h)
├── lib/
│   ├── main.dart                   # inicializa o Firebase e o MaterialApp
│   ├── models/                     # SensorData, PlantData, PlantInfo
│   ├── screens/                    # HomeScreen, PlantSearchScreen, PlantDetailScreen
│   ├── services/                   # FirebaseService, GeminiService, PlantService
│   └── widgets/                    # HumidityGauge, PlantCard, SensorInfoCard
└── pubspec.yaml
```

## Como executar

### Firmware (ESP8266)

1. Instale a placa **ESP8266** na Arduino IDE e as bibliotecas **Firebase Arduino Client Library for ESP8266 and ESP32** e **ArduinoJson**.
2. Copie `firmware/umidade_do_solo/secrets.example.h` para `secrets.h` e preencha o Wi-Fi e o Firebase. O `secrets.h` está no `.gitignore`.
3. Ligações: sensor em **A0**, relé em **D5 (GPIO14)**, LED verde em **GPIO5** e LED azul em **GPIO2**.
4. Faça o upload e acompanhe o Serial Monitor a 115200 baud.

### App (Flutter)

```bash
flutter pub get
echo "GEMINIAI_API_KEY=sua-chave" > .env   # chave do Google AI Studio
flutter run
```

> No macOS o app precisa do FlutterFire configurado e de permissão de rede no sandbox. Sem isso ele compila, mas a conexão em tempo real não sobe.

## O que aprendi

- Comunicação **bidirecional em tempo real** entre microcontrolador e app usando streams do Firebase.
- Calibração de sensor analógico e controle de relé com lógica invertida.
- Integração com LLM (Gemini) com descoberta automática de modelo/versão e cache local.
- Separação de credenciais do código-fonte (`secrets.h` e `.env`).
