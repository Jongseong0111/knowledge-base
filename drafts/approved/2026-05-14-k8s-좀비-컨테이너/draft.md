---
id: draft-2026-05-14-k8s-좀비-컨테이너
draft_for: blog/2026-05-14-k8s-좀비-컨테이너
created: 2026-05-14T00:00:00Z
type: draft
status: pending
---

# Draft: [k8s] 좀비 컨테이너

## 1. Source 정보
- **title**: [k8s] 좀비 컨테이너
- **url**: https://blog.naver.com/leon1111/224284345487
- **source_type**: blog
- **captured**: 2026-05-14
- **author**: hkja
- **language**: ko

## 2. 변경 사항 요약
- New concepts (17):
  - k8s/zombie-container
  - k8s/liveness-probe
  - k8s/readiness-probe
  - k8s/pod-restart-count
  - k8s/containerd
  - k8s/service-endpoint-exclusion
  - k8s/connection-refused-vs-timeout
  - k8s/container-init-process
  - k8s/pod-level-monitoring
  - infra/nvidia-driver-gpu-fault
  - infra/nvidia-smi
  - infra/pcie-link-loss
  - infra/pid-namespace-files
  - infra/oom-killer
  - infra/sigkill-silent-log-pattern
  - distributed-systems/p95-latency
  - language/event-loop-blocking
- Updated concepts: (none — first ingest)
- Proposed tree:
```
concepts/
├── k8s/
│   ├── zombie-container.md
│   ├── liveness-probe.md
│   ├── readiness-probe.md
│   ├── pod-restart-count.md
│   ├── containerd.md
│   ├── service-endpoint-exclusion.md
│   ├── connection-refused-vs-timeout.md
│   ├── container-init-process.md
│   └── pod-level-monitoring.md
├── infra/
│   ├── nvidia-driver-gpu-fault.md
│   ├── nvidia-smi.md
│   ├── pcie-link-loss.md
│   ├── pid-namespace-files.md
│   ├── oom-killer.md
│   └── sigkill-silent-log-pattern.md
├── distributed-systems/
│   └── p95-latency.md
└── language/
    └── event-loop-blocking.md
```

## 3. 파일별 미리보기 (위치)
- `files/concepts/k8s/zombie-container.md` — 좀비 컨테이너의 정의, 진단 신호 (`/proc/<pid>/ns/*` 부재), restartCount=0과 kubelet kill 시도가 공존하는 모순.
- `files/concepts/k8s/liveness-probe.md` — kubelet이 컨테이너를 죽이고 재시작할지 결정하는 probe. 좀비 상태에선 kill이 의미 없다는 한계.
- `files/concepts/k8s/readiness-probe.md` — pod를 Service endpoint에 넣고 뺄지 결정하는 probe. 이 사고에서 timeout이 0%로 떨어진 메커니즘.
- `files/concepts/k8s/pod-restart-count.md` — "kubelet이 본 컨테이너 종료 횟수"라는 정확한 의미와, 그 한계.
- `files/concepts/k8s/containerd.md` — CRI 구현체. 종료 보고 누락이 좀비 상태로 이어진다.
- `files/concepts/k8s/service-endpoint-exclusion.md` — readiness 실패 시 endpoint에서 빠지는 동작과, 그게 만드는 "자가복구 착시".
- `files/concepts/k8s/connection-refused-vs-timeout.md` — probe 실패 모양으로 보아야 할 레이어를 좁히는 휴리스틱.
- `files/concepts/k8s/container-init-process.md` — 컨테이너의 PID 1. 이 프로세스의 부재가 곧 컨테이너의 죽음.
- `files/concepts/k8s/pod-level-monitoring.md` — pod 단위 metric의 필요성. 클러스터 평균에 묻히는 단일 pod 장애 패턴.
- `files/concepts/infra/nvidia-driver-gpu-fault.md` — NVRM `gpuHandleSanityCheckRegReadError`, sentinel `0xbadf3200`이 의미하는 것.
- `files/concepts/infra/nvidia-smi.md` — `ERR!` 상태가 의미하는 것과, polling을 활용한 모니터링.
- `files/concepts/infra/pcie-link-loss.md` — GPU-호스트 PCIe 통신 단절이 OS와 드라이버에 보이는 모양.
- `files/concepts/infra/pid-namespace-files.md` — `/proc/<pid>/ns/*` 파일의 존재가 namespace 생존 여부를 알려주는 신호.
- `files/concepts/infra/oom-killer.md` — dmesg 흔적과, "SIGKILL인데 oom 흔적이 없다"가 의미하는 것.
- `files/concepts/infra/sigkill-silent-log-pattern.md` — 예외/shutdown 로그 없이 끊기는 패턴이 SIGKILL의 시그니처라는 휴리스틱.
- `files/concepts/distributed-systems/p95-latency.md` — tail latency 추적의 표준 metric, 단일 pod 장애가 클러스터 평균에 묻히는 특성.
- `files/concepts/language/event-loop-blocking.md` — Python 동기 호출이 async 핸들러를 막아 healthz가 굶는 가설 (이 사고에선 오답이었으나 의미는 유효).

## 4. 중복/alias 자동 체크 결과
- KB의 `concepts/`에 아직 어떤 concept 파일도 없음 (`_index.md`만 존재). 모든 candidate가 신규.

## 6. 내가 가진 질문
- NVIDIA k8s-device-plugin이 `ERR!` 상태를 감지해 GPU를 NotReady로 마킹하고 pod를 자동으로 evict하게 만들 수 있는가? 임계는?
- containerd가 "init이 죽었는데도 종료 보고를 안 함" 상태로 빠지는 알려진 버그/경로가 있는가?
- Pod 단위 latency를 대규모로 깨끗하게 보는 표준 패턴은? Prometheus pod label + histogram vs OTel trace의 비용 트레이드오프는?
- "Pod이 살아있는 척하지만 endpoint에서 빠진" 상태를 별도 SLO/알람으로 다뤄야 하는가? 어떤 신호로?
- GSP 펌웨어 단 GPU 실패처럼 dmesg가 깨끗한 케이스의 사전 신호는?
- AI 추론 서비스의 "GPU 손실 시 fail-closed" 패턴은? preStop hook vs readinessProbe + GPU 핑.

## 7. Review checklist
- [ ] 개념 분해 입자도 적절한가 (특히 `sigkill-silent-log-pattern`, `connection-refused-vs-timeout` 같은 휴리스틱 개념을 별도 파일로 둘 것인가, 아니면 `zombie-container` 본문 안의 진단 섹션에 흡수할 것인가)
- [ ] 중복/alias 누락 없나
- [ ] parents/children 정확한가 (`infra/` vs `k8s/` 경계: `pid-namespace-files`, `container-init-process` 위치)
- [ ] 정의 1줄로 명확한가
- [ ] 누락된 trade-off 없나
- [ ] `event-loop-blocking`을 별도 개념으로 둘지 (이 글에선 오답 가설이었음)

## 8. Approve 시 적용될 변경
- create 17개:
  - `files/concepts/k8s/zombie-container.md` → `concepts/k8s/zombie-container.md`
  - `files/concepts/k8s/liveness-probe.md` → `concepts/k8s/liveness-probe.md`
  - `files/concepts/k8s/readiness-probe.md` → `concepts/k8s/readiness-probe.md`
  - `files/concepts/k8s/pod-restart-count.md` → `concepts/k8s/pod-restart-count.md`
  - `files/concepts/k8s/containerd.md` → `concepts/k8s/containerd.md`
  - `files/concepts/k8s/service-endpoint-exclusion.md` → `concepts/k8s/service-endpoint-exclusion.md`
  - `files/concepts/k8s/connection-refused-vs-timeout.md` → `concepts/k8s/connection-refused-vs-timeout.md`
  - `files/concepts/k8s/container-init-process.md` → `concepts/k8s/container-init-process.md`
  - `files/concepts/k8s/pod-level-monitoring.md` → `concepts/k8s/pod-level-monitoring.md`
  - `files/concepts/infra/nvidia-driver-gpu-fault.md` → `concepts/infra/nvidia-driver-gpu-fault.md`
  - `files/concepts/infra/nvidia-smi.md` → `concepts/infra/nvidia-smi.md`
  - `files/concepts/infra/pcie-link-loss.md` → `concepts/infra/pcie-link-loss.md`
  - `files/concepts/infra/pid-namespace-files.md` → `concepts/infra/pid-namespace-files.md`
  - `files/concepts/infra/oom-killer.md` → `concepts/infra/oom-killer.md`
  - `files/concepts/infra/sigkill-silent-log-pattern.md` → `concepts/infra/sigkill-silent-log-pattern.md`
  - `files/concepts/distributed-systems/p95-latency.md` → `concepts/distributed-systems/p95-latency.md`
  - `files/concepts/language/event-loop-blocking.md` → `concepts/language/event-loop-blocking.md`
- source-finalize: `sources/blog/2026-05-14-k8s-좀비-컨테이너.md` (drafted → archived)
- commit_message: `kb: ingest [k8s] 좀비 컨테이너 (17 concepts)`
