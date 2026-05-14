---
id: zombie-container
title: Zombie Container
aliases:
  - 좀비 컨테이너
  - zombie pod
category: k8s
type: concept
parents:
  - k8s/containerd
children: []
related:
  - k8s/pod-restart-count
  - k8s/liveness-probe
  - k8s/readiness-probe
  - k8s/container-init-process
  - infra/pid-namespace-files
  - infra/nvidia-driver-gpu-fault
sources:
  - blog/2026-05-14-k8s-좀비-컨테이너
created: 2026-05-14
updated: "2026-05-14"
---

# Zombie Container

## 정의
> 컨테이너 안의 init 프로세스는 죽었지만 컨테이너 런타임(containerd 등)이 종료를 인지/정리하지 못해 K8s 입장에선 `running`으로 보이는 상태.

## 왜 존재하는가
컨테이너의 "살아있음"은 두 층의 합의로 결정된다. (1) 커널 안의 실제 프로세스/namespace 상태, (2) 런타임이 컨트롤 플레인에 보고한 상태. 이 두 층이 갈라지면 살아있지 않은데 살아있다고 보고되는 구간이 생긴다.

## 어떤 문제를 해결하는가
이 상태 자체는 해결책이 아니라 진단해야 할 사고 모드다. 이 사고에선 GPU hard-fail로 init 프로세스가 SIGKILL돼서 죽었는데 containerd가 정리에 실패해 발생했다.

## 핵심 특징
- `restartCount = 0` 이면서 동시에 kubelet은 `Killing` 이벤트를 수백 번 찍는 모순이 관측된다 ([[k8s/pod-restart-count]] 참조).
- `kubectl exec` 시 `failed to open /proc/<pid>/ns/ipc: No such file or directory` — init PID의 namespace 파일이 사라진 상태.
- liveness probe는 connection refused로 실패한다 (포트에 listen하는 프로세스가 없음).
- readiness probe도 같이 실패해서 Service endpoint에서는 빠진다 → 트래픽은 다른 replica로 우회 ([[k8s/service-endpoint-exclusion]]).

## 장점
(N/A — 해결책이 아닌 사고 모드)

## 단점 / 트레이드오프
- 모니터링이 "pod count = desired"와 "restartCount" 같은 일반 metric만 보면 감지되지 않는다.
- 자동 evict/reschedule이 안 걸려서 사람이 알아채기 전까진 endpoint에서 빠진 채로 남는다.
- restartCount=0이라 SLO나 알람이 정상으로 보이게 만들 수 있다.

## 실무 사용 사례
- GPU PCIe 단절로 앱 프로세스가 죽은 뒤 containerd가 종료를 보고하지 않아 발생한 케이스 (이 source).
- TBD: 사람 확인 — runc/containerd 알려진 버그 클래스로 발생하는 경로 (예: shim 프로세스가 stuck인 경우)

## 주의할 점
- restartCount만으로 컨테이너 건강을 판단하지 말 것. 실제 프로세스 존재 여부를 직접 확인할 신호가 필요하다.
- `kubectl exec`이 "No such file or directory"로 실패하면 좀비 상태를 강하게 의심해야 한다.
- 즉시 강제 종료: `kubectl delete pod --grace-period=0 --force`. 단, 원인을 못 잡으면 재발한다.

## 관련 개념
- [[k8s/containerd|containerd]] — 종료 보고를 누락한 주체
- [[k8s/pod-restart-count|restartCount]] — 좀비 상태에서 0에 머무는 값
- [[k8s/liveness-probe|Liveness Probe]] — 좀비에선 kill이 무의미해진다
- [[k8s/readiness-probe|Readiness Probe]] — 좀비를 endpoint에서 빼는 안전망
- [[k8s/container-init-process|Container Init Process]] — 그 죽음이 곧 컨테이너의 죽음
- [[infra/pid-namespace-files|/proc/<pid>/ns/*]] — namespace 부재로 좀비를 확인

## 관련 Source
- [[sources/blog/2026-05-14-k8s-좀비-컨테이너]]
