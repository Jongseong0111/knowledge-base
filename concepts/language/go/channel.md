---
id: channel
title: 채널
aliases:
  - channel
  - Go channel
category: language/go
type: concept
parents:
  - language/go/overview
children: []
related:
  - language/go/goroutine
sources:
  - conversation/2026-06-18-대화-시작-확인
created: 2026-06-18
updated: "2026-06-19"
---

# 채널

## 정의
> 고루틴 간에 값을 안전하게 주고받는, 타입이 정해진 통로. 데이터 전달과 동기화를 동시에 수행해, 락 없이 동시성 통신을 가능하게 한다.

## 동작 방식
- `ch := make(chan T)` (unbuffered) 또는 `make(chan T, n)` (buffered).
- **Unbuffered**: 송신과 수신이 만나야(rendezvous) 둘 다 진행 → 전달이 곧 동기화 지점.
- **Buffered**: 버퍼가 차기 전까지 송신은 안 막힘. 버퍼 가득/빈 상태에서 블로킹.
- `close(ch)` 후에도 남은 값은 수신 가능, 이후엔 zero value + `ok=false`. `for v := range ch` 로 소비.
- `select` 로 여러 채널 다중 대기(+ `default` 로 논블로킹, `time.After` 로 타임아웃).

## 핵심
- [[language/go/goroutine|고루틴]] 간 명시적 데이터 흐름 → 공유 메모리 + 뮤텍스보다 경쟁 상태를 피하기 쉽다.
- 동기화 도구 선택: 단순 보호는 `sync.Mutex`, 데이터 흐름·파이프라인은 채널.

## 주의할 점
- **deadlock**: 짝 없는 송수신(수신자 없는 unbuffered 송신 등)은 런타임 패닉/멈춤.
- **닫힌 채널에 송신**은 패닉. close 는 보통 송신자가, 한 번만.
- nil 채널 송수신은 영원히 블로킹.

## 관련 Source
- [[sources/conversation/2026-06-18-대화-시작-확인]]
