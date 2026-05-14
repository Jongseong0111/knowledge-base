---
id: oom-killer
title: OOM Killer
aliases:
  - Linux OOM killer
  - out of memory killer
  - oom-killer
category: infra
type: concept
parents: []
children: []
related:
  - infra/sigkill-silent-log-pattern
sources:
  - blog/2026-05-14-k8s-좀비-컨테이너
created: 2026-05-14
updated: "2026-05-14"
---

# OOM Killer

## 정의
> Linux 커널이 메모리 부족 상황에서 프로세스를 강제 종료(SIGKILL)하는 메커니즘.

## 왜 존재하는가
시스템 전체가 메모리 고갈로 죽지 않도록 가장 "포기 가능한" 프로세스를 골라 죽인다.

## 어떤 문제를 해결하는가
메모리 부족이 시스템 전체 hang으로 번지는 것을 막는다.

## 핵심 특징
- 죽이면 `dmesg`에 `Out of memory: Killed process ...` 형태의 흔적이 남는다.
- cgroup memory limit 초과 시에도 발동한다 (컨테이너의 memory limit 초과).
- OOM이 없는 SIGKILL의 침묵은 OOM이 아니라 다른 원인(예: GPU 단절로 인한 fault)을 의심하라는 신호 ([[infra/sigkill-silent-log-pattern]]).

## 장점
- 시스템 살리는 마지막 보루.

## 단점 / 트레이드오프
- 어떤 프로세스가 죽을지 사용자 의도와 안 맞을 수 있다 (oom_score_adj로 조정).
- 컨테이너 limit OOM은 노드 dmesg에 안 보이거나 형태가 다를 수 있다 — TBD: 사람 확인.

## 실무 사용 사례
- SIGKILL로 추정되는 종료가 보이면 가장 먼저 노드 `dmesg`에서 OOM을 확인. 깨끗하면 다른 원인을 찾아야 한다.

## 주의할 점
- "흔적 없음"이 곧 "OOM 아님"은 아니다 — 커널 로그 회전이 짧으면 놓칠 수 있다. `journalctl -k`로 더 넓은 시간대를 보아야 한다.

## 관련 개념
- [[infra/sigkill-silent-log-pattern|SIGKILL Silent Log Pattern]]

## 관련 Source
- [[sources/blog/2026-05-14-k8s-좀비-컨테이너]]
