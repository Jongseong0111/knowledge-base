---
id: overview
title: Go 언어 개요
aliases:
  - Go
  - 고랭
  - golang
category: language/go
type: concept
parents: []
children:
  - language/go/goroutine
  - language/go/channel
related:
  - language/python/concurrency
sources:
  - conversation/2026-06-18-대화-시작-확인
created: 2026-06-18
updated: "2026-06-19"
---

# Go 언어 개요

## 정의
> 단순한 문법·빠른 컴파일·단독 실행 바이너리·경량 동시성(고루틴/채널)을 강점으로 하는 정적 타입 컴파일 언어.

## 핵심
- **단순함** — 간결한 문법, 완만한 학습곡선, 유지보수 용이.
- **빠른 컴파일·실행** — 정적 타입이라 런타임 타입체크 오버헤드 없음. 거대한 최적화 단계·복잡한 메타프로그래밍이 없어 번역이 빠름.
- **단독 바이너리** — 컴파일 시 의존성을 실행 파일에 포함. 별도 런타임(인터프리터)·패키지 매니저 없이 파일 하나로 실행.
- **경량 동시성** — [[language/go/goroutine|고루틴]] + [[language/go/channel|채널]].

## 비교
- **vs Python** — 정적/동적 타입, 컴파일/인터프리터. Go는 I/O 대기 시 자동 CPU 양보, Python [[language/python/concurrency|동시성]]은 GIL 탓에 `await`로 명시적 양보 필요.
- **vs Java** — Go는 플랫폼별 기계어 바이너리(크로스 컴파일 가능), Java는 JVM 바이트코드로 플랫폼 독립. Java는 방대한 생태계·OOP로 대규모 엔터프라이즈에 강하고, Go는 불필요한 복잡함을 줄여 민첩한 시스템에 강점.
- 언어 차이는 이식성·성능·개발편의 중 무엇을 우선하느냐의 산물 — 정답은 없고 상황에 맞게 선택.

## 관련 Source
- [[sources/conversation/2026-06-18-대화-시작-확인]]
