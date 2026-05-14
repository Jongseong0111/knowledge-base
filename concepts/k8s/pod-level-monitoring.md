---
id: pod-level-monitoring
title: Pod 단위 Monitoring
aliases:
  - pod-level metrics
  - per-pod latency monitoring
category: k8s
type: concept
parents: []
children: []
related:
  - distributed-systems/p95-latency
  - k8s/service-endpoint-exclusion
sources:
  - blog/2026-05-14-k8s-좀비-컨테이너
created: 2026-05-14
updated: "2026-05-14"
---

# Pod 단위 Monitoring

## 정의
> 클러스터/서비스 평균이 아닌 pod 단위로 latency, 에러율, throughput을 측정해서 단일 pod 장애가 평균에 묻히는 것을 막는 모니터링 전략.

## 왜 존재하는가
N개 replica 중 1개에서만 발생하는 장애는 클라이언트 측 평균에서 1/N로 희석되어 보인다. SLO를 클라이언트 평균으로만 잡으면 발견이 늦다.

## 어떤 문제를 해결하는가
"전체의 4-5% timeout" 같은 신호가 사실은 "1 pod 100% timeout × 8 replica"였다는 것을 즉시 보이게 한다.

## 핵심 특징
- 각 pod에 label을 박아 histogram을 따로 모은다.
- `histogram_quantile`을 pod label 위에서 계산하면 pod별 p95가 나온다.
- pod이 endpoint에서 빠지면 그 pod의 metric은 사라지는데, 그 사라짐 자체가 신호다 ([[k8s/service-endpoint-exclusion]]).

## 장점
- 단일 pod 장애를 며칠이 아니라 분 단위로 감지할 수 있다.
- 좀비 컨테이너처럼 restartCount에 안 잡히는 장애도 latency 측에서 잡힐 수 있다.

## 단점 / 트레이드오프
- Cardinality 비용: pod 수가 많으면 metric 시리즈 수가 폭발한다.
- 짧은 수명의 pod이 많으면 시리즈 churn으로 storage/query 비용이 오른다.

## 실무 사용 사례
- TBD: 사람 확인 — pod 단위 latency를 Prometheus + label로 보는 것과 OTel trace 기반으로 보는 것의 비용 비교.
- 이번 사고에서 pod 단위 metric이 있었다면 며칠 전부터 잡혔을 거라는 회고.

## 주의할 점
- 클라이언트 측 평균만 보지 말 것.
- "endpoint에서 빠진 pod 수"를 별도 알람으로 두면 cardinality 비용 없이 단일 pod 장애를 잡을 수 있다.

## 관련 개념
- [[distributed-systems/p95-latency|P95 Latency]]
- [[k8s/service-endpoint-exclusion|Service Endpoint 제외]]

## 관련 Source
- [[sources/blog/2026-05-14-k8s-좀비-컨테이너]]
