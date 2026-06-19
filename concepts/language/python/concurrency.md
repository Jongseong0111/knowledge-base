---
id: concurrency
title: Python 동시성
aliases:
  - Python concurrency
  - asyncio
  - GIL
  - 파이썬 병렬 처리
category: language/python
type: concept
parents: []
children: []
related:
  - language/go/goroutine
sources:
  - conversation/2026-06-18-대화-시작-확인
created: 2026-06-18
updated: "2026-06-19"
---

# Python 동시성

## 정의
> GIL 제약 아래에서 asyncio(이벤트 루프 기반 단일 스레드 동시성), 스레드, 멀티프로세스로 동시성·병렬성을 다루는 Python의 방식. "어떤 작업이냐(I/O냐 CPU냐)"에 따라 도구가 갈린다.

## GIL (Global Interpreter Lock)
- CPython 인터프리터가 한 번에 하나의 스레드만 바이트코드를 실행하게 하는 락.
- 결과: 멀티스레드로도 **CPU 바운드 작업은 병렬화가 안 됨**(스레드가 GIL을 번갈아 쥠).
- I/O 대기 중엔 GIL을 놓으므로, I/O 바운드 멀티스레드는 이득이 있다.
- (참고: 3.13+ 의 free-threaded 빌드(PEP 703)에서 GIL 제거가 실험 중.)

## 도구별 선택
- **asyncio** — 한 스레드 내 이벤트 루프로 수많은 I/O 작업을 번갈아 처리(동시성). `async/await` 로 **명시적으로** 양보 지점을 표시해야 하며, `await` 없는 블로킹 호출은 루프 전체를 멈춘다.
- **threading** — I/O 바운드 동시성에 적합(GIL이 I/O 대기 때 풀림). CPU 바운드엔 부적합.
- **multiprocessing** — 프로세스를 띄워 GIL을 우회 → **CPU 바운드 병렬성**. 대신 프로세스 간 통신/직렬화 비용.

## 비교
- Go [[language/go/goroutine|고루틴]]은 런타임이 I/O 블로킹에서 **자동** 양보 + 저비용 스케줄링이라 "동시성 코드"를 동기 스타일로 쓰기 쉽다. Python은 GIL 탓에 패러다임을 작업 성격에 맞춰 골라야(asyncio/thread/process) 한다.

## 관련 Source
- [[sources/conversation/2026-06-18-대화-시작-확인]]
