---
id: service-endpoint-exclusion
title: Service Endpoint 제외 (Readiness 실패 시)
aliases:
  - endpoint eviction
  - endpoint slice removal
  - readiness 실패로 endpoint에서 빠짐
category: k8s
type: concept
parents: []
children: []
related:
  - k8s/readiness-probe
  - k8s/pod-level-monitoring
sources:
  - blog/2026-05-14-k8s-좀비-컨테이너
created: 2026-05-14
updated: "2026-05-14"
---

# Service Endpoint 제외 (Readiness 실패 시)

## 정의
> readiness probe가 실패한 pod은 Service의 endpoint(또는 EndpointSlice)에서 자동으로 제거되어 클라이언트 트래픽이 그쪽으로 더 이상 가지 않게 되는 동작.

## 왜 존재하는가
일부 pod이 응답할 수 없을 때, 클라이언트가 그것을 모르고 계속 트래픽을 보내면 사용자 응답 실패가 늘어난다. 트래픽을 받을 만한 pod만 endpoint에 두는 자동 게이트가 필요하다.

## 어떤 문제를 해결하는가
부분 장애가 사용자 응답 실패로 전파되는 것을 줄인다. 동시에, 죽은 pod이 클라이언트 측 metric에서 사라지므로 "자가복구처럼" 보이는 착시를 만든다.

## 핵심 특징
- readiness 실패가 일정 임계를 넘으면 pod이 endpoint에서 제외된다.
- Pod 자체는 죽거나 재시작되지 않는다 (그건 liveness 실패의 일이다).
- 클라이언트가 보는 timeout 비율은 갑자기 0%로 떨어질 수 있다 — 트래픽이 정상 pod로만 흐르기 때문.

## 장점
- 사용자 영향을 자동으로 최소화한다.
- 트래픽 우회는 재시작보다 비용이 낮다.

## 단점 / 트레이드오프
- 클라이언트 metric을 단독으로 보면 "회복됐다"고 오해할 수 있다 — 실제로는 죽은 pod이 빠진 것뿐.
- 다른 replica로 부하가 몰리므로 capacity 여유가 없으면 cascading failure.
- "pod이 endpoint에서 빠진 채로 남아있다"는 별도 신호가 필요하다.

## 실무 사용 사례
- AI 추론 서비스에서 8 replica 중 1 pod이 좀비 상태가 되자 endpoint에서 빠지면서 클라이언트의 4-5% timeout이 0%로 떨어진 케이스 (이 source).

## 주의할 점
- "timeout이 사라진 시점"과 "한 pod이 이상해진 시점"이 일치하면 그건 회복이 아니라 격리다. 알람을 별도로 분리해서 봐야 한다.
- Pod 단위 metric이 없으면 이 격리가 만든 손실(capacity 1/N 사라짐)을 못 본다.

## 관련 개념
- [[k8s/readiness-probe|Readiness Probe]]
- [[k8s/pod-level-monitoring|Pod 단위 Monitoring]]

## 관련 Source
- [[sources/blog/2026-05-14-k8s-좀비-컨테이너]]
