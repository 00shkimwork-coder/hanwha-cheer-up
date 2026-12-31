# 💬 사내 규정 도우미

사내 규정을 검색해 **근거 조항과 함께 답하고**, 연차 조회 · 신청까지 처리하는 LLM 에이전트입니다.
화면(Streamlit)과 서버(FastAPI)를 분리했고, 업무 도우미는 LangGraph 그래프로 동작합니다.

> 학습용 프로젝트입니다. 회사(에이랩 주식회사), 취업규칙, 직원 데이터는 모두 가상입니다.

## 주요 기능

- **근거 기반 답변**: 취업규칙 62개 조항을 조항 단위로 검색하고, 답변에 근거 조항 번호를 붙입니다.
- **하이브리드 검색**: 벡터 검색(Chroma)과 키워드 검색(BM25 + Kiwi 형태소 분석)을 RRF로 결합합니다. 질문 다시 쓰기와 리랭커는 설정으로 켜고 끕니다.
- **도구를 쓰는 에이전트**: 규정 검색, 연차 조회, 영업일 계산 등을 질문에 맞춰 골라 씁니다.
- **사람 승인(Human-in-the-loop)**: 연차 신청 · 취소는 직원이 승인, 수정, 거절한 뒤에만 처리합니다.
- **대화 기억**: 대화방별 상태를 SQLite에 저장하고, 오래된 대화는 요약합니다.
- **MCP**: 규정 검색을 MCP 서버로 제공하고, MCP 시간 서버를 도구로 연결할 수 있습니다.
- **평가 체계**: 검색 점수, 답변 품질, 에이전트 도구 선택을 평가셋으로 측정합니다.

## 동작 구조

```mermaid
flowchart LR
    UI[Streamlit 화면] --> API[FastAPI 서버]
    API -->|/ask| RAG[RAG 체인]
    API -->|/chat| LLM[자유 대화]
    API -->|/agent| G[LangGraph 에이전트]
    RAG --> S[(Chroma + BM25)]
    G --> S
    G --> DB[(인사 DB)]
```

업무 도우미 그래프의 흐름:

```mermaid
flowchart TD
    Start([질문]) -->|대화가 길면| Sum[오래된 대화 요약]
    Start --> Model[모델 판단]
    Sum --> Model
    Model -->|조회 · 계산| Tools[도구 실행]
    Model -->|신청 · 취소| Approve[직원 승인 대기]
    Model -->|답변 준비| Answer([답변 + 근거 조항])
    Tools --> Model
    Approve --> Model
```

## 기술 스택

| 구분 | 사용 기술 |
|---|---|
| 언어 · 패키지 | Python 3.13, uv |
| LLM · 임베딩 | OpenAI (`text-embedding-3-small`) |
| 에이전트 · RAG | LangChain, LangGraph |
| 검색 | Chroma, rank-bm25, Kiwi, sentence-transformers(리랭커) |
| 서버 · 화면 | FastAPI, Streamlit |
| 기타 | MCP, SQLite, pytest |

## 시작하기

### 1. 설치

```bash
uv sync
```

`.env.example`을 복사해 `.env`를 만들고 `OPENAI_API_KEY`를 입력합니다.

선택 항목:

| 키 | 용도 |
|---|---|
| `TAVILY_API_KEY` | 있으면 웹 검색 도구를 사용합니다 |
| `LANGSMITH_TRACING=true`, `LANGSMITH_API_KEY` | LangSmith로 실행 과정을 추적합니다 |
| `MCP_ENABLED=true` | MCP 시간 서버를 도구로 연결합니다 |

권장 검색 설정:

```dotenv
RULES_PATH=data/docs/alab_rules.txt
CHUNK_HEADER=chapter
VECTORDB_DIR=data/vectordb_v04
SEARCH_MODE=hybrid
QUERY_REWRITE=rewrite
RERANKER=none
TOP_K=4
```

문서나 저장 설정(`RULES_PATH`, `CHUNK_HEADER`)을 바꾸면 `VECTORDB_DIR`도 새 폴더로 바꿔 주세요.

### 2. 실습용 인사 DB 만들기

```bash
uv run python -m step05.make_hr_db
uv run python -m step06.add_requests_table
```

### 3. 실행

터미널 두 개에서 각각 실행합니다.

```bash
uv run uvicorn app.main:app --reload   # 서버: http://127.0.0.1:8000/docs
uv run streamlit run ui.py             # 화면: http://127.0.0.1:8501
```

규정 검색 MCP 서버(선택):

```bash
uv run python -m app.mcp_server --http # http://127.0.0.1:8001/mcp
```

## 사용 예

화면 왼쪽에서 직원(E001~E003)과 모드를 고른 뒤 질문합니다.

- "연차는 며칠 전에 신청해야 해?"
- "내 연차 며칠 남았어?"
- "다음 주 금요일에 연차 하루 신청해 줘" → 승인 카드에서 결정

## API

| 메서드 | 주소 | 설명 |
|---|---|---|
| POST | `/agent` | 업무 도우미. 답변과 사용한 도구를 반환하며, 승인이 필요하면 `pending`을 반환 |
| POST | `/agent/resume` | 승인 대기 작업을 `approve` · `edit` · `reject` |
| POST | `/ask` | 규정 문서 Q&A. 답변과 검색된 조항을 반환 |
| POST | `/chat` | 자유 대화 |
| GET / DELETE | `/chat/{session_id}` (조회는 `/history`) | 대화 기록 조회 · 초기화 |
| GET | `/health` | 상태 확인 |

## 평가 결과

### 검색 (평가셋 v0.4의 검색 문항 35개, k=4)

| 설정 | Hit@4 | MRR | Recall@4 | 문항당 시간 |
|---|---|---|---|---|
| vector (PDF, 머리말 없음) | 89% | 0.80 | 87% | 0.22초 |
| vector + txt · 장 머리말 | 89% | 0.83 | 87% | 0.23초 |
| hybrid | 97% | 0.88 | 95% | 0.20초 |
| **hybrid + rewrite (권장)** | **100%** | **0.93** | **98%** | 1.94초 |
| hybrid + cross-encoder | 100% | 0.97 | 97% | 3.20초 |

### 답변 (45문항, 3회 평균)

| 설정 | 전체 통과율 | 출처 정확도 | 평균 응답 |
|---|---|---|---|
| vector 검색 | 93% | 89% | 3.1초 |
| hybrid + rewrite | 96% | 99% | 4.3초 |

`format` 유형은 hybrid + rewrite에서 100% → 73%로 낮아졌습니다.

### 에이전트 (17문항, 3회 평균)

| 도구 선택 | 승인 통과(최저) | 규칙 통과 | 문항당 시간 |
|---|---|---|---|
| 94% | 100% | 94% | 3.7초 |

### 평가 실행

```bash
uv run python -m evals.retrieval --search hybrid --rewrite rewrite --reranker none --label 이름
uv run python -m evals.run_eval --rag --runs 3 --label 이름     # 유료
uv run python -m evals.agent_eval --runs 3 --label 이름         # 유료
uv run pytest --ignore=tests/test_eval.py
```

## 프로젝트 구조

```
app/
├── main.py         FastAPI 앱
├── routers/        agent · ask · chat · memos
├── graph/          LangGraph 에이전트, 검색 결과 재시도(self_rag)
├── agent/          에이전트 실행, 도구, MCP 연결
├── rag/            문서 로드 · 분할 · 저장 · 검색 · 리랭커
└── mcp_server.py   규정 검색 MCP 서버
prompts/            프롬프트
evals/              평가셋과 채점 코드
tests/              테스트
data/docs/          가상의 취업규칙 문서
step01 ~ step06/    단계별 학습 코드
streamlit_lab/      Streamlit 연습 코드
ui.py               Streamlit 화면
```

## 알려진 한계

- 인증이 없어 직원 번호를 요청 값으로 받습니다. 실제 서비스에 그대로 쓰면 안 됩니다.
- 부서장 승인 흐름은 없습니다.
- 영업일 계산은 공휴일을 반영하지 않습니다.
- 대화 저장 파일을 정리하는 규칙이 없고, 요약 과정에서 내용이 빠질 수 있습니다.
- MCP 서버의 HTTP 모드에는 인증이 없습니다.
