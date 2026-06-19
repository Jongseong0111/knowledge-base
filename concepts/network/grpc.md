---
id: grpc
title: gRPC
aliases:
  - gRPC Remote Procedure Call
  - grpc
category: network
type: concept
parents:
  - network/api-architecture
children: []
related:
  - network/rest
  - network/graphql
sources:
  - conversation/2026-06-19-rest-api-설명
created: 2026-06-19
updated: "2026-06-19"
---

# gRPC

## 정의
> 원격 서버의 함수를 로컬 함수처럼 호출하는 Google의 고성능 RPC 프레임워크. Protocol Buffers 바이너리 직렬화와 HTTP/2 위에서 동작한다.

## 핵심
- **RPC 모델** — 자원이 아니라 *함수 호출*이 단위. `.proto`에 정의한 서비스 메서드를 클라이언트 스텁으로 호출하면 원격 실행 결과가 돌아온다.
- **Protocol Buffers** — 언어·플랫폼 중립의 IDL 겸 직렬화 포맷. 스키마(`.proto`)에서 각 언어 코드를 생성하고, 데이터를 바이너리로 압축해 텍스트(JSON)보다 작고 빠르다.
- **HTTP/2 기반** — 멀티플렉싱(한 커넥션에 다중 스트림), 헤더 압축, 양방향 스트리밍을 활용해 저지연·고효율.
- **강한 타입 계약** — `.proto`가 클라이언트/서버의 단일 진실 소스라 컴파일 타임에 불일치를 잡는다.

## 동작 방식
- 4가지 호출 유형 — **Unary**(요청1-응답1), **Server streaming**, **Client streaming**, **Bidirectional streaming**. 스트리밍이 일급 시민이라 실시간/대용량 전송에 강하다.
- 코드 생성 — `protoc` + 언어별 플러그인이 스텁/메시지 타입을 만들어 직렬화·네트워킹 보일러플레이트를 제거한다.
- 스키마 진화 — 필드에 번호를 부여(태그)해 필드 추가/삭제 시에도 하위 호환을 유지한다.

## 트레이드오프
- **장점** — 빠른 속도·작은 페이로드(바이너리 압축), 낮은 네트워크 비용, 강타입·자동 코드 생성, 스트리밍 내장.
- **단점** — 브라우저에서 직접 호출 불가(프록시를 거치는 gRPC-Web 필요), 바이너리라 사람이 바로 읽기 어렵고 디버깅 도구가 한정적, REST 대비 설정·운영 복잡.

## 비교
- vs [[network/rest|REST]] — 내부 서비스 간 고성능 통신은 gRPC, 외부 공개·브라우저 호출·HTTP 캐싱은 REST가 유리.

## 실무 사용 사례
- 마이크로서비스 간 내부 통신, IoT 기기 통신, 저지연이 중요한 고성능 백엔드.

## 관련 Source
- [[sources/conversation/2026-06-19-rest-api-설명]]
