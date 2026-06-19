---
id: multiagent-orchestration
title: 멀티에이전트 오케스트레이션
aliases:
  - Multi-agent Orchestration
  - 멀티 에이전트 오케스트레이션
  - agent orchestration
category: ai
type: concept
parents: []
children: []
related:
  - ai/harness-engineering
sources:
  - conversation/2026-06-18-대화-시작-확인
created: 2026-06-18
updated: "2026-06-19"
---

# 멀티에이전트 오케스트레이션

## 정의
> 각자 역할·능력·서브태스크를 맡은 여러 AI 에이전트를 하나의 공동 목표를 향해 조율하는 것. 큰 작업을 분해해 에이전트들에게 분담시키고 결과를 합친다.

## 주요 토폴로지 (2026)
- **Orchestrator-Worker** — 코디네이터가 알려진 서브태스크를 워커에 분배. 가장 흔함(프로덕션의 ~70%), 단일 책임 지점.
- **Supervisor/Hierarchical** — 상위 조정자가 하위 에이전트를 계층적으로 관리.
- **Sequential Pipeline** — 고정된 선형 단계, 각 단계가 이전 출력에 의존.
- **Fan-out/Fan-in** — 의존 없는 병렬 작업을 흩뿌리고 모음.
- **Dynamic Handoff / Swarm** — 대화 전개에 따라 동적 라우팅, 또는 중앙 통제 없는 peer 에이전트.

## 주의할 점 (트레이드오프)
- **토큰 비용 폭증** — 리서치형 오케스트레이션은 단순 챗 대비 ~15배 토큰. 중앙형은 ~285% 추가 오버헤드.
- **항상 이득은 아님** — Princeton NLP: 같은 도구·컨텍스트를 주면 단일 에이전트가 64% 과제에서 멀티에이전트와 동등하거나 더 나았다. 진짜 분해가 필요할 때만.
- 이들을 묶는 실행 구조 설계가 [[ai/harness-engineering|하네스 엔지니어링]].

## 관련 Source
- [[sources/conversation/2026-06-18-대화-시작-확인]]

## 참고
- beam.ai/agentic-insights/multi-agent-orchestration-patterns-production
- truefoundry.com/blog/what-is-multi-agent-orchestration
