---
id: goroutine
title: 고루틴
aliases:
  - goroutine
  - Goroutine
category: language/go
type: concept
parents:
  - language/go/overview
children: []
related:
  - language/go/channel
  - language/python/concurrency
sources:
  - conversation/2026-06-18-대화-시작-확인
created: 2026-06-18
updated: "2026-06-19"
---

# 고루틴

## 정의
> Go 런타임이 관리하는 경량 실행 단위. OS 스레드 위에서 M:N 으로 다중화되어, 스레드보다 훨씬 싸게 수만~수십만 개를 띄울 수 있다.

## 동작 방식
- `go f()` 한 줄로 생성. 초기 스택이 ~2KB로 작게 시작해 필요 시 동적으로 자란다(고정 MB 스택을 잡는 OS 스레드와 대비).
- **GMP 스케줄러** — G(고루틴)를 P(논리 프로세서)를 통해 M(OS 스레드)에 매핑. 런타임이 유저 공간에서 직접 스케줄링하므로 커널 컨텍스트 스위칭보다 싸다.
- **블로킹 시 양보** — 채널 연산·네트워크·syscall 등 블로킹 지점에서 런타임이 다른 G로 전환(협력형 + 비동기 런타임). syscall로 M이 막히면 P를 떼어내 다른 M에 붙여 나머지 G를 계속 실행.

## 핵심
- 가벼워서 "스레드 풀로 아껴 쓰기"보다 "필요하면 그냥 띄우기"가 가능 — 단, 무한 생성은 금지.
- 고루틴 간 통신·동기화는 [[language/go/channel|채널]]로. "메모리를 공유해 통신하지 말고, 통신해서 메모리를 공유하라."

## 주의할 점
- **누수**: 수신자 없는 채널 대기 등으로 끝나지 않는 고루틴은 메모리·스케줄러 부담 → `context` 로 취소 전파.
- **main 종료**: main 고루틴이 끝나면 남은 고루틴은 정리 없이 죽는다 → `sync.WaitGroup` 등으로 완료 대기.
- **동시 수 제한**: 폭주 방지를 위해 워커 풀(고정 수의 고루틴 + 작업 채널) 패턴 사용.

## 관련 Source
- [[sources/conversation/2026-06-18-대화-시작-확인]]
