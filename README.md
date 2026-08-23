# 배용호 (Bae Yongho) · Backend / AI Agent

**모델의 비결정적 출력을 코드·권한·검증으로 통제하는 백엔드를 만듭니다.**

판단은 모델에 맡기고 계산·권한·상태 판정은 코드에 두는 구조를 설계합니다.
바꾸기 전에 측정하고, 뒤집은 결정은 근거와 함께 기록합니다.

<br>

## 🔍 Focus

- LLM 출력을 신뢰하지 않고 검증하는 구조 — 출처 대조, 권한 재확인, 도구 호출 상한
- Agent 실행 환경과 데이터 접근 계층의 분리 (조회 API 계약, 권한 적용 조회)
- 측정 기반 설계 판단 — 코퍼스와 회귀 테스트로 방식을 비교한 뒤 결정
- Docker · Nginx · Jenkins · GitHub Actions 기반 배포와 관측

<br>

## 🚀 Projects

| Project | 무엇 | 내가 한 것 |
| :--- | :--- | :--- |
| [**LLM Wiki 및 일정 관리**](https://github.com/YonghoBae/ajt-llm-wiki) (6인 팀)<br>`SSAFY GitLab 미러` | 사내 문서를 위키로 변환하고 권한 범위 안에서 답하는 AI 시스템 | 편집 에이전트 런타임·도구, 일정 추출, 챗봇, AI–Spring 조회 계약 |
| [**AgentTrace**](https://github.com/finalyongoh/agenttrace) | 저장소 변경을 수집해 근거를 찾고 위험·후속 작업을 뽑아내는 LangGraph 분석 파이프라인 (11 노드) | 단독 설계·구현 (138 commits). LLM 없이 규칙으로 흐름을 먼저 검증하고 분석 노드만 교체 가능하게 설계 |
| **AgentHub** (2인 팀) · [backend](https://github.com/finalyongoh/agenthub-backend) · [frontend](https://github.com/finalyongoh/agenthub-frontend) · [docs](https://github.com/finalyongoh/docs) | AI Agent 오픈소스를 탐색·비교하는 커뮤니티 서비스 | 저장소 수집·동기화, AgentTrace 연동 (온디맨드 트리거·콜백 수신·조회 API·pgvector). 설계 산출물 11종과 그 검토·재검 하네스 단독 |
| [**AI Home Server Monitoring Agent**](https://github.com/YonghoBae/monitoring-agent) | Prometheus·Loki·RAG로 장애 원인을 분석해 Discord로 대응 가이드 제공 | ReAct 파이프라인, Playbook 승인 흐름, LLM-as-a-Judge 평가 하네스 |
| [**Leafy**](https://github.com/InnerEcho/API) (3인 팀) | AR 반려식물과 AI 대화를 결합한 정서 지원 서비스 | 팀장 · 백엔드 전반 · Agent 파이프라인 · WebSocket 안정화 |

<br>

## 📌 Selected Results

- **판정 기준 불일치 제거** — 같은 문서 처리에 필요한 모델 호출 **40회 → 12회**, 4회 연속 실패했던 16,846자 문서 3분 54초 성공
- **근거 검증 자동화** — 위키 각주 616개 전부 위치 확보, 613개 원문 일치를 기계 판정으로 확인
- **한국어 검색 교정** — 2글자 단위 n-gram 색인으로 정답셋 40개 질의 상위 5건 재현율 **0.33 → 0.60**
- **컨텍스트 비용 절감** — Redis 단기 + Vector DB 장기 하이브리드 메모리로 500턴 기준 **63% 절감**
- **빌드 파이프라인 최적화** — 이미지 **728MB → 323MB**, 캐시 재빌드 **83초 → 1.2초**

<br>

## 🧪 Also here

- [htcondor-cluster-automation](https://github.com/YonghoBae/htcondor-cluster-automation) — Vagrant·Ansible로 HTCondor 클러스터(마스터 1 + 워커 2)를 코드로 구축하고 분산 작업까지 검증
- [digitalgarden](https://github.com/YonghoBae/digitalgarden) · [ohgnoy](https://github.com/YonghoBae/ohgnoy) — 기술 블로그와 그 백엔드
- 우아한테크코스 프리코스 — [java-lotto-8](https://github.com/YonghoBae/java-lotto-8) 외 6개. 원시값 포장·불변 컬렉션·TDD 사이클 훈련

<br>

## 🛠️ Tech Stack

- **Backend:** Java, Spring Boot, Node.js, TypeScript, Express, FastAPI
- **AI / Agent:** LangGraph, LangChain, deepagents, MCP, Spring AI, Function Calling, RAG
- **Data:** MySQL, Redis, PGVector, Upstash Vector DB
- **Infra & Observability:** Docker, Nginx, Jenkins, GitHub Actions, Prometheus, Grafana, Loki, LangSmith
- **Collaboration:** Git, Jira, Notion, Slack

<br>

## 📫 Contact

- **Portfolio:** [프로젝트 상세 (Notion)](https://wealthy-glue-a8d.notion.site/3793bf6b7ea981c798d0d5b193cc87ac)
- **Email:** dyddyd134@naver.com
- **Blog:** [ohgnoy-digitalgarden.vercel.app](https://ohgnoy-digitalgarden.vercel.app/)
