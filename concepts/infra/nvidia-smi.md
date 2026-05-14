---
id: nvidia-smi
title: nvidia-smi
aliases:
  - NVIDIA System Management Interface
  - nvidia-smi ERR!
category: infra
type: concept
parents: []
children: []
related:
  - infra/nvidia-driver-gpu-fault
  - infra/pcie-link-loss
sources:
  - blog/2026-05-14-k8s-좀비-컨테이너
created: 2026-05-14
updated: "2026-05-14"
---

# nvidia-smi

## 정의
> NVIDIA 드라이버를 통해 GPU 상태(온도, 사용률, 메모리, 프로세스, 헬스)를 조회하는 CLI 도구.

## 왜 존재하는가
GPU의 운영 상태를 OS에서 표준 인터페이스로 보기 위함.

## 어떤 문제를 해결하는가
드라이버가 GPU와 통신이 끊긴 경우를 `ERR!` 표시로 즉시 보여준다 — 정상 보다 빠른 신호.

## 핵심 특징
- 노드의 GPU 4장 중 한 장이 `ERR!`로 뜨면 해당 GPU는 hard-fail 상태.
- `nvidia-smi`의 process 목록에서 그 GPU에 바인딩된 컨테이너를 식별할 수 있다.
- `--query-gpu=...`로 스크립트화 가능.

## 장점
- 드라이버 차원의 권위 있는 GPU 상태 단일 출처.
- 폴링 비용이 낮아 모니터링 sidecar로 끼우기 좋다.

## 단점 / 트레이드오프
- 드라이버 자체가 hang되거나 GSP 펌웨어 단 실패가 있으면 `nvidia-smi` 출력이 거짓 정상으로 보일 수 있다.
- ERR! 상태가 됐다고 자동으로 K8s가 알아채는 건 아니다 — device-plugin 또는 별도 health agent 필요.

## 실무 사용 사례
- 좀비 컨테이너 진단의 마지막 단계로 노드에서 `nvidia-smi`를 돌려, 문제 pod이 바인딩된 GPU가 `ERR!`인지 확인.
- 노드 헬스체크 데몬에서 주기적으로 `nvidia-smi --query-gpu=index,name,pstate` 폴링해서 ERR!을 알람으로 띄움.

## 주의할 점
- 단일 호출 결과만 보지 말고 시계열로 추적해야 한다. 일시적 hang vs 영구 fail 구분.

## 관련 개념
- [[infra/nvidia-driver-gpu-fault|NVIDIA Driver GPU Fault]]
- [[infra/pcie-link-loss|PCIe Link Loss]]

## 관련 Source
- [[sources/blog/2026-05-14-k8s-좀비-컨테이너]]
