# 🧠 Medi-Mind

의료 음성 데이터를 기반으로 **AI 추론을 수행하는 백엔드 중심 서비스**입니다.
FastAPI 서버에서 음성 파일 업로드 → 전처리(포맷 변환) → Wav2Vec2 기반 모델 추론 → 결과 반환까지의 전체 파이프라인을 담당합니다.

---

## 🔍 프로젝트 한 줄 요약

> **모바일/웹 클라이언트에서 수집한 음성 데이터를 서버에서 AI 모델로 분석하여 의료적 판단을 돕는 백엔드 시스템**

---

## 🏗️ 전체 아키텍처

```mermaid
flowchart LR
   subgraph Client[Expo React Native 앱]
      Navigation[Router\n화면 전환]
      Tests[Repeat / Image / Fluency / Story\n검사 화면]
      RecordingStore[(recordingsStore\n녹음 URI)]
      UserStore[(userStore\n사용자 정보)]
      Upload[Upload.js\n업로드 및 결과 집계]
      ResultStore[(resultStore\n검사 결과)]
      Result[ResultPage\n결과 표시]

      Navigation --> Tests
      Tests -->|녹음 저장| RecordingStore
      Tests -->|검사 완료| Upload
      RecordingStore --> Upload
      UserStore --> Upload
      Upload -->|집계 결과 저장| ResultStore
      ResultStore --> Result
      Navigation --> Result
   end

   subgraph Server[FastAPI 백엔드]
      Main[main.py\n앱 및 라우터 등록]
      Predict[routes/predict.py\nPOST /predict/]
      UploadRoute[routes/upload.py\n/start-session, /upload]
      Session[services/session_manager.py\n세션 / 파일 관리]
      Convert[AudioSegment\n3GP -> WAV\n16kHz / mono / PCM16]
      Inference[model/inference.py\nWav2Vec2 추론]
      Model[(model/\n가중치 및 전처리 설정)]

      Main --> Predict
      Main --> UploadRoute
      UploadRoute --> Session
      Predict --> Convert
      Convert --> Inference
      Model --> Inference
   end

   Upload -->|multipart/form-data\nfile + name/age/gender/meta| Predict
   Predict -->|JSON: class + probabilities| Upload

   classDef client fill:#e7f4f1,stroke:#177e89,color:#12343b
   classDef server fill:#fff1dc,stroke:#d17a22,color:#4a2b0f
   classDef store fill:#f0eafa,stroke:#7557a8,color:#2d1e4f
   class Navigation,Tests,Upload,Result,Main,Predict,Session,Convert,Inference client
   class RecordingStore,UserStore,ResultStore,Model store
   class Server server
```

### 음성 분석 요청 흐름

```mermaid
sequenceDiagram
   participant App as Expo 앱
   participant API as FastAPI /predict/
   participant Files as 임시 파일 처리
   participant AI as Wav2Vec2 모델

   App->>API: 음성 파일 + 사용자 정보 업로드
   API->>Files: 사용자 폴더 생성 및 원본 저장
   Files->>Files: 3GP를 WAV로 변환
   Files->>AI: 16kHz mono waveform
   AI-->>API: class, probabilities
   API-->>App: JSON result
   API->>Files: 요청 후 임시 폴더 삭제
   App->>App: 여러 녹음 결과 평균 및 등급 계산
   App->>App: ResultPage로 이동
```

---

## 🧩 프론트엔드 담당 역할

- `frontend` 전체 기능 개발 및 UI/UX 구현
- 모바일/웹 클라이언트에서 음성 녹음·업로드·결과 확인 흐름 설계
- `Router.js` 기반 화면 전환, `AppMainPage.js` 및 `ResultPage.js` 화면 구성
- `Upload.js`를 통한 음성 파일 업로드와 백엔드 `predict`/`upload` API 연동
- `recordingsStore.js`, `resultStore.js`, `userStore.js`를 활용한 상태 관리
- 서버 응답 처리 및 오류 피드백 제공으로 엔드투엔드 사용자 경험 완성

### 🔗 프론트엔드-백엔드 연동 요약

- 클라이언트에서 multipart/form-data로 음성 파일 전송
- 백엔드 예측 API 호출 및 JSON 결과 수신
- 서버 응답을 화면에 표시하여 사용자에게 결과 제공
- 백엔드 모델 서버와 안정적인 통신 흐름을 구현

---

## 📁 백엔드 디렉터리 구조

```
backend/
 ├── main.py                # FastAPI 엔트리 포인트
 ├── routes/                # API 라우터
 │   ├── upload.py          # 세션 생성 및 파일 업로드
 │   └── predict.py         # 음성 예측 API
 ├── services/
 │   └── session_manager.py # 사용자 세션 / 파일 관리
 └── model/
     ├── inference.py       # AI 모델 추론 로직
     ├── model.safetensors  # 학습된 모델 가중치
     └── config.json 등     # HuggingFace 모델 설정
```

---

## � 프론트엔드 디렉터리 구조

```
frontend/
 ├── App.js                 # Expo/React Native 앱 진입점
 ├── app.json               # Expo 앱 설정
 ├── index.js               # 앱 런처
 ├── assets/                # 이미지 및 정적 리소스
 ├── pages/                 # 주요 화면 컴포넌트
 │   ├── AppMainPage.js     # 메인 대시보드 화면
 │   ├── ResultPage.js      # 예측 결과 화면
 │   ├── Router.js          # 화면 이동 및 내비게이션 관리
 │   ├── TutorialPage.js    # 설명/튜토리얼 화면
 │   └── Upload.js          # 음성 업로드 및 녹음 화면
 ├── pages/assets/          # 페이지별 추가 자원
 └── pages/store/           # 상태 관리 스토어
     ├── recordingsStore.js # 녹음 데이터 관리
     ├── resultStore.js     # 예측 결과 관리
     └── userStore.js       # 사용자 정보 관리
```

---

## �🔄 핵심 로직 플로우 (Backend Logic Diagram)

```
[Client]
   |
   |  음성 파일 + 사용자 정보
   v
POST /predict/
   |
   v
[Router]
   |
   v
[파일 저장]
   |
   v
[3GP → WAV 변환]
   |
   v
[AI 모델 추론]
   |
   v
[JSON 결과 반환]
```

---

## 🎧 음성 처리 파이프라인

1. **음성 업로드**
   - multipart/form-data 형식
   - 사용자 정보(name, age, gender)와 함께 전송

2. **파일 관리**
   - 사용자별 임시 디렉터리 생성
   - 요청 종료 시 자동 정리

3. **포맷 변환**
   - 3GP → WAV
   - PCM 16bit / 16kHz / Mono

4. **AI 추론**
   - Wav2Vec2ForSequenceClassification
   - softmax 확률 기반 결과 반환

---

## 🤖 AI 모델 추론 구조

- Framework: **PyTorch + HuggingFace Transformers**
- Model: **Wav2Vec2ForSequenceClassification**
- 입력: 16kHz mono waveform
- 출력:

```json
{
  "class": 1,
  "probabilities": [0.12, 0.88]
}
```

---

## 📡 API 명세 (요약)

### POST `/predict/`

**Request**

- file: 음성 파일 (3gp)
- user_name: string
- user_age: number
- user_gender: string

**Response**

```json
{
  "result": {
    "class": 0,
    "probabilities": [0.73, 0.27]
  }
}
```

---

## 🛠️ 실행 방법 (Expo 기반 클라이언트)

> 웹 환경(HTTP)에서의 보안 제약으로 인해, 본 프로젝트는 **Expo(React Native) 기반 모바일 클라이언트**를 통해 음성 업로드를 검증했습니다.
> 백엔드는 모바일 클라이언트와의 연동을 기준으로 설계·테스트되었습니다.

### 실행 흐름 요약

1. Expo 앱에서 음성 녹음 수행 (`.3gp` 포맷)
2. 녹음 완료 후 FastAPI 서버로 multipart/form-data 업로드
3. 백엔드에서 전처리 및 AI 추론 수행 후 JSON 결과 반환

※ 웹 기반 실행은 HTTPS 환경 구성 이후 확장 예정

---

## ⚠️ 트러블 슈팅 (Troubleshooting)

### 🔐 HTTP 환경에서의 음성 업로드 문제

- 초기 웹 환경에서 **HTTP 보안 정책**으로 인해 음성 파일 업로드가 제한되는 이슈 발생
- 브라우저(Web) 기반 업로드 시 마이크/파일 접근 및 파일 전송이 차단됨

#### ✔️ 해결 방법

- **Expo 기반 모바일 환경**으로 클라이언트 구현
- 모바일 환경에서는 음성 녹음 및 파일 전송이 안정적으로 동작
- FastAPI 백엔드와 multipart/form-data 방식으로 연동

#### 🔄 향후 개선 방향

- HTTPS 기반 웹 서비스로 전환
- 웹/모바일 클라이언트 **동기화된 업로드 파이프라인** 구축

---

### ⚠️ 모바일(Android) 환경에서의 음성 파일 확장자 불일치 문제

- Expo(Android) 환경에서 녹음된 음성 파일이 예상한 확장자(`.wav`, `.mp3`)가 아닌 **`.3gp` 또는 확장자 없는 파일**로 업로드되는 현상 발생
- 초기 백엔드 로직에서 확장자 기반 파일 처리 로직으로 인해 업로드 이후 전처리가 정상적으로 수행되지 않음

#### 원인 분석

- Android 플랫폼에서 기본 음성 녹음 포맷이 `.3gp`로 저장됨
- 파일 확장자와 실제 코덱 정보가 클라이언트 환경에 따라 상이

#### 해결 방법

- 업로드 시 **확장자에 의존하지 않고 ffmpeg 기반 포맷 변환을 기준으로 처리**
- `.3gp` 포맷을 표준 입력으로 허용하도록 백엔드 로직 수정

---

## 🚀 향후 개선 방향

- **HTTPS 기반 웹 서비스 전환**를 통해 브라우저 환경에서도 음성 업로드가 가능하도록 개선
- 웹/모바일 클라이언트 간 **공통 업로드 파이프라인** 설계
- 업로드 단계에서 음성 포맷 자동 정규화(audio normalization) 모듈 분리
- API 명세(OpenAPI)를 통한 클라이언트–서버 인터페이스 명확화

## 📱 시연 스크린샷

<p align="center">
  <img src="imgs/image1.png" width="220" alt="기억한 데이 사용자 정보 입력 화면" />
  <img src="imgs/image2.png" width="220" alt="연습 문제 화면" />
  <img src="imgs/image3.png" width="220" alt="문장 따라 읽기 화면" />
</p>

<p align="center">
  <img src="imgs/image4.png" width="220" alt="이미지 판단하기 화면" />
  <img src="imgs/image.png" width="220" alt="검사 결과 요약 화면" />
</p>
