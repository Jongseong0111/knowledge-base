---
id: containerd
title: containerd
aliases:
  - containerd CRI
  - container runtime
category: k8s
type: concept
parents: []
children:
  - k8s/zombie-container
related:
  - k8s/pod-restart-count
  - k8s/container-init-process
sources:
  - blog/2026-05-14-k8s-좀비-컨테이너
created: 2026-05-14
updated: "2026-05-14"
---

# containerd

## 정의
> Kubernetes가 CRI를 통해 사용하는 컨테이너 런타임. 컨테이너의 lifecycle(시작/실행/종료/정리)을 관리하고 kubelet에 상태를 보고한다.

## 왜 존재하는가
kubelet이 OS 단의 모든 작업을 직접 하지 않도록, 런타임을 표준 인터페이스(CRI) 뒤에 둔다.

## 어떤 문제를 해결하는가
컨테이너 생명주기 관리와 kubelet의 분리. 동시에 — 이번 사고처럼 — 런타임이 종료를 보고하지 못하면 kubelet도 모른다는 결합 면도 만든다.

## 핵심 특징
- containerd 자체는 kubelet과 별개의 데몬. shim 프로세스가 각 컨테이너의 lifecycle을 들고 있다.
- 컨테이너의 init 프로세스가 죽으면 정상적으로는 shim이 이를 잡아 종료를 보고해야 한다.
- 보고가 실패/누락되면 [[k8s/zombie-container|zombie container]] 상태가 만들어진다.

## 장점
- 표준 CRI 구현으로 K8s에서 사실상 기본.

## 단점 / 트레이드오프
- 런타임이 stuck이면 kubelet 단의 자동 회복이 안 걸린다. 사람이 force delete해야 한다.
- TBD: 사람 확인 — shim hang으로 인한 좀비화의 알려진 패턴/버그 트래커

## 실무 사용 사례
- TBD: 사람 확인 — containerd 버전별 알려진 termination reporting 이슈, GPU 컨텍스트와의 상호작용

## 주의할 점
- 컨테이너가 "running"으로 보이더라도 그건 containerd 보고에 불과하다. 진짜 OS 단 상태를 보려면 `/proc/<pid>/ns/*` 같은 신호가 필요하다 ([[infra/pid-namespace-files]]).

## 관련 개념
- [[k8s/zombie-container|Zombie Container]]
- [[k8s/pod-restart-count|restartCount]]
- [[k8s/container-init-process|Container Init Process]]

## 관련 Source
- [[sources/blog/2026-05-14-k8s-좀비-컨테이너]]
