# 👋 Backend & AI Agent Developer, 배용호입니다.

데이터를 기반으로 성능 병목을 찾고 개선하는 백엔드 개발자입니다.  
Node.js/TypeScript와 Spring Boot 기반 서버를 개발하며, 비동기 처리, 캐싱, WebSocket 안정화, Docker 기반 배포 자동화 경험이 있습니다.

최근에는 LangChain, Spring AI, Vector DB, Prometheus/Grafana를 활용해  
AI Agent가 실제 서비스와 운영 환경에서 안정적으로 동작하는 백엔드 구조를 설계하고 있습니다.

<br>

## 🔍 Focus

- AI Agent / RAG / Function Calling 기반 백엔드 구조 설계
- WebSocket, 캐싱, 비동기 처리를 활용한 성능 최적화
- Prometheus, Grafana, Loki 기반 관측 가능성
- Docker, Nginx, GitHub Actions 기반 배포 자동화

<br>

## 🛠️ Tech Stack

- **Backend:** Node.js, TypeScript, Express, Java, Spring Boot
- **AI / Agent:** LangChain, Spring AI, Gemini API, Function Calling, RAG
- **Data:** MySQL, Redis, PGVector, Upstash Vector DB
- **Infra & Observability:** Docker, Docker Compose, Nginx, GitHub Actions, Prometheus, Grafana, Loki
- **Collaboration:** Git, GitHub, Slack, Notion

<br>

## 📌 Highlights

- ChatService 평균 응답 시간 **1954ms → 1601ms** 개선
- SafetyModerator 최적화로 평균 응답 시간 **3970ms → 2910ms** 단축
- 장기 대화 메모리 구조 개선으로 500턴 기준 토큰 사용량 **63% 절감**
- Docker 이미지 크기 **728MB → 323MB** 감소
- Docker 재빌드 시간 **83초 → 1.2초** 단축

<br>

## 🚀 Featured Projects

| Project | Description | Key Contributions |
| :--- | :--- | :--- |
| 🌿 **Leafy – AI 정서 지원 Agent System** | AR 반려식물과 AI 대화 시스템을 결합한 HCI 기반 정서 지원 서비스 | AgentRouter, SafetyModerator, Redis + Vector DB 기반 하이브리드 메모리, WebSocket 안정화 |
| 🤖 **AI Home Server Monitoring Agent** | Prometheus/Loki/RAG 기반 서버 장애 원인 분석 및 대응 가이드 생성 Agent | ReAct 기반 도구 호출, PGVector RAG, Playbook 기반 안전 실행, Discord 승인 워크플로우 |
| 🖥️ **Home Server & DevOps Platform** | 유휴 노트북 기반 온프레미스 Docker 서버 및 CI/CD 운영 환경 | Ubuntu Server, Docker Compose, Nginx Reverse Proxy, GitHub Actions 배포 자동화 |

<br>

## 🌿 Main Project: Leafy

AI 정서 지원 서비스의 백엔드와 Agent 파이프라인을 설계했습니다.

- AgentRouter를 통해 공감, 자기성찰, 행동 제안 흐름 분리
- SafetyModerator를 별도 검토 단계로 구성해 응답 안정성 강화
- Redis 단기 기억과 Vector DB 장기 기억을 분리한 하이브리드 메모리 구조 설계
- WebSocket heartbeat, Nginx Upgrade 설정, room-state snapshot으로 연결 안정화
- Docker, Nginx, GitHub Actions 기반 배포 자동화

[Repository][leafy-repo]

<br>

## 🤖 Main Project: AI Home Server Monitoring Agent

홈서버 장애 알림을 ReAct 기반으로 분석하고, Discord로 원인과 대응 가이드를 제공하는 AI 모니터링 에이전트입니다.

- Alertmanager Webhook 수신 후 비동기 분석 파이프라인 실행
- Prometheus 메트릭, Loki 로그, PGVector RAG를 조합한 장애 원인 분석
- Playbook 기반으로 LLM의 임의 운영 변경 제한
- Discord 승인 워크플로우를 통한 운영 조치 안전성 확보
- Docker 빌드 파이프라인 최적화

<br>

## 📫 Contact

- **Email:** dyddyd134@naver.com
- **GitHub:** [github.com/YonghoBae](https://github.com/YonghoBae)
- **Blog:** [Ohgnoy Blog](https://ohgnoy-digitalgarden.vercel.app/)

<br>

---

[leafy-repo]: https://github.com/innerecho/api
