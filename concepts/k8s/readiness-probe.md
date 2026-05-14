---
id: readiness-probe
title: Readiness Probe
aliases:
  - readiness probe
  - 레디니스 프로브
  - readinessProbe
category: k8s
type: concept
parents: []
children: []
related:
  - k8s/liveness-probe
  - k8s/service-endpoint-exclusion
  - k8s/connection-refused-vs-timeout
sources:
  - blog/2026-05-14-k8s-좀비-컨테이너
created: 2026-05-14
updated: "2026-05-14"
---

# Readiness Probe

## 정의
> kubelet이 해당 pod를 Service endpoint에 포함시킬지 결정하기 위한 헬스체크.

## 왜 존재하는가
"떠 있음"과 "트래픽을 받아도 됨"은 별개다. 워밍업 중인 pod, 의존성 미준비 상태, 또는 일시적으로 응답 못 하는 pod이 트래픽을 받지 않도록 게이트가 필요하다.

## 어떤 문제를 해결하는가
일시적 또는 영구적으로 응답 불가한 pod에 클라이언트 트래픽이 가지 않도록 끊는다. 결과적으로 클라이언트 측 timeout 비율이 회복되는 "자가복구처럼 보이는" 현상을 만든다 ([[k8s/service-endpoint-exclusion]]).

## 핵심 특징
- 실패해도 pod를 죽이거나 재시작하지 않는다. endpoint에서만 뺀다.
- liveness보다 더 자주 가볍게 두는 게 일반적.
- 실패 모양 분석은 [[k8s/connection-refused-vs-timeout]] 참조.

## 장점
- pod 일부 장애에 대해 클러스터 전체 트래픽이 자동으로 우회 → 회복까지의 사용자 영향 최소화.
- "트래픽 우회"라는 회복 액션이 "재시작"보다 비용이 낮다.

## 단점 / 트레이드오프
- 한 pod이 endpoint에서 빠지면 클라이언트 측 timeout 비율이 0%로 떨어지면서 "자가복구"로 착시될 수 있다. 실제로는 그 pod이 죽은 상태다 ([[k8s/service-endpoint-exclusion]]).
- 다른 replica가 트래픽을 더 받게 되므로 capacity 여유가 없으면 cascading failure 위험.

## 실무 사용 사례
- 컨테이너 부팅 후 모델 로드가 끝나기 전까지 endpoint에서 제외.
- 의존하는 DB/캐시가 응답 못 하면 endpoint에서 자가 제외.

## 주의할 점
- 알람은 클라이언트 측 timeout 비율만 보면 안 된다. "endpoint에서 빠진 pod이 있다" 자체를 신호로 잡아야 한다.
- liveness보다 readiness가 먼저 실패하는 경우가 많으므로, readiness가 거짓 음성으로 빠지지 않도록 임계를 조정.

## 관련 개념
- [[k8s/liveness-probe|Liveness Probe]]
- [[k8s/service-endpoint-exclusion|Service Endpoint 제외]]
- [[k8s/connection-refused-vs-timeout|connection refused vs timeout]]

## 관련 Source
- [[sources/blog/2026-05-14-k8s-좀비-컨테이너]]
