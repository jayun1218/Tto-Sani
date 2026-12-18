# 💰 또사니 (Tto-Sani)
**AI 기반 소비 패턴 분석 및 게이미피케이션 가계부**

"또 사니?"라는 질문에서 시작된, 당신의 소비를 바꾸는 가장 즐거운 방법.
단순한 기록을 넘어 AI가 당신의 소비 페르소나를 찾고, 돈나무를 키우며 즐겁게 자산을 관리하세요.

### 🌐 서비스 바로가기
- **Web App**: [https://tto-sani.vercel.app/](https://tto-sani.vercel.app/)
- **API Server**: [https://tto-sani.onrender.com/](https://tto-sani.onrender.com/)

---

## ✨ 핵심 기능 (Features)

### 1. 자산 계획 & 분석
- **합산형 예산 플래너**: 카테고리별 목표 예산을 설정하면 전체 지출 목표가 자동으로 계산되는 직관적인 계획 시스템.
- **소비 페르소나**: 최근 30일 소비 데이터(충동 소비 횟수, 가장 많이 쓴 카테고리, 총 지출)를 규칙 기반으로 분석해 "지름신 부엉이", "철벽 다람쥐" 등 7가지 페르소나를 부여하고, 캐릭터 대사가 함께 바뀝니다.
- **AI 절약 팁**: OpenAI `gpt-4o-mini`가 이번 달 카테고리별 지출을 보고 맞춤 절약 전략 3가지를 제안. API 키가 없거나 호출이 실패하면 규칙 기반 팁으로 자동 대체.
- **감정 태그 기록**: 지출을 입력할 때 그때의 기분(행복, 우울, 분노 등)을 함께 저장. *(감정별 분석 화면은 아직 없음)*
- **미래 지출 예측**: 현재 소비 속도를 분석해 이번 달 말 총 지출액을 미리 예측하고 상태(정상/경고) 시각화.
- **소비 트렌드 리포트**: 전월 및 전년 동월 대비 지출 변화를 차트로 한눈에 비교 분석.

### 2. 스마트 입력 & 구독 매니저
- **영수증 OCR 자동 입력**: OpenAI `gpt-4o-mini` (Vision)로 영수증 사진 한 장에서 구매처, 금액, 날짜, 카테고리를 추출해 입력.
- **자동 카테고리 분류**: 가맹점 이름 키워드로 카페, 배달, 쇼핑, 교통, 구독, 외식 등 카테고리를 자동 분류.
- **숨은 고정 지출 탐지**: 최근 3개월 지출에서 넷플릭스, 유튜브, 쿠팡와우 등 정기 구독 키워드를 찾아 리스트업.
- **카드형 구독 보드**: 고정적으로 나가는 서비스들을 카드 레이아웃으로 관리하고 월간 총 구독료 집계.

### 3. iOS 하이브리드 앱 (Capacitor)
- **iOS 앱 패키징**: Next.js 정적 빌드를 Capacitor로 감싼 iOS 프로젝트(`frontend/ios`) 포함.
- **걸음수 보상 (HealthKit)**: 백엔드에 걸음수 동기화 API(`POST /gamification/steps/sync`)가 있어 하루 10,000보 달성 시 100P 지급. iOS 권한 설정은 되어 있고, 앱에서 걸음수를 읽어 보내는 연동은 [iOS_HEALTHKIT_GUIDE.md](./iOS_HEALTHKIT_GUIDE.md) 참고. *(앱 코드 연동은 아직 진행 중)*
- **위젯용 요약 API**: 이번 달 지출, 남은 예산, 포인트를 가볍게 돌려주는 `GET /native/summary` 제공. *(iOS 홈 화면 위젯 자체는 아직 없음)*
- **위치 기반 소비 경고**: 브라우저 위치 정보로 미리 정해 둔 서울의 상권 3곳(강남, 성수 등) 근처에 들어가면 캐릭터가 "또 사니?" 경고를 띄움.

### 4. 게이미피케이션 & 보상
- **돈나무 성장 시스템**: 미션, 출석, 걸음수로 모은 포인트로 물(경험치)과 영양제를 주며 50레벨까지 돈나무를 키우기. 5레벨마다 씨앗 → 새싹 → … → 우주까지 10단계로 모습이 바뀜.
- **데일리 랜덤 미션**: 20종의 미션 중 매일 3개가 무작위로 주어져 지루함 없는 절약 습관 형성.
- **스마트 출석체크**: 캘린더 기반 출석 관리와 5·10·20·30일 연속 출석 보너스.

---

## 🛠 기술 스택 (Tech Stack)

### Frontend
- **Framework**: Next.js 14 (App Router, 정적 내보내기)
- **Mobile**: Capacitor 8 (iOS)
- **State Management**: React Hooks (useEffect, useState)
- **Styling**: Vanilla CSS (CSS Modules, Pretendard 폰트)
- **Visualization**: Chart.js, react-chartjs-2

### Backend
- **Framework**: FastAPI (Python 3.11)
- **Database**: PostgreSQL (Supabase) + SQLAlchemy ORM / 로컬에서는 SQLite 자동 사용
- **AI**: OpenAI `gpt-4o-mini` (영수증 OCR, 절약 팁)

---

## 🚀 설치 및 시작하기 (Getting Started)

### 1. 백엔드 설정 (Backend)
```bash
cd backend
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
uvicorn main:app --reload
```
`backend/.env` (또는 배포 환경 변수)에 아래 값을 설정하세요.

| 변수 | 필수 | 설명 |
|---|---|---|
| `DATABASE_URL` | 배포 시 필수 | PostgreSQL 주소. 없으면 로컬 SQLite(`tto_sani.db`) 사용. Supabase는 Session pooler 주소 권장 |
| `OPENAI_API_KEY` | 선택 | 없으면 OCR은 동작하지 않고, 절약 팁은 규칙 기반으로 대체 |

### 2. 프론트엔드 설정 (Frontend)
```bash
cd frontend
npm install
npm run dev
```
API 서버 주소는 `NEXT_PUBLIC_API_URL`로 바꿀 수 있습니다. 설정하지 않으면 배포 서버(`https://tto-sani.onrender.com`)를 사용합니다.

### 3. 배포 (Render + Supabase)
- 백엔드는 Render(무료 플랜)에서 실행됩니다. 시작 명령은 `uvicorn main:app --host 0.0.0.0 --port $PORT`이고 `backend/Procfile`과 같습니다.
- 무료 Render 서버는 한동안 요청이 없으면 잠들어, 첫 요청에 50초 정도 걸릴 수 있습니다.
- **Supabase 무료 프로젝트는 일주일 동안 사용이 없으면 일시중지됩니다.** 이때 서버는 시작하자마자 DB 연결 오류(`tenant/user ... not found`)로 꺼집니다. Supabase 대시보드에서 프로젝트를 Restore하고, 상태가 Active가 된 뒤 Render에서 **Manual Deploy**를 하면 복구됩니다.

---

## 📂 프로젝트 구조 (Structure)
```
Tto-Sani/
├── backend/            # FastAPI 서버 및 데이터베이스
│   ├── models/         # SQLAlchemy 모델 (Expense, UserProgress 등)
│   ├── routers/        # 기능별 API 엔드포인트 (expenses, analysis 등)
│   ├── services/       # 핵심 분석 엔진
│   │   ├── ocr_service.py      # gpt-4o-mini Vision 기반 영수증 분석
│   │   ├── persona_manager.py  # 규칙 기반 소비 페르소나 결정 로직
│   │   ├── ai_advisor.py       # 맞춤형 절약 팁 생성 (gpt-4o-mini + 규칙 기반 대체)
│   │   ├── analyzer.py         # 요약, 예측, 구독 탐지, 트렌드, 예산 분석
│   │   └── classifier.py       # 키워드 기반 카테고리 분류
│   └── main.py         # 앱 진입점 (환경 변수 로딩 및 라우터 등록)
├── frontend/           # Next.js 클라이언트
│   ├── src/
│   │   ├── app/        # 페이지 (대시보드, 지출 추가, 예산, 구독, 리포트, 인사이트, 미션, 출석, 나무)
│   │   └── components/ # UI 컴포넌트
│   │       ├── LocationWarning.tsx # 위치 기반 실시간 경고 모달
│   │       └── MoneyTree.tsx       # 게이미피케이션 돈나무
│   └── ios/            # Capacitor iOS 프로젝트
├── iOS_HEALTHKIT_GUIDE.md  # iOS 앱 & HealthKit 연동 가이드
└── README.md           # 프로젝트 가이드라인
```

---

## 🚧 아직 남은 일 (Known Limitations)
- 로그인 기능이 없어 한 명의 사용자 기준으로 동작합니다.
- 위치 경고의 상권 좌표는 코드에 고정되어 있습니다.
- iOS 홈 화면 위젯과 앱 내 HealthKit 걸음수 연동은 아직 구현 전입니다.
- 감정 태그는 기록만 되고 분석 화면은 없습니다.
- 자동화된 테스트가 없습니다.

---

**또사니와 함께 당신의 소비 습관을 성장시키세요!** 😊🌳💎
