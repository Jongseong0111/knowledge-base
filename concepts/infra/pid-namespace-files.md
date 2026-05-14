---
id: pid-namespace-files
title: /proc/<pid>/ns/* 파일
aliases:
  - PID namespace files
  - /proc/PID/ns
  - namespace 파일 부재 신호
category: infra
type: concept
parents: []
children: []
related:
  - k8s/container-init-process
  - k8s/zombie-container
sources:
  - blog/2026-05-14-k8s-좀비-컨테이너
created: 2026-05-14
updated: "2026-05-14"
---

# /proc/<pid>/ns/* 파일

## 정의
> Linux에서 특정 PID가 어떤 namespace(ipc, net, mnt, pid 등)에 속해 있는지를 노출하는 procfs 가상 파일.

## 왜 존재하는가
컨테이너는 곧 namespace의 묶음이다. 특정 PID가 어떤 namespace에 들어 있는지를 OS 표준 방식으로 들여다보기 위함.

## 어떤 문제를 해결하는가
컨테이너 안 진입(`nsenter`, `kubectl exec`)이 가능한지를 결정한다. 파일이 사라지면 그 PID는 더 이상 존재하지 않는다.

## 핵심 특징
- 정상 PID라면 `/proc/<pid>/ns/ipc`, `/proc/<pid>/ns/net` 등이 모두 존재해야 한다.
- "No such file or directory"는 그 PID가 죽었다는 OS 단 결론.
- `kubectl exec`는 내부적으로 init PID의 namespace로 들어가므로, namespace 파일이 없으면 exec 자체가 실패한다.

## 장점
- 컨테이너 런타임의 보고와 별개의 OS 단 사실을 알려준다.
- 좀비 컨테이너를 판별하는 결정적 신호 ([[k8s/zombie-container]]).

## 단점 / 트레이드오프
- 노드 SSH 권한이 있어야 직접 확인 가능. K8s만으로는 보기 어려움.

## 실무 사용 사례
- `kubectl exec` 실패가 `failed to open /proc/<pid>/ns/ipc: No such file or directory`이면 좀비 상태로 진단 분기.

## 주의할 점
- procfs는 가상 파일이라 cache가 없다 — 본 그 시점의 사실이다.

## 관련 개념
- [[k8s/container-init-process|Container Init Process]]
- [[k8s/zombie-container|Zombie Container]]

## 관련 Source
- [[sources/blog/2026-05-14-k8s-좀비-컨테이너]]
