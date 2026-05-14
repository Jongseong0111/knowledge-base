---
id: pod-restart-count
title: Pod restartCount
aliases:
  - restartCount
  - container restartCount
  - pod 재시작 횟수
category: k8s
type: concept
parents: []
children: []
related:
  - k8s/zombie-container
  - k8s/containerd
  - k8s/liveness-probe
sources:
  - blog/2026-05-14-k8s-좀비-컨테이너
created: 2026-05-14
updated: "2026-05-14"
---

# Pod restartCount

## 정의
> "kubelet이 본 컨테이너 종료 횟수." 컨테이너 안 프로세스의 실제 생사가 아니라, 런타임이 보고한 종료 이벤트의 누적값.

## 왜 존재하는가
재시작이 잦은 pod를 표면화하기 위한 누적 카운터로 만들어졌다.

## 어떤 문제를 해결하는가
잘 동작할 땐 "이 pod이 자주 죽는다"를 즉시 보여준다.

## 핵심 특징
- 컨테이너 런타임이 종료를 보고하지 않으면 절대 증가하지 않는다.
- kubelet의 kill 시도(`Killing` event)가 수백 번 있어도, 그 시도가 성공으로 끝나야 카운트가 오른다.
- 좀비 컨테이너에서는 init이 이미 죽었는데 런타임이 모르므로 0에 머문다 ([[k8s/zombie-container]]).

## 장점
- 단순하고 보편적이라 거의 모든 K8s 모니터링이 본다.

## 단점 / 트레이드오프
- 컨테이너의 실제 건강을 알려주는 신호로는 부족하다. 런타임 보고에 종속.
- restartCount=0 + kubelet의 반복적인 Killing 이벤트 + readiness 실패라는 조합이 동시에 있다면 좀비 상태를 강하게 의심해야 한다.

## 실무 사용 사례
- restartCount 알람 + Killing 이벤트 알람을 분리해서 둘이 어긋날 때 좀비 상태로 분기하는 패턴.

## 주의할 점
- restartCount=0을 "건강함"으로 해석하지 말 것. 다른 신호(`kubelet Killing` 이벤트, endpoint 제외 여부, /proc 확인)를 같이 봐야 한다.

## 관련 개념
- [[k8s/zombie-container|Zombie Container]]
- [[k8s/containerd|containerd]]
- [[k8s/liveness-probe|Liveness Probe]]

## 관련 Source
- [[sources/blog/2026-05-14-k8s-좀비-컨테이너]]
