---
id: nvidia-driver-gpu-fault
title: NVIDIA Driver GPU Fault (NVRM Register Read Failure)
aliases:
  - NVRM gpuHandleSanityCheckRegReadError
  - GPU register read failure
  - 0xbadf3200 sentinel
  - NVRM sentinel value
category: infra
type: concept
parents: []
children: []
related:
  - infra/nvidia-smi
  - infra/pcie-link-loss
  - k8s/zombie-container
sources:
  - blog/2026-05-14-k8s-좀비-컨테이너
created: 2026-05-14
updated: "2026-05-14"
---

# NVIDIA Driver GPU Fault (NVRM Register Read Failure)

## 정의
> NVIDIA 드라이버가 GPU 레지스터를 읽으려다 실패해서 sentinel 값(예: `0xbadf3200`)을 받는 상태. PCIe 단에서 GPU와의 통신이 끊겼다는 신호.

## 왜 존재하는가
드라이버는 GPU 레지스터에 접근해야 하는데, 하드웨어 단에서 응답이 안 오면 어떻게든 "정상값과 구분되는 값"을 반환해야 한다. 그 약속된 값이 sentinel.

## 어떤 문제를 해결하는가
"GPU 응답 없음"을 코드 경로에서 명시적으로 표면화한다. 커널 로그에 `NVRM: gpuHandleSanityCheckRegReadError ... regvalue: 0xbadf3200` 형태로 남는다.

## 핵심 특징
- Sentinel 값(`0xbadf3200` 등 NVIDIA가 정의한 magic)이 보이면 PCIe 단절 또는 GPU hardware fault.
- 같은 시간대 `nvidia-smi`에서 해당 GPU가 `ERR!` 상태로 보이는 게 일반적이다 ([[infra/nvidia-smi]]).
- 그 GPU에 바인딩된 컨테이너의 init 프로세스가 SIGKILL로 떨어지는 결과로 이어진다 ([[k8s/zombie-container]]).

## 장점
(N/A — 장애 신호 자체)

## 단점 / 트레이드오프
- dmesg가 깨끗하게 나오는 GPU 실패 클래스도 있다 (GSP 펌웨어 단 hang 등). NVRM 로그가 없다고 GPU 안전을 단정할 수 없다.

## 실무 사용 사례
- 노드 dmesg/journalctl에 NVRM 에러 + nvidia-smi `ERR!`이 동시에 보이면 그 GPU에 바인딩된 모든 pod을 evict하고 노드를 cordon해야 한다.

## 주의할 점
- 노드 단에서 한 GPU가 죽어도 다른 GPU는 멀쩡할 수 있어서, 노드 전체 reboot으로 가기 전에 영향 GPU 단위로 격리 가능 여부를 확인.
- TBD: 사람 확인 — NVIDIA k8s-device-plugin이 ERR! 상태를 자동으로 감지해 노드 GPU resource를 0으로 떨어뜨리는지.

## 관련 개념
- [[infra/nvidia-smi|nvidia-smi]]
- [[infra/pcie-link-loss|PCIe Link Loss]]
- [[k8s/zombie-container|Zombie Container]]

## 관련 Source
- [[sources/blog/2026-05-14-k8s-좀비-컨테이너]]
