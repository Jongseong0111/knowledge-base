---
id: container-init-process
title: Container Init Process
aliases:
  - container PID 1
  - 컨테이너 init 프로세스
category: k8s
type: concept
parents: []
children: []
related:
  - k8s/containerd
  - k8s/zombie-container
  - infra/pid-namespace-files
sources:
  - blog/2026-05-14-k8s-좀비-컨테이너
created: 2026-05-14
updated: "2026-05-14"
---

# Container Init Process

## 정의
> 컨테이너 안에서 PID 1로 동작하는 첫 프로세스. 그 컨테이너의 사실상 lifecycle 주체.

## 왜 존재하는가
컨테이너는 namespace 묶음에 불과하다. 그 묶음을 "프로세스 트리"로 만들어 주는 게 init 프로세스다.

## 어떤 문제를 해결하는가
컨테이너 안에서 자식 프로세스를 reap하고, 시그널을 받아 정리하는 표준 PID 1의 역할을 한다.

## 핵심 특징
- init 프로세스가 죽으면 컨테이너 namespace는 정리되어야 한다.
- `/proc/<init_pid>/ns/*` 파일이 없으면 그 PID는 더 이상 살아있지 않다 ([[infra/pid-namespace-files]]).
- 그럼에도 런타임이 종료를 보고하지 못하면 좀비 상태가 된다 ([[k8s/zombie-container]]).

## 장점
- 컨테이너 lifecycle을 1개의 root 프로세스로 환원한다.

## 단점 / 트레이드오프
- 앱이 PID 1으로 직접 뜨면 시그널 처리/zombie reap 책임이 앱 코드에 떨어진다. `tini` 같은 init shim을 쓰는 패턴이 일반적이다.
- TBD: 사람 확인 — tini/dumb-init 사용 권장 경계.

## 실무 사용 사례
- 좀비 컨테이너 진단 시 `kubectl exec` → `/proc/<init_pid>/ns/ipc: No such file or directory` 형태로 init 부재가 드러나는 케이스.

## 주의할 점
- 컨테이너의 "건강"을 init 프로세스의 PID 존재로 봐야 한다. 런타임 보고만 보면 좀비를 놓친다.

## 관련 개념
- [[k8s/containerd|containerd]]
- [[k8s/zombie-container|Zombie Container]]
- [[infra/pid-namespace-files|/proc/<pid>/ns/*]]

## 관련 Source
- [[sources/blog/2026-05-14-k8s-좀비-컨테이너]]
