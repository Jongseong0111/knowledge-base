---
id: sigkill-silent-log-pattern
title: SIGKILL Silent Log Pattern
aliases:
  - silent SIGKILL
  - 침묵 종료 패턴
  - 로그가 그냥 끊김
category: infra
type: concept
parents: []
children: []
related:
  - infra/oom-killer
  - k8s/zombie-container
sources:
  - blog/2026-05-14-k8s-좀비-컨테이너
created: 2026-05-14
updated: "2026-05-14"
---

# SIGKILL Silent Log Pattern

## 정의
> 애플리케이션 로그가 예외도, graceful shutdown 메시지도, "Killed" 출력도 없이 한 줄에서 그냥 끊긴 패턴. 보통 SIGKILL 외엔 이 침묵을 만들지 못한다는 진단 휴리스틱.

## 왜 존재하는가
SIGKILL은 핸들러를 실행할 기회를 주지 않고 프로세스를 즉시 종료한다. 따라서 자기 자신은 어떤 마지막 로그도 못 남긴다.

## 어떤 문제를 해결하는가
"왜 죽었는지"의 가설 공간을 좁힌다. 침묵 = SIGKILL → OOM, OOM-killer, 외부 강제 종료, 또는 하드웨어 fault로 인한 강제 종료(GPU PCIe 단절 등).

## 핵심 특징
- Python `try/except`, signal handler, atexit 등 어떤 후크도 안 돌고 끝남.
- 마지막 stdout 줄이 평범한 INFO/DEBUG에서 멈춰 있음.
- 다음 단계: 노드 `dmesg`/`journalctl -k`에서 OOM 또는 다른 강제 종료 흔적 확인.

## 장점
- 가설을 코드 버그에서 외부 강제 종료로 빠르게 옮긴다.

## 단점 / 트레이드오프
- stdout 버퍼링이 줄단위가 아니면 마지막 줄이 잘려 보일 수 있어 신호가 흐려진다.
- 어떤 fault는 시그널 없이 프로세스를 hang시키기도 한다 — 그 경우엔 침묵이 SIGKILL이 아니라 freeze일 수 있다.

## 실무 사용 사례
- 이번 사고에서 마지막 로그가 평범한 `INFO | Downloading image from: ...`에서 그냥 끊긴 게 GPU SIGKILL의 첫 신호였다.

## 주의할 점
- dmesg가 깨끗해도 SIGKILL이 아니라고 단정할 수 없다 — 하드웨어 fault 중에는 kernel 흔적이 안 남는 클래스가 있다.

## 관련 개념
- [[infra/oom-killer|OOM Killer]]
- [[k8s/zombie-container|Zombie Container]]

## 관련 Source
- [[sources/blog/2026-05-14-k8s-좀비-컨테이너]]
