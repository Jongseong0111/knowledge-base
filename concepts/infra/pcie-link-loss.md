---
id: pcie-link-loss
title: PCIe Link Loss
aliases:
  - PCIe link drop
  - PCIe 단절
category: infra
type: concept
parents: []
children: []
related:
  - infra/nvidia-driver-gpu-fault
  - infra/nvidia-smi
sources:
  - blog/2026-05-14-k8s-좀비-컨테이너
created: 2026-05-14
updated: "2026-05-14"
---

# PCIe Link Loss

## 정의
> 호스트 CPU와 PCIe 디바이스(예: GPU) 간의 PCIe 링크가 끊겨 디바이스 레지스터 read/write가 실패하는 상태.

## 왜 존재하는가
PCIe는 하드웨어 신뢰성 가정 위에 올라간 인터페이스다. 그 가정이 깨지면 — 케이블/슬롯 문제, 디바이스 펌웨어 fault, 전원/온도 이상 등 — 드라이버는 디바이스가 사라진 것처럼 보게 된다.

## 어떤 문제를 해결하는가
(N/A — 장애 모드)

## 핵심 특징
- 드라이버는 sentinel 값(`0xbadf3200` 등)을 반환받아 link loss를 표면화한다 ([[infra/nvidia-driver-gpu-fault]]).
- `dmesg`에 PCIe AER (Advanced Error Reporting) 항목 또는 NVRM 에러 메시지가 남는 경우가 많다.
- 디바이스가 통신을 못 하면 그것을 사용하던 사용자 공간 프로세스도 보통 SIGKILL로 떨어진다.

## 장점
(N/A)

## 단점 / 트레이드오프
- 일부 fault는 kernel 단에 흔적이 거의 안 남는다 (펌웨어 hang 등).
- PCIe 슬롯의 rescan/rebind로 일시 복구되는 경우도 있지만, 보통은 노드 reboot이 표준 회복 절차.

## 실무 사용 사례
- AI 추론 노드에서 GPU 하나가 `ERR!` + NVRM 에러가 동시에 보이면 PCIe link loss 가능성이 높다 — 노드 cordon + 해당 GPU evict.

## 주의할 점
- "GPU app이 죽었다"가 아니라 "GPU와 통신이 끊겼다"가 root cause일 수 있다는 가설을 늘 들고 있을 것.

## 관련 개념
- [[infra/nvidia-driver-gpu-fault|NVIDIA Driver GPU Fault]]
- [[infra/nvidia-smi|nvidia-smi]]

## 관련 Source
- [[sources/blog/2026-05-14-k8s-좀비-컨테이너]]
