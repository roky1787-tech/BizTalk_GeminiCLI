# GEMINI.md — 업무 말투 변환기 (BizTalk_GeminiCLI)

본 파일은 **업무 말투 변환기** 프로젝트를 위한 AI 어시스턴트용 지침서입니다. 모든 작업 시 이 지침을 최우선으로 준수하십시오.

---

## 1. 프로젝트 개요 (Project Overview)

- **목적**: 사용자가 입력한 내용을 수신 대상(상사, 동료, 고객 등)에 맞는 적절한 업무 언어로 자동 변환하는 서비스.
- **주요 기술**:
  - **Backend**: Python 3.11+, FastAPI, LangChain, `langchain-upstage`
  - **Frontend**: Vanilla HTML/CSS/JS (프레임워크 없음)
  - **AI Model**: Upstage Solar-Pro3
- **아키텍처**: 사용자 화면(HTML/JS) ↔ FastAPI 서버 ↔ Upstage AI

---

## 2. 개발 원칙 (Vibe Coding 3원칙)

작업 시 다음 원칙을 엄격히 준수하십시오.

1.  **완료 기준을 먼저 정의하라**: 구현 전 체크리스트를 명확히 하고, 범위 밖의 기능은 추가하지 않습니다.
2.  **조사 먼저, 구현 나중**: 새로운 라이브러리나 API 연동 전에는 `context7` 등을 활용해 최신 방법을 먼저 파악한 후 코드를 작성합니다.
3.  **버그는 분석 먼저, 수정 나중**: 에러 발생 시 즉시 수정하기보다 원인을 먼저 분석하고 설명한 뒤 해결책을 제시합니다.

---

## 3. 실행 및 관리 (Building and Running)

### 3.1 백엔드 (Backend)
- **위치**: `./backend`
- **실행**: `uvicorn main:app --reload --port 8000`
- **의존성**: `fastapi`, `uvicorn`, `langchain`, `langchain-upstage`, `python-dotenv`
- **환경 변수**: `.env` 파일 내 `UPSTAGE_API_KEY` 필수 (GitHub 업로드 금지)

### 3.2 프론트엔드 (Frontend)
- **위치**: `./frontend`
- **실행**: `index.html` 파일을 브라우저에서 직접 열거나 Live Server 사용.

---

## 4. 디렉토리 구조 (Directory Structure)

```
BIZTALK_GEMINI-CLI/
├── backend/
│   ├── main.py                 # FastAPI 앱 설정
│   ├── routers/                # API 라우터 (convert.py)
│   ├── services/               # AI 연동 로직 (tone_converter.py)
│   ├── prompts/                # 프롬프트 템플릿 (templates.py)
│   ├── models/                 # Pydantic 스키마 (schemas.py)
│   └── requirements.txt
├── frontend/
│   ├── index.html
│   ├── css/
│   └── js/
├── .gitignore                  # .env, __pycache__ 등 제외 필수
├── .env                        # API 키 관리
├── 개요서_업무말투변환기.md       # 프로젝트 개요
└── PRD_업무말투변환기.md          # 상세 제품 요구사항 명세서
```

---

## 5. 주요 API 및 프롬프트 전략

- **API**: `POST /api/convert`
  - Request: `{ "text": string, "target_audience": "boss" | "colleague" | "client" | "team" }`
- **프롬프트 페르소나**: "비즈니스 문서 작성 전문가"로서 각 대상에 맞는 격식, 정중함, 친절함, 실무적 간결함을 유지.

---

## 6. 어시스턴트 작업 지침
- 모든 코드는 PRD의 '단계별 구현 순서'를 따릅니다.
- `requirements.txt` 작성 시 `context7`을 사용하여 최신 라이브러리 버전을 확인하십시오.
- `replace` 툴 사용 시 충분한 컨텍스트를 확보하여 정확하게 수정하십시오.

---
---
### @PRD_업무말투변환기.md 문서와 GEMINI.md 문서 항상 최신화 하기
* 모든 변경사항이 발생하면 (예를 들어 Source Code가 변경 되거나 라이브러리 버전이 변경되면) md 문서도 반드시 업데이트 합니다. 
* 구현이 완료된 사항들은 `2. 완료 체크리스트`에 모두 체크표시를 해서 완료 되었음을 반드시 표시하세요.
* `8. 단계별 구현 순서` 에서도 STEP별로 구현이 완료되면 체크표시를 해서 완료 되었음을 반드시 표시하세요.

### .env 환경변수 수정 금지
* .env 파일을 절대로 수정하지 마세요.
