# 📑 프로그램 개요서: 비즈톡 (bizTalk)

## 1. 프로젝트 개요 (Project Overview)
- **프로젝트명**: 비즈톡 (bizTalk / 업무 말투 변환기)
- **한 줄 소개**: "핵심만 적으면 비즈니스 언어로!" – 상대방에 맞춰 최적화된 업무 말투를 제공하는 AI 커뮤니케이션 어시스턴트
- **개발 배경 및 필요성**: 
    - 현대 직장인들이 보고서, 메일, 메신저 작성 시 적절한 단어 선택과 말투 구성에 소비하는 시간을 단축하기 위함입니다.
    - 특히 신입 사원이나 타 부서와의 협업이 잦은 실무자가 겪는 커뮤니케이션 스트레스를 줄이고, 오해 없는 명확한 의사전달을 돕습니다.

## 2. 핵심 기능 (Key Features)
- **상황 맞춤형 말투 변환**: 메시지를 받는 대상의 성격에 따라 톤앤매너를 자동으로 조절합니다.
    - **상사(Superior)**: 격식을 갖춘 정중한 표현 및 보고 체계에 적합한 어투 *(추론)*.
    - **타팀 동료(Colleague)**: 협력적이고 명확하며 부드러운 협업용 어투 *(추론)*.
    - **고객(Client)**: 신뢰감을 주며 서비스 마인드가 반영된 공손한 어투 *(추론)*.
- **핵심 키워드 기반 문장 확장**: 사용자가 단어나 불완전한 문장만 입력해도 맥락을 파악하여 완성도 높은 비즈니스 문장으로 구성합니다.
- **원클릭 복사 기능**: 변환된 결과를 즉시 메신저나 메일에 붙여넣을 수 있도록 편의성을 제공합니다 *(추론)*.

## 3. 시스템 아키텍처 (System Architecture)
전체 시스템은 사용자의 요청을 처리하는 프론트엔드와 비즈니스 로직 및 AI 연동을 담당하는 백엔드로 구성됩니다.

```mermaid
graph LR
    subgraph "Frontend (Vercel)"
        A[HTML/CSS/JS]
    end

    subgraph "Backend (Vercel Serverless)"
        B[FastAPI]
        C[LangChain]
    end

    subgraph "AI Engine"
        D[Upstage Solar-Pro2]
    end

    A -- "변환 요청 (JSON)" --> B
    B -- "프롬프트 전달" --> C
    C -- "API 호출" --> D
    D -- "텍스트 생성" --> C
    C -- "결과 반환" --> B
    B -- "응답 데이터" --> A
```

## 4. 기술 스택 (Tech Stack)

| 구분 | 기술 항목 | 상세 내용 |
| :--- | :--- | :--- |
| **Frontend** | HTML5, CSS3, JavaScript | 순수 웹 표준 기술을 이용한 가볍고 빠른 UI 구성 |
| **Backend** | Python, FastAPI | 비동기 처리에 최적화된 고성능 API 프레임워크 |
| **AI / LLM** | LangChain, Upstage Solar-Pro2 | 프롬프트 체이닝 및 최신 한국어 특화 대형언어모델 |
| **Infrastructure** | Vercel, Git | GitHub 연동을 통한 지속적 통합 및 배포(CI/CD) |

## 5. 데이터 흐름 (Data Flow)
사용자가 텍스트를 입력하고 결과를 받기까지의 전 과정을 시퀀스 다이어그램으로 나타냅니다.

```mermaid
sequenceDiagram
    participant User as 사용자 (Web)
    participant API as FastAPI (Backend)
    participant LC as LangChain
    participant LLM as Upstage Solar-Pro2

    User->>API: 변환 요청 (원문 + 대상 타입)
    API->>LC: 프롬프트 템플릿 적용 요청
    LC->>LLM: 최적화된 프롬프트 전달
    Note over LLM: 비즈니스 말투로 변환 로직 수행
    LLM-->>LC: 변환된 텍스트 반환
    LC-->>API: 최종 결과 전달
    API-->>User: 결과 화면 출력
```

## 6. 디렉토리 구조 (Directory Structure)
권장되는 프로젝트 구조는 다음과 같습니다.

```text
biztalk-project/
├── api/                # 백엔드 (FastAPI) 영역
│   ├── main.py         # API 엔드포인트 및 로직
│   └── prompt.py       # LangChain 프롬프트 템플릿 관리 (추론)
├── public/             # 프론트엔드 정적 파일
│   ├── index.html      # 메인 화면
│   ├── style.css       # 디자인 레이아웃
│   └── script.js       # API 호출 및 DOM 제어
├── requirements.txt    # Python 패키지 의존성
├── vercel.json         # Vercel 배포 설정
└── .env                # UPSTAGE_API_KEY 등 환경 변수
```

## 7. API 명세 (API Specification)

### **POST** `/api/convert`
- **설명**: 사용자의 입력문을 설정된 대상에 맞는 말투로 변환합니다.
- **Request Body (JSON)**:
```json
{
  "original_text": "오늘 회의 좀 늦을 듯",
  "target_type": "boss"
}
```
- **Response Body (JSON)**:
```json
{
  "converted_text": "상무님, 금일 회의에 부득이하게 조금 늦어질 것 같습니다. 양해 부탁드립니다.",
  "status": "success"
}
```

## 8. UI/UX 구성 요소
- **입력 폼 (Input Form)**: 자유로운 말투로 핵심 내용을 입력하는 텍스트 영역(Textarea).
- **대상 선택 (Target Selector)**: 상사, 동료, 고객 등을 선택할 수 있는 드롭다운 또는 라디오 버튼.
- **변환 실행 버튼 (Action Button)**: 시각적으로 강조된 [변환 처리] 버튼.
- **결과 출력 영역 (Output Area)**: 변환된 문장이 표시되며, 클릭 시 자동 복사되는 기능 포함 *(추론)*.

## 9. 배포 전략 (Deployment)
- **환경 변수 관리**: `UPSTAGE_API_KEY`와 같은 민감한 정보는 Vercel Dashboard의 Environment Variables에서 안전하게 관리합니다.
- **Git 전략**: `main` 브랜치에 푸시(Push) 시 Vercel을 통해 자동으로 프로덕션 환경에 배포됩니다.
- **서버리스 함수**: FastAPI 앱은 Vercel의 Serverless Functions을 통해 호스팅되어, 사용량에 따른 유연한 확장이 가능합니다.

## 10. 향후 확장 가능성 (Future Roadmap)
- **모바일 앱 확장**: React Native 등을 활용한 모바일 어플리케이션 출시 *(추론)*.
- **히스토리 저장**: 과거에 변환했던 문구들을 다시 볼 수 있는 보관함 기능 *(추론)*.
- **협업 툴 연동**: Slack, Microsoft Teams 내에서 즉시 사용 가능한 플러그인 개발 *(추론)*.
- **다국어 지원**: 한국어뿐만 아니라 영어 비즈니스 이메일 변환 기능 추가 *(추론)*.
