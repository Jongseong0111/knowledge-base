---
id: p95-latency
title: P95 Latency
aliases:
  - p95 latency
  - 95th percentile latency
  - tail latency p95
category: distributed-systems
type: concept
parents: []
children: []
related:
  - k8s/pod-level-monitoring
sources:
  - blog/2026-05-14-k8s-좀비-컨테이너
created: 2026-05-14
updated: "2026-05-14"
---

# P95 Latency

## 정의
> 요청 latency의 95번째 백분위수. 95%의 요청이 이 값 이하로 처리되었음을 의미하며, tail latency 추적의 표준 지표.

## 왜 존재하는가
평균은 이상치에 둔감하다. 사용자 경험은 평균이 아니라 꼬리에서 결정되는 경우가 많다 — p95/p99는 그 꼬리를 직접 본다.

## 어떤 문제를 해결하는가
"대다수는 빠른데 일부가 느린" 상황을 평균으로는 못 봐서 SLO 위반을 놓치는 문제를 해결한다.

## 핵심 특징
- 보통 histogram 기반으로 계산 (`histogram_quantile` 함수).
- 시간 윈도우(1m, 5m, 1h 등)에 따라 의미가 다르다.
- 분포에 따라 평균보다 훨씬 크다 — long tail이 있는 시스템에선 평균은 사실상 무의미하다.

## 장점
- 사용자 영향을 가까이서 반영한다.
- 알람 임계로 쓰기 좋다.

## 단점 / 트레이드오프
- N개 replica 평균 p95는 단일 replica 장애를 1/N로 희석한다 ([[k8s/pod-level-monitoring]]).
- Histogram bucket 정확도에 결과가 민감하다.

## 실무 사용 사례
- AI 추론 서비스에서 p95 latency가 평소의 2배 이상 튀는 알람이 이번 사고의 첫 신호였다.

## 주의할 점
- 클러스터 평균 p95만 보지 말 것. pod 단위 p95까지 가야 단일 pod 장애가 보인다.
- p95가 안정적이어도 p99/p99.9가 망가질 수 있다 — 분포 추적이 필요하면 여러 백분위수를 같이.

## 관련 개념
- [[k8s/pod-level-monitoring|Pod 단위 Monitoring]]

## 관련 Source
- [[sources/blog/2026-05-14-k8s-좀비-컨테이너]]
