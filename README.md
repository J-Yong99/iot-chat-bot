# IoT AI Agent (`iot-chat-bot`)

> **Flutter, Apache Kafka, Home Assistant, Local LLM(Ollama), 그리고 MCP(Model Context Protocol)**를 결합한 **자연어·음성 기반 AIoT 제어 및 3D 디지털 트윈 연동 시스템** *(사내 TechDay 발표 프로젝트)*

## 목차

- [개요](#개요)
- [주요 기능 및 시연 시나리오](#주요-기능-및-시연-시나리오)
- [시스템 아키텍처](#시스템-아키텍처)
- [데이터 흐름](#데이터-흐름)
- [기술 스택](#기술-스택)
- [프로젝트 구조](#프로젝트-구조)
- [시작하기](#시작하기)
- [Kafka 토픽 및 메시징 설계](#kafka-토픽-및-메시징-설계)
- [트러블슈팅](#트러블슈팅)

---

## 개요

**IoT AI Agent**는 제조사별로 파편화된 스마트 기기(삼성·LG·필립스 등)를 **Home Assistant** 기반 로컬 네트워크로 통합하고, 사용자의 자연어·음성 명령을 **Local LLM(Ollama) + MCP(Model Context Protocol)**가 해석해 실제 기기와 **3D 디지털 트윈 공간**을 실시간 제어하는 AIoT 시스템입니다.

**Mini PC(온프레미스 IoT·메시징 허브)**와 **GPU 서버(AI 추론 서버)**를 물리적으로 분리하고 **Apache Kafka** 및 **Kafka REST Proxy**로 연결하여, 기기나 AI 모델이 확장되어도 결합도와 데이터 유실 없이 동작하는 하이브리드 아키텍처를 채택했습니다.

### 핵심 특징

- **하이브리드 인프라 분리:** 데이터 수집·로컬 제어(`Mini PC / Proxmox`)와 AI 추론(`GPU Instance`)의 물리적 분리
- **비동기 이벤트 스트리밍:** `Apache Kafka` + `Kafka REST Proxy` 기반 Pub/Sub 메시징 및 Replication 무유실 구조
- **MCP 기반 Agentic IoT 제어:** `Ollama` + `FastMCP` ReAct 루프를 통해 명시적 명령뿐 아니라 **암묵적 의도 추론** 및 **맥락 기반 선제 제안** 수행
- **3D 디지털 트윈 실시간 연동:** Home Assistant 기기 상태 변화를 3D 플로어플랜 조명 모델에 실시간 동기화
- **실시간 관측성(Observability):** `TIG Stack (Telegraf · InfluxDB · Grafana)` 기반 Kafka 및 시스템 메트릭 모니터링

---

## 주요 기능 및 시연 시나리오

### 1. Agentic 자연어·음성 IoT 제어 (MCP Tool Use)
- **일반 질의 응답:** Local LLM 기반 일반 지식 질의 처리
- **명시적 기기 제어:** `"거실 불 켜줘"` → `find_entity_by_name`으로 대상 탐색 후 `turn_on_multiple`로 복수 기기 일괄 제어
- **암묵적 의도 추론:** `"흠... 거실이 너무 어두운 거 같은데..."` → 사용자의 불편 의도를 추론해 거실 전체 전등 자동 점등 및 3D 모델 실시간 반영
- **맥락 기반 선제 제안:** `"이제 자러 갈 건데"` → `"잠자리에 드시기 전에 전등을 끄시겠어요?"` 후속 제안 및 음성 응답 대기

### 2. 크로스플랫폼 실시간 채팅 & 음성 인식(STT)
- Flutter 기반 Android/iOS 크로스플랫폼 인터페이스
- 한국어 온디바이스 음성 인식(`speech_to_text`) → 텍스트 변환 → 자동 Kafka 발행 파이프라인
- UUID(`message_id`) + `user_id` 콜백 매칭 기반 Consumer Group 폴링 및 타이핑 인디케이터 제공

### 3. 로컬 네트워크 저지연 제어 & 시계열 모니터링
- 외부 클라우드를 거치지 않는 Home Assistant 로컬 네트워크 제어
- TIG Stack(`Telegraf`, `InfluxDB`, `Grafana`)을 통한 브로커·인프라 메트릭 시각화

---

## 시스템 아키텍처

![시스템 아키텍처](./static/테크데이.png)

시스템은 **사용자 단말(Flutter)**, **온프레미스 허브(Mini PC / Proxmox)**, **AI 연산 서버(GPU Instance)** 세 계층으로 구성됩니다.

```mermaid
flowchart LR
    User(("User<br/>(Text / Voice)")) --> App["Flutter App<br/>(STT + Kafka REST Proxy Client)"]

    subgraph MiniPC["Mini PC (Proxmox KVM/LXC + Docker)"]
        App <-->|"HTTP / REST"| KRP["Kafka REST Proxy"]
        KRP <-->|"Pub / Sub"| Kafka["Apache Kafka Cluster"]
        Kafka <-->|"State / Events"| HA["Home Assistant OS<br/>(3D Digital Twin 연동)"]
        TIG["TIG Stack<br/>(Telegraf · InfluxDB · Grafana)"] -.->|"Monitor"| Kafka
        NPM["Nginx Proxy Manager"] -.->|"Reverse Proxy / SSL"| HA
    end

    subgraph GPU["GPU Instance (AI Server)"]
        FastAPI["FastAPI / Kafka Handler"] --> Ollama["Ollama (Local LLM)<br/>ReAct Agent Loop"]
        FastAPI --> Whisper["OpenAI Whisper"]
        Ollama --> MCP["MCP Client / FastMCP Server<br/>(HA Tools)"]
    end

    Kafka <-->|"chat-requests / chat-responses"| FastAPI
    MCP -.->|"Local REST API Control"| HA
```

---

## 데이터 흐름

![시스템 흐름도](./static/시스템흐름도.png)

### 1. 요청 흐름 (User → AI)
1. **User Input:** 텍스트 입력 또는 음성 입력 → STT 변환
2. **Flutter Client:** UUID `message_id` 발급 후 `Kafka REST Proxy`로 JSON 페이로드 전송
3. **Apache Kafka:** `chat-requests` 토픽에 요청 메시지 적재
4. **AI Worker (GPU):** 메시지를 Consume하여 `Ollama` LLM + `MCP` ReAct 루프 실행

### 2. 응답 흐름 (AI → User & 3D Twin)
1. **MCP Tool Execution:** LLM이 의도 파악 후 `FastMCP` 도구(`find_entity_by_name`, `turn_on_multiple`, `turn_off_multiple`)로 **Home Assistant** 로컬 API 호출
2. **3D 디지털 트윈 동기화:** Home Assistant 기기 상태 변경이 3D 플로어플랜 화면에 즉시 반영
3. **Response Publish:** 실행 결과 및 자연어 답변을 `chat-responses` 토픽에 Publish
4. **Flutter Polling:** `Kafka REST Proxy`에서 `message_id`와 `user_id`가 일치하는 응답을 수신해 UI 갱신

---

## 기술 스택

| 영역 | 기술 | 역할 |
| :--- | :--- | :--- |
| **Mobile (Client)** | `Flutter` `http` `speech_to_text` `uuid` | 크로스플랫폼 채팅 UI, 한국어 STT, Kafka REST Proxy 통신 |
| **Messaging & Hub** | `Apache Kafka` `Kafka REST Proxy` `Home Assistant` | 비동기 이벤트 브로커, HTTP-Kafka 브릿지, 이기종 IoT 로컬 허브 |
| **Infra & Monitoring** | `Proxmox` `Docker` `Nginx Proxy Manager` `TIG Stack` | 온프레미스 가상화, 컨테이너 운영, 리버스 프록시, 시계열 모니터링 |
| **AI Server (GPU)** | `Python` `FastAPI` `Ollama` `LangChain` `FastMCP` `Whisper` | 로컬 LLM 추론, ReAct Tool Calling, MCP 서버/클라이언트 |

---

## 프로젝트 구조

```text
iot-chat-bot/
├── Flutter/                          # 모바일 클라이언트 앱
│   └── lib/
│       ├── core/
│       │   ├── api/                  # Chat API 및 타임아웃 처리
│       │   ├── services/             # KafkaRestService (Producer/Consumer Polling)
│       │   └── utils/                # UTF-8 / Markdown 유틸리티
│       ├── models/                   # 메시지 데이터 모델
│       ├── screens/                  # ChatScreen 메인 화면
│       └── widgets/                  # ChatBubble, TypingIndicator
├── ai/                               # GPU AI Agent 서버
│   ├── docker-compose.yml            # Ollama + API 컨테이너 구성
│   └── app/
│       ├── main.py                   # Kafka Consumer 루프 및 응답 오케스트레이션
│       ├── mcp_server.py             # FastMCP 기반 Home Assistant 제어 도구 서버
│       ├── ha_api.py                 # Home Assistant REST API 클라이언트
│       └── modules/
│           ├── kafka_handler.py      # Confluent Kafka Producer / Consumer 핸들러
│           └── llm_engine.py         # ChatOllama + MCP Client ReAct 실행 엔진
└── static/                           # TechDay 아키텍처 및 시스템 흐름도 이미지
```

---

## 시작하기

### 사전 요구사항
- Flutter SDK (`3.9.2+`)
- Docker & Docker Compose
- 실행 중인 Apache Kafka / Kafka REST Proxy / Home Assistant 환경

### 1. AI 서버 실행 (GPU Instance)
```bash
cd ai
docker compose up -d --build
# 필요 시 로컬 LLM 모델 다운로드
docker compose exec ollama ollama pull llama3.2:3b
```

### 2. Flutter 앱 실행
```bash
cd Flutter
flutter pub get
```
`Flutter/lib/core/services/kafka_rest_service.dart`에서 Kafka REST Proxy 엔드포인트를 본인 환경에 맞게 설정한 뒤 실행합니다.
```dart
static const String restProxyUrl = 'http://YOUR_MINI_PC_IP:8082';
```
```bash
flutter run
```

---

## Kafka 토픽 및 메시징 설계

| Topic | Producer | Consumer | 역할 |
| :--- | :--- | :--- | :--- |
| `chat-requests` | Flutter (`Kafka REST Proxy`) | AI Server (`KafkaHandler`) | 사용자 자연어/음성 변환 요청 전달 |
| `chat-responses` | AI Server (`KafkaHandler`) | Flutter (`Kafka REST Proxy`) | MCP 실행 결과 및 LLM 응답 반환 |

- 각 모바일 클라이언트는 고유 Consumer 인스턴스(`flutter-{userId}-{timestamp}`)를 생성하고, UUID 기반 `message_id`와 `user_id`를 대조하여 다중 사용자 환경에서도 본인 응답만 정확히 매칭합니다.

---

## 트러블슈팅

- **응답이 도착하지 않을 때:**
  1. 모바일 단말에서 Mini PC의 Kafka REST Proxy 포트(`8082`) 접근 가능 여부 확인
  2. 앱 로그의 `Consumer 생성` 및 `chat-responses` 토픽 구독 성공 여부 확인
  3. GPU 서버의 `Ollama` 모델 로드 상태 및 `mcp_server.py` 연결 로그 확인
- **음성 인식(STT) 미동작 시:**
  - 에뮬레이터보다 실제 기기에서 테스트하며, OS 마이크 권한 허용 여부를 확인합니다.

---

> **참고:** 함께 구축한 Home Assistant 엣지 노드 메트릭(Raspberry Pi 32-bit 전력 Throttling) 수집 Spring Boot Consumer 서버는 [J-Yong99/hakafka](https://github.com/J-Yong99/hakafka)에서 확인할 수 있습니다.
