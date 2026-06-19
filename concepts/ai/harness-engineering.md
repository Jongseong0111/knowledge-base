---
id: harness-engineering
title: 하네스 엔지니어링
aliases:
  - Harness Engineering
  - agent harness
  - 에이전트 하네스
category: ai
type: concept
parents: []
children: []
related:
  - ai/multiagent-orchestration
sources:
  - conversation/2026-06-18-대화-시작-확인
created: 2026-06-18
updated: "2026-06-19"
---

# 하네스 엔지니어링

## 정의
> AI 에이전트에서 **모델을 제외한 나머지 전부**(Agent = Model + Harness)를 설계하는 일. 모델의 제안을 검증·인가·실행·기록하는 결정론적 런타임 층을 만드는 분야.

## 무엇을 포함하나
- **도구 연결** — 모델이 호출할 외부 툴/API.
- **컨텍스트 관리** — 매 스텝 어떤 정보를 넣을지 결정.
- **메모리** — 세션 간 상태 유지.
- **권한·가드레일** — 허용 행동 제한, 위험 동작 차단(feedforward 제어).
- **검증·센서** — 결과 확인 + 자기교정 피드백(feedback 제어).
- **비용 한도·관측성(로깅)** — 실행 기록과 한도.

## 왜 중요한가
- "좋은 모델 + 나쁜 하네스" 보다 "괜찮은 모델 + 훌륭한 하네스"가 낫다.
- LangChain 사례: 모델은 그대로 두고 하네스만 바꿔 코딩 에이전트 벤치 순위가 #30 → #5 로 상승.

## 관련 개념
- [[ai/multiagent-orchestration|멀티에이전트 오케스트레이션]] — 여러 에이전트를 묶는 상위 구조.

## 관련 Source
- [[sources/conversation/2026-06-18-대화-시작-확인]]

## 참고
- martinfowler.com/articles/harness-engineering.html
- langchain.com/blog/the-anatomy-of-an-agent-harness
