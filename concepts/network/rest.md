---
id: rest
title: REST API
aliases:
  - REST
  - RESTful API
  - Representational State Transfer
category: network
type: concept
parents:
  - network/api-architecture
children: []
related:
  - network/grpc
  - network/graphql
sources:
  - conversation/2026-06-19-rest-api-설명
created: 2026-06-19
updated: "2026-06-19"
---

# REST API

## 정의
> 자원(resource)을 URL로 식별하고, 그 자원에 대한 행위를 HTTP 메서드로 표현하는 무상태(stateless) 아키텍처 스타일.

## 핵심
- **자원 기반** — 모든 것을 자원으로 보고 고유 URL로 식별(`/users/42`). 행위는 URL이 아니라 메서드로 표현한다.
- **HTTP 메서드 = CRUD** — GET(조회)·POST(생성)·PUT/PATCH(수정)·DELETE(삭제). 메서드의 의미(안전성·멱등성)를 따른다.
- **무상태(stateless)** — 서버는 이전 요청을 기억하지 않고, 각 요청이 인증·맥락을 모두 담아 독립적으로 처리된다. 수평 확장에 유리.
- **표현(representation)** — 자원의 상태를 JSON/XML 같은 텍스트 포맷으로 주고받는다. 사람이 읽기 쉽고 범용적.

## 동작 방식
- REST는 프로토콜이 아니라 **아키텍처 스타일(제약 집합)** 이다 — 클라이언트-서버, 무상태, 캐시 가능, 계층화, 균일 인터페이스(uniform interface).
- HTTP 메서드의 의미론을 활용 — GET/HEAD는 **안전(safe)**, PUT/DELETE/GET는 **멱등(idempotent)**, POST는 비멱등. 이 규약이 캐싱·재시도·프록시 동작의 근거가 된다.
- 상태코드로 결과를 표준화 — 2xx 성공, 4xx 클라이언트 오류, 5xx 서버 오류.
- 엄밀한 의미의 REST는 **HATEOAS**(응답에 다음 가능한 행위 링크를 포함)까지 요구하지만, 실무에서는 거의 지키지 않아 통상 "HTTP+JSON API"를 REST라 부른다.

## 트레이드오프
- **장점** — 웹/HTTP 인프라(캐시·프록시·CDN)를 그대로 활용, 이해 쉽고 범용적, 모든 클라이언트가 지원.
- **단점** — 오버페칭(필요 없는 필드까지 전송)·언더페칭(한 화면에 여러 번 호출), 텍스트 포맷이라 바이너리 대비 크기·파싱 비용이 크다, 다중 자원 조합 시 라운드트립 증가.

## 비교
- vs [[network/grpc|gRPC]] — REST는 텍스트/HTTP로 범용·브라우저 친화적이지만 느리고, gRPC는 바이너리/HTTP-2로 빠르지만 브라우저 직접 호출이 어렵다.
- vs [[network/graphql|GraphQL]] — REST의 오버/언더페칭을 GraphQL은 필드 단위 질의로 해결하지만, REST가 누리는 URL/메서드 기반 HTTP 캐싱을 잃는다.

## 실무 사용 사례
- 공개 웹 서비스 API, 모바일 앱 백엔드 등 범용·외부 공개 API의 기본 선택지.

## 관련 Source
- [[sources/conversation/2026-06-19-rest-api-설명]]
