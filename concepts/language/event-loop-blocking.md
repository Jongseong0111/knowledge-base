---
id: event-loop-blocking
title: Event Loop Blocking (Python async)
aliases:
  - asyncio event loop blocking
  - 동기 호출로 event loop 점유
  - sync call in async handler
category: language
type: concept
parents: []
children: []
related:
  - k8s/liveness-probe
  - k8s/connection-refused-vs-timeout
sources:
  - blog/2026-05-14-k8s-좀비-컨테이너
created: 2026-05-14
updated: "2026-05-14"
---

# Event Loop Blocking (Python async)

## 정의
> async event loop를 돌리는 단일 스레드 위에서 동기 호출(예: `requests.get`)이 점유되어, 다른 async 핸들러(예: `/healthz`)가 응답할 수 없게 되는 상태.

## 왜 존재하는가
Python asyncio는 단일 스레드 cooperative scheduling이다. 한 코루틴이 동기 호출로 스레드를 잡으면 그동안 어떤 다른 코루틴도 실행되지 않는다.

## 어떤 문제를 해결하는가
(N/A — 장애 모드)

## 핵심 특징
- 증상: 다른 핸들러가 timeout으로 떨어진다 ([[k8s/connection-refused-vs-timeout]]에서 `timeout` 쪽).
- liveness/readiness probe가 timeout으로 실패한다 — `connection refused`가 아니라 `timeout`이어야 이 가설이 맞는다.
- 해결: 동기 호출을 `asyncio.to_thread` / executor / 비동기 클라이언트(`aiohttp`, `httpx.AsyncClient`)로 옮긴다.

## 장점
(N/A)

## 단점 / 트레이드오프
- 라이브러리 전환 비용 (sync → async).
- thread pool로 옮기면 GIL 경합과 thread 수 한계가 새 트레이드오프로 등장.

## 실무 사용 사례
- AI 추론 핸들러에 외부 이미지 다운로드 같은 동기 호출이 박혀 있을 때 트래픽 급증 구간에서 healthz가 굶어 liveness가 timeout으로 실패.
- 이 source에서는 처음에 이 가설을 따라갔으나, 실패 모양이 `connection refused`였기 때문에 가설이 오답이었다 — 가설 검증의 좋은 사례.

## 주의할 점
- 가설을 들기 전에 실패 모양을 먼저 본다. `timeout`이면 이 가설이 후보지만, `connection refused`면 OS 단(프로세스 부재) 문제다.

## 관련 개념
- [[k8s/liveness-probe|Liveness Probe]]
- [[k8s/connection-refused-vs-timeout|connection refused vs timeout]]

## 관련 Source
- [[sources/blog/2026-05-14-k8s-좀비-컨테이너]]
