---
id: connection-refused-vs-timeout
title: Probe 실패 모양 — connection refused vs timeout
aliases:
  - probe failure mode
  - connection refused vs timeout
  - probe 실패 분류
category: k8s
type: concept
parents: []
children: []
related:
  - k8s/liveness-probe
  - k8s/readiness-probe
  - k8s/zombie-container
  - language/event-loop-blocking
sources:
  - blog/2026-05-14-k8s-좀비-컨테이너
created: 2026-05-14
updated: "2026-05-14"
---

# Probe 실패 모양 — connection refused vs timeout

## 정의
> K8s probe 실패는 단일 "Probe failed"로 묶이지만, 실패 모양(`connection refused` vs `timeout`)에 따라 봐야 할 레이어가 다르다는 진단 휴리스틱.

## 왜 존재하는가
"실패함"만 보면 가설 공간이 너무 넓다. 실패의 모양을 OS 단의 결론으로 환원하면 가설을 한 단계로 좁힐 수 있다.

## 어떤 문제를 해결하는가
실패 모양을 잘못 분류해서 가설 방향을 헛짚는 시간을 줄인다.

## 핵심 특징
- `connection refused`: 그 포트에 listen하는 프로세스가 없다는 OS 단 결론. 프로세스가 죽었거나, 컨테이너가 아직 안 떴거나, listen 소켓이 닫혔다.
- `timeout`: 포트는 열려 있는데 응답이 안 온다. event loop block, GC pause, 백엔드 의존성 대기, async handler 안의 동기 호출 등이 후보 ([[language/event-loop-blocking]]).
- 좀비 컨테이너에선 init이 죽었으므로 refused가 뜬다 — timeout이 뜨면 그 가설은 처음부터 틀린 방향이다 ([[k8s/zombie-container]]).

## 장점
- 가설 공간을 빠르게 좁힌다.
- 코드를 의심하기 전에 OS 단부터 끊고 가는 진단 흐름을 만든다.

## 단점 / 트레이드오프
- HTTP probe 외 형태(exec, gRPC)는 실패 모양 구분이 더 모호할 수 있다.
- 중간 네트워크(CNI, kube-proxy) 단에서 refused/timeout 모양이 뒤바뀌는 케이스가 있다 — TBD: 사람 확인.

## 실무 사용 사례
- 이번 사고에서 처음엔 "event loop가 막힘"을 가설로 들고 코드 의심을 한참 따라갔다. 다시 events를 봤을 때 `connection refused`가 명확히 박혀 있어서 가설을 OS 단으로 바꿔 좀비 컨테이너까지 도달.

## 주의할 점
- K8s event는 거의 다 "Probe failed"로 찍힌다. 원본 메시지(refused vs timed out)는 event detail로 들어가니, 거기까지 봐야 한다.

## 관련 개념
- [[k8s/liveness-probe|Liveness Probe]]
- [[k8s/readiness-probe|Readiness Probe]]
- [[k8s/zombie-container|Zombie Container]]
- [[language/event-loop-blocking|Event Loop Blocking]]

## 관련 Source
- [[sources/blog/2026-05-14-k8s-좀비-컨테이너]]
