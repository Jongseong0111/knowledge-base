---
id: liveness-probe
title: Liveness Probe
aliases:
  - liveness probe
  - 라이브니스 프로브
  - livenessProbe
category: k8s
type: concept
parents: []
children: []
related:
  - k8s/readiness-probe
  - k8s/connection-refused-vs-timeout
  - k8s/zombie-container
sources:
  - blog/2026-05-14-k8s-좀비-컨테이너
created: 2026-05-14
updated: "2026-05-14"
---

# Liveness Probe

## 정의
> kubelet이 컨테이너를 죽이고 재시작할지 결정하기 위해 주기적으로 호출하는 헬스체크.

## 왜 존재하는가
프로세스가 떠 있다고 해서 일을 하는 건 아니다 (deadlock, hang, event loop block 등). 외부 신호로 "응답 가능 상태"를 확인하고, 아니면 재시작이라는 회복 동작을 자동으로 걸기 위해 존재한다.

## 어떤 문제를 해결하는가
응답하지 못하는 컨테이너를 사람이 알아채기 전에 자동으로 회복(=kill + restart)한다.

## 핵심 특징
- 실패하면 kubelet이 컨테이너 종료를 시도 → 성공하면 restartCount 증가.
- HTTP, TCP, exec 형태가 있다.
- 실패 모양(timeout vs connection refused)에 따라 추정할 원인이 다르다 ([[k8s/connection-refused-vs-timeout]]).

## 장점
- 자동 회복 루프를 표준화한다.
- 코드 안에 셀프체크를 박지 않고도 외부에서 강제할 수 있다.

## 단점 / 트레이드오프
- 너무 엄격하면 GC pause, slow startup 같은 정당한 일시 hang에서 restart 폭주를 일으킨다 → readiness만으로 충분한 경우가 많다.
- 좀비 컨테이너처럼 init 프로세스가 이미 죽었으면 liveness가 아무리 죽이라고 해도 의미가 없다 ([[k8s/zombie-container]]).
- `initialDelaySeconds`, `failureThreshold` 미세조정에 시간이 든다.

## 실무 사용 사례
- 동기 호출로 핸들러가 막혀 healthz가 응답 못 할 때 restart해 회복.
- TBD: 사람 확인 — 추론 서비스에서 liveness보다 readiness 위주로 운영하는 패턴 권장 사례

## 주의할 점
- 가설을 세울 때 probe 실패 메시지를 그냥 "Probe failed"로 뭉쳐 읽지 말고, 실패 모양까지 봐야 한다 ([[k8s/connection-refused-vs-timeout]]).
- liveness가 죽이려는 동안 readiness도 같이 실패하고 있는지 보아야 한다. readiness 실패는 endpoint에서 빠지는 효과가 더 빠르다.

## 관련 개념
- [[k8s/readiness-probe|Readiness Probe]]
- [[k8s/connection-refused-vs-timeout|connection refused vs timeout]]
- [[k8s/zombie-container|Zombie Container]]

## 관련 Source
- [[sources/blog/2026-05-14-k8s-좀비-컨테이너]]
