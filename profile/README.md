<div align="center">

<img src="./assets/hero_image.png" alt="Purby hero" width="100%"/>

<br/>

# 퍼비 Purby

**"퍼비야" 한마디로 시작하는, 캐릭터와 함께하는 AI 디지털 액자**

<br/>

<img src="https://img.shields.io/badge/Jetson%20Nano-76B900?style=flat-square&logo=nvidia&logoColor=white"/>
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/>
<img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black"/>
<img src="https://img.shields.io/badge/three.js-000000?style=flat-square&logo=threedotjs&logoColor=white"/>
<img src="https://img.shields.io/badge/SwiftUI-F05138?style=flat-square&logo=swift&logoColor=white"/>
<img src="https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white"/>
<img src="https://img.shields.io/badge/pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white"/>

<br/>
<br/>

<a href="#intro">소개</a> ·
<a href="#services">핵심 서비스</a> ·
<a href="#features">주요 기능</a> ·
<a href="#voice">음성 파이프라인</a> ·
<a href="#architecture">아키텍처</a> ·
<a href="#stack">기술 스택</a> ·
<a href="#hardware">하드웨어</a> ·
<a href="#challenges">기술적 도전</a> ·
<a href="#team">팀</a> ·
<a href="#demo">데모</a>

</div>

<br/>

<a id="intro"></a>

## 👋 Project Intro

Purby는 **음성 인터랙션**과 **3D 캐릭터 UI**를 결합한 AI 스마트 디스플레이입니다.

사용자가 **"퍼비야"** 하고 부르면 퍼비가 고개를 돌려 귀를 기울이고, 일정·날씨·메모·타이머 같은 일상 정보를 친근한 반말과 감정이 담긴 목소리로 알려줍니다.
평소에는 거실이나 책상 위에 놓인 디지털 액자처럼 생활 정보를 보여주고, 앞에 사람이 있으면 퍼비가 그 사람을 바라봅니다.

> 차갑게 정보만 띄우는 스마트 디스플레이가 아니라, **곁에 두고 말을 거는 작은 친구** 같은 경험을 목표로 합니다.

<br/>

<a id="services"></a>

## 🌟 Core Services

<table>
  <tr>
    <td align="center" width="25%">
      <img src="./assets/icons/icon_conversation.png" alt="음성 대화" width="110"><br/>
      <strong>AI 음성 대화</strong>
    </td>
    <td align="center" width="25%">
      <img src="./assets/icons/icon_weather.png" alt="날씨 정보" width="110"><br/>
      <strong>날씨 정보</strong>
    </td>
    <td align="center" width="25%">
      <img src="./assets/icons/icon_alert.png" alt="알림" width="110"><br/>
      <strong>타이머 · 알람</strong>
    </td>
    <td align="center" width="25%">
      <img src="./assets/icons/icon_schedule.png" alt="일정 관리" width="110"><br/>
      <strong>일정 · 메모</strong>
    </td>
  </tr>
  <tr>
    <td align="center">"퍼비야"로 불러 대화하고, 퍼비가 나에 대해 기억한 내용을 바탕으로 답해요.</td>
    <td align="center">현재 날씨, 체감온도, 미세먼지와 오늘·내일·모레 예보를 물어볼 수 있어요.</td>
    <td align="center">"10분 타이머", "내일 아침 7시에 깨워 줘"처럼 말로 맞추면 화면에서 울려요.</td>
    <td align="center">말로 일정과 메모를 추가·조회·수정·삭제하고 화면에서 한눈에 확인해요.</td>
  </tr>
</table>

<br/>

<a id="features"></a>

## ✨ Key Features

### 🎙️ 음성 인터랙션

| 기능 | 이렇게 말해요 | 설명 |
| --- | --- | --- |
| **호출어** | "퍼비야" | 직접 학습한 openWakeWord 모델로 디바이스에서 감지 |
| **메모** | "우유 사기 메모해 줘", "최근 메모 알려줘" | 생성·조회·수정·삭제. 내용이 없으면 "어떤 내용을 메모할까?" 하고 되물어요 |
| **일정** | "내일 3시에 치과 일정 추가해 줘" | 날짜·시각을 계산해 저장하고, 저장한 시각을 다시 읽어 줘요 |
| **날씨** | "내일 비 와?" | 현재 날씨와 3시간 단위 예보를 근거로 한두 문장으로 답해요 |
| **타이머·알람** | "30분 뒤에 알람", "타이머 얼마 남았어?" | 설정·조회·취소. 퍼비가 말하는 동안에는 조용히 기다려요 |
| **기억 (RAG)** | "내 생일은 3월 5일이야, 기억해 줘" | pgvector에 저장해 두었다가 대화와 질문에 활용해요 |
| **정보 질문** | "오늘 달러 환율 얼마야?" | 필요하면 웹 검색으로 최신 정보를 찾아 답해요 |
| **음악** | "아이유 노래 틀어 줘" | YouTube에서 찾아 화면의 임베디드 플레이어로 재생해요 |
| **볼륨** | "소리 좀 키워 줘" | 디바이스 스피커 볼륨을 조절해요 |
| **잡담** | "오늘 좀 피곤하다" | 기억을 참고해 친근한 반말로 짧게 대답해요 |

- 삭제처럼 되돌리기 어려운 요청은 항상 **"지울까?"** 하고 확인한 뒤에 실행해요.
- 대답에는 감정(happy, curious, apologetic 등)이 붙고, ElevenLabs v3 오디오 태그로 **감정이 담긴 목소리**를 만들어요.

### 🐣 캐릭터 기반 디바이스 UI

- **three.js 3D 퍼비 캐릭터**가 듣기, 생각하기, 말하기 상태에 따라 움직여요.
- 웹캠으로 얼굴 위치를 찾아 **퍼비가 사용자를 바라보고**, 아무도 없으면 화면을 꺼요. 영상은 저장하거나 전송하지 않고 얼굴 좌표만 써요.
- 듣는 동안에는 음량 막대와 효과음, 말할 때는 **실시간 자막과 말풍선**을 보여줘요.
- 시간·날씨·일정·메모·타이머 카드를 뉴모피즘 스타일로 한 화면에 모았어요.

### 📱 iOS 앱 & 디바이스 연결

- **SwiftUI** 기반 iPhone·iPad 앱에서 회원가입, 로그인, 일정 관리, 메모 관리를 할 수 있어요.
- 디바이스 화면의 **QR 코드를 앱으로 스캔**해 계정과 퍼비를 연결해요.
  - 페어링 코드는 Redis에서 관리하는 **3분짜리 일회용 코드**예요.
  - 계정당 디바이스는 한 대만 연결할 수 있고, DB 유일 인덱스로 중복 연결을 막아요.
- 로그인 세션은 Redis와 HttpOnly 쿠키로 관리하고, 비밀번호는 Argon2id로 해시해요.

<br/>

<a id="voice"></a>

## 🗣️ Voice Pipeline

```mermaid
sequenceDiagram
    autonumber
    actor U as 사용자
    participant D as Device<br/>(Jetson Nano)
    participant W as Web UI<br/>(퍼비 화면)
    participant B as Backend<br/>(FastAPI)
    participant AI as AI APIs

    U->>D: "퍼비야"
    D->>D: openWakeWord 호출어 감지
    D->>B: 음성 스트림 (WebSocket, 16kHz PCM)
    B-->>W: 듣기 상태 · 음량 (SSE)
    B->>AI: STT (gpt-transcribe)
    B->>AI: 의도 분류 (Jev 1차 → 필요 시 GPT 2차)
    B->>B: 메모 · 일정 · 날씨 · 기억 처리
    B->>AI: 감정 태그 TTS (ElevenLabs)
    B-->>W: 자막 · 말풍선 (SSE)
    B-->>D: 응답 문장 + MP3
    D-->>U: 퍼비가 대답
```

<br/>

<a id="architecture"></a>

## 🏗️ System Architecture

```mermaid
flowchart LR
    subgraph Device["🖼️ Purby Device (Jetson Nano)"]
        direction TB
        PY["Python Client<br/>호출어 · 녹음 · 재생"]
        VI["Vision<br/>OpenCV YuNet 얼굴 위치"]
        UI["React + three.js<br/>캐릭터 Web UI"]
        VI -- "SSE (localhost)" --> UI
    end

    subgraph Mobile["📱 iOS App"]
        APP["SwiftUI<br/>로그인 · 일정 · 메모 · QR 페어링"]
    end

    subgraph Server["☁️ Oracle Cloud (Docker)"]
        direction TB
        API["FastAPI"]
        PG[("PostgreSQL 16<br/>+ pgvector")]
        RD[("Redis<br/>세션 · 페어링 · 캐시 · 재질문 맥락")]
        API --- PG
        API --- RD
    end

    subgraph External["🌐 External APIs"]
        OAI["OpenAI<br/>STT · GPT · Embedding · Web Search"]
        JEV["TypeSafe Jev<br/>1차 의도 분류"]
        EL["ElevenLabs<br/>TTS"]
        OW["OpenWeather"]
        YT["YouTube Data API"]
    end

    PY -- "WebSocket (음성)" --> API
    UI -- "REST · SSE" --> API
    APP -- "REST" --> API
    API --> OAI & JEV & EL & OW & YT
```

- **디바이스**: Python 클라이언트가 호출어 감지, 녹음, 응답 재생을 맡고, React 화면이 퍼비 캐릭터와 생활 정보를 보여줘요. systemd 서비스로 부팅하면 바로 실행돼요.
- **서버**: FastAPI가 음성 WebSocket, REST API, SSE 이벤트를 제공해요. 디바이스와 서버는 **Tailscale** 사설망으로 연결돼요.
- **데이터**: PostgreSQL에 사용자·디바이스·일정·메모·타이머·기억을 저장하고, Redis로 세션, 페어링 코드, 날씨 캐시, 재질문 맥락을 관리해요.

<br/>

<a id="stack"></a>

## 🛠️ Technology Stack

| 분야 | 기술 | 용도 |
| --- | --- | --- |
| **Device UI** | <img src="https://img.shields.io/badge/React%2019-61DAFB?style=flat-square&logo=react&logoColor=black"/> <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white"/> <img src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white"/> <img src="https://img.shields.io/badge/three.js-000000?style=flat-square&logo=threedotjs&logoColor=white"/> <img src="https://img.shields.io/badge/pnpm-F69220?style=flat-square&logo=pnpm&logoColor=white"/> | 퍼비 화면, 3D 캐릭터(GLB) 렌더링, QR 페어링 화면 |
| **Device Client** | <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/> <img src="https://img.shields.io/badge/openWakeWord-222222?style=flat-square"/> <img src="https://img.shields.io/badge/ONNX%20Runtime-005CED?style=flat-square&logo=onnx&logoColor=white"/> <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white"/> | 호출어 감지, 녹음·발화 종료 판정, 응답 재생, 얼굴 위치 추적 |
| **Mobile** | <img src="https://img.shields.io/badge/Swift-F05138?style=flat-square&logo=swift&logoColor=white"/> <img src="https://img.shields.io/badge/SwiftUI-0D96F6?style=flat-square&logo=swift&logoColor=white"/> | iOS 17+ 앱: 로그인, 일정·메모 관리, QR 디바이스 연결 |
| **Backend** | <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/> <img src="https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white"/> <img src="https://img.shields.io/badge/Alembic-6BA81E?style=flat-square"/> <img src="https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white"/> | REST · WebSocket · SSE API, 비동기 ORM, DB 마이그레이션 |
| **Database** | <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white"/> <img src="https://img.shields.io/badge/pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white"/> <img src="https://img.shields.io/badge/Redis-FF4438?style=flat-square&logo=redis&logoColor=white"/> | 사용자 데이터, 기억 벡터 검색(HNSW), 세션·캐시·맥락 |
| **AI & Voice** | <img src="https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white"/> <img src="https://img.shields.io/badge/TypeSafe%20Jev-222222?style=flat-square"/> <img src="https://img.shields.io/badge/ElevenLabs-000000?style=flat-square&logo=elevenlabs&logoColor=white"/> | STT(gpt-transcribe), 의도 분류·슬롯 추출(gpt-5.4-mini), 임베딩, 웹 검색, TTS |
| **External API** | <img src="https://img.shields.io/badge/OpenWeather-EB6E4B?style=flat-square"/> <img src="https://img.shields.io/badge/YouTube%20Data%20API-FF0000?style=flat-square&logo=youtube&logoColor=white"/> | 날씨·미세먼지·예보, 음악 검색 |
| **Infra** | <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/> <img src="https://img.shields.io/badge/Oracle%20Cloud-F80000?style=flat-square&logo=oracle&logoColor=white"/> <img src="https://img.shields.io/badge/Tailscale-242424?style=flat-square&logo=tailscale&logoColor=white"/> | 서버 컨테이너 실행, 배포, 디바이스·서버 사설망 연결 |
| **Hardware** | <img src="https://img.shields.io/badge/Jetson%20Nano-76B900?style=flat-square&logo=nvidia&logoColor=white"/> <img src="https://img.shields.io/badge/ReSpeaker%20Lite-222222?style=flat-square"/> <img src="https://img.shields.io/badge/ZEUSLAP%20P16K-222222?style=flat-square"/> | 디바이스 보드, 마이크(잡음 억제·에코 제거), 디스플레이 |
| **Collaboration** | <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white"/> <img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white"/> <img src="https://img.shields.io/badge/ClickUp-7B68EE?style=flat-square&logo=clickup&logoColor=white"/> | 버전 관리, 코드 리뷰, 일정·작업 관리 |

<br/>

## 📂 Project Structure

<details>
<summary><b>폴더 구조 펼쳐 보기</b></summary>

```plaintext
Purby/
├── purby-front/          # React + TypeScript + three.js 디바이스 화면
│   └── src/
│       ├── components/   # 퍼비 캐릭터, 날씨·일정·메모·타이머 카드, 페어링, 음악, 자막
│       └── lib/          # 음성 상태·비전·타이머 훅, 퍼비 컨트롤러
│
├── purby-backend/        # FastAPI 서버
│   ├── app/
│   │   ├── api/          # 인증, 디바이스, 일정, 메모, 날씨 API
│   │   ├── voice/        # 음성 스트림, 의도 분류, 액션(메모·일정·날씨·기억·음악…)
│   │   ├── integrations/ # OpenAI, Jev, ElevenLabs, OpenWeather, YouTube 어댑터
│   │   ├── prompts/      # 의도·슬롯·응답 프롬프트
│   │   └── repositories/ # PostgreSQL · Redis 저장소
│   ├── migrations/       # Alembic 마이그레이션 (users → devices → memos → schedules → memories → timers)
│   ├── experiments/      # STT 비교, 의도 분류 프롬프트 실험
│   └── docs/contracts/   # 음성 WS · 페어링 · 로그인 등 API 계약
│
├── purby-device/         # Jetson Nano Python 클라이언트
│   ├── purby_device/     # 호출어, 오디오, WS 클라이언트, 비전, 볼륨
│   ├── models/           # "퍼비야" 호출어 모델, YuNet 얼굴 검출 모델
│   ├── training/         # 호출어 모델 학습 스크립트
│   └── jetson/           # 설치 스크립트, systemd 서비스, 화면 자동 실행
│
├── purby-app/            # SwiftUI iOS 앱
└── scripts/
```

</details>

<br/>

<a id="hardware"></a>

## 🔧 Hardware Design

Purby 디바이스는 **Jetson Nano Developer Kit J1020 4GB**와 **ZEUSLAP P16K 포터블 디스플레이**를 하나의 액자 프레임 안에 통합했어요.
전면에는 디스플레이를, 내부와 후면에는 Jetson Nano와 전원 모듈을 배치해 **겉보기에는 평범한 디지털 액자, 안에서는 AI 디바이스**로 동작해요.

### ⚡ Power Design

<img src="./assets/hardware_design.png" alt="Purby hardware power design" width="100%"/>

220V AC 입력 하나를 12V DC 어댑터로 변환한 뒤, 터미널 블럭에서 디스플레이와 Jetson Nano로 나눠 공급해요.

- **P16K 디스플레이**: 12V → PD 변환 모듈 → USB-C PD 입력
- **Jetson Nano**: 12V → 강압 모듈 → 5V DC 잭
- **프레임 내부 배치**: 보드, 전원 모듈, 배선을 프레임 안에 넣어 외부에는 전원 케이블 하나만 보여요

### 🖼️ Frame & Components

| 구성 요소 | 역할 |
| --- | --- |
| Jetson Nano Developer Kit J1020 4GB | 디바이스 메인 보드 |
| ZEUSLAP P16K Portable Display | 퍼비 캐릭터 UI와 생활 정보 출력 |
| ReSpeaker Lite | 음성 입력 마이크 (칩 내장 잡음 억제·에코 제거) |
| USB Webcam | 사용자 얼굴 위치 감지 (퍼비 시선, 화면 자동 켜기/끄기) |
| 12V DC Adapter · Terminal Block | 단일 전원 입력과 분기 |
| PD Conversion Module · Step-down Module | 디스플레이용 USB-C PD, Jetson용 12V → 5V 변환 |
| Frame Body | 디스플레이·보드·전원 모듈을 수납하는 액자형 외장 |

<br/>

<a id="challenges"></a>

## 💡 Technical Challenges

<details>
<summary><b>🎯 "퍼비야" 호출어 모델 직접 학습</b></summary>
<br/>

기성 호출어 엔진 대신 **openWakeWord 형식의 "퍼비야" 전용 모델**을 직접 학습했어요.

- 합성 음성(macOS 한국어 음성 9종)으로 만든 "퍼비야"·비슷한 말·발표 문장, ReSpeaker로 녹음한 실제 목소리, 공개 데이터셋 특징을 함께 사용했어요.
- "퍼비야"의 끝 "야"를 잘라낸 "퍼비"를 **반응하지 않아야 할 말**로 학습해 오인식을 줄였어요.
- 3차 평가 결과: 발표자 목소리 **감지율 약 80%**, "퍼비" 오인식 약 1%, 생활 소음 기준 **시간당 오작동 약 0.2회**

</details>

<details>
<summary><b>🧠 2단계 의도 분류로 속도와 정확도 함께 잡기</b></summary>
<br/>

모든 발화를 GPT로 보내면 느리고 비싸서, **Jev 1차 분류 → 필요할 때만 GPT 2차 분석** 구조로 바꿨어요.

- 신뢰도 0.90 이상이면 GPT 없이 바로 처리하고, 메모 본문 추출처럼 슬롯이 필요하거나 애매한 발화만 GPT로 넘겨요.
- 한국어 STT형 발화 269개(개발 207 / 검증 62)로 프롬프트를 조정했어요.
- 검증 세트 결과: 라벨 정확도 **85.5% → 93.5%**, GPT 없이 처리한 비율 **17.7% → 77.4%**, 잘못된 직행 응답 **0건**

</details>

<details>
<summary><b>💬 되묻기와 대화 맥락 관리</b></summary>
<br/>

"메모해 줘"처럼 정보가 빠진 요청에는 **빠진 것만 되묻고**, 이어지는 답을 합쳐서 처리해요.

- 재질문 맥락은 Redis에 120초 TTL로 저장하고, 연결마다 대화 ID를 분리해요.
- 답을 기다리는 동안에는 호출어 없이 바로 다음 말을 들어요.
- 다른 요청으로 넘어가면 맥락을 버리고 새로 분류해요.

</details>

<details>
<summary><b>🔊 STT 모델 비교와 선택</b></summary>
<br/>

Jetson Nano 4GB에서 직접 돌리는 **faster-whisper small(int8)**을 기준 후보로 두고, OpenAI **gpt-transcribe**와 한국어 전사 품질, 지연, 비용을 비교하는 실험 환경(`experiments/stt-lab`)을 만들었어요. 최종적으로 서버에서 gpt-transcribe로 전사하는 구조를 채택했어요.

</details>

<details>
<summary><b>⚡ 날씨 API 캐싱과 장애 대응</b></summary>
<br/>

- 현재 날씨는 Redis에 **성공 5분 / 오류 30초**, 예보는 30분 동안 캐싱해 외부 API 호출을 줄였어요.
- 미세먼지 API만 실패하면 날씨는 그대로 보여주고, 전체 실패 시에는 마지막으로 받은 값임을 표시해요.

</details>

<br/>

<a id="team"></a>

## 👥 Team

<table>
  <tr>
    <td align="center" width="33%">
      <img src="./assets/members/kim-gyumin.png" alt="김규민" width="140"><br/>
      <b>김규민</b><br/>
      <sub>팀장 · Device Frontend · System Design</sub><br/>
      <a href="https://github.com/Ka11yV"><img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white"/></a>
    </td>
    <td align="center" width="33%">
      <img src="./assets/members/yoo-seungmin.png" alt="유승민" width="140"><br/>
      <b>유승민</b><br/>
      <sub>Backend · Database</sub><br/>
      <a href="https://github.com/msnoeuan"><img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white"/></a>
    </td>
    <td align="center" width="33%">
      <img src="./assets/members/shin-junsoo.png" alt="신준수" width="140"><br/>
      <b>신준수</b><br/>
      <sub>Mobile App</sub><br/>
      <a href="https://github.com/elizabeth030310"><img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white"/></a>
    </td>
  </tr>
  <tr>
    <td valign="top">
      <ul>
        <li>프로젝트 계획 및 일정 관리</li>
        <li>팀 리딩 및 커뮤니케이션</li>
        <li>전체 시스템 아키텍처 설계</li>
        <li>디바이스 프론트엔드 UI 개발</li>
        <li>캐릭터 기반 상태 UI 설계 및 구현</li>
        <li>날씨 API 연동 및 Redis 캐싱 설계</li>
        <li>Jetson Nano 하드웨어 구성 및 전원 설계</li>
        <li>발표 자료 제작 및 문서화</li>
      </ul>
    </td>
    <td valign="top">
      <ul>
        <li>FastAPI 백엔드 서버 개발</li>
        <li>PostgreSQL 데이터베이스 설계 및 관리</li>
        <li>SQLAlchemy 모델 및 Alembic 마이그레이션</li>
        <li>사용자·일정·메모 등 도메인 API 개발</li>
        <li>서버 배포 환경 구성 및 Docker 관리</li>
        <li>디바이스·모바일 연동 API 구현</li>
      </ul>
    </td>
    <td valign="top">
      <ul>
        <li>iOS 앱 개발</li>
        <li>회원가입 및 로그인 화면 구현</li>
        <li>일정 및 메모 관리 기능 개발</li>
        <li>QR 기반 디바이스 페어링 화면 구현</li>
        <li>디바이스·앱 연동 흐름 구현</li>
        <li>모바일 UI/UX 구성 및 기능 테스트</li>
      </ul>
    </td>
  </tr>
</table>

<br/>

<a id="demo"></a>

## 🎬 Demo Video

[![Demo Video](https://img.youtube.com/vi/-w7taMdxVaE/hqdefault.jpg)](https://www.youtube.com/watch?v=-w7taMdxVaE)

<br/>

<div align="center">

**🔗 [Purby 저장소 바로가기](https://github.com/ai-purby/Purby)**

<sub>Made with 💛 by Team Purby</sub>

</div>
