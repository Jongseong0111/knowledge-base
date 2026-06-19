---
id: api-architecture
title: API 아키텍처
aliases:
  - API Architecture
  - API 통신 방식
  - REST vs gRPC vs GraphQL
  - API 스타일
category: network
type: concept
parents: []
children:
  - network/rest
  - network/grpc
  - network/graphql
related: []
sources:
  - conversation/2026-06-19-rest-api-설명
created: 2026-06-19
updated: "2026-06-19"
---

# API 아키텍처

## 정의
> 클라이언트–서버가 데이터를 주고받는 방식을 설계하는 스타일. 대표적으로 자원 중심의 [[network/rest|REST]], 함수 호출 중심의 [[network/grpc|gRPC]], 질의 중심의 [[network/graphql|GraphQL]]로 나뉜다.

## 핵심
- **추상화 단위가 다르다** — REST는 *자원(resource)*, gRPC는 *프로시저(함수 호출)*, GraphQL은 *그래프 질의(필요한 필드)* 를 중심에 둔다.
- **정답은 없고 트레이드오프 선택** — 범용성·캐싱이면 REST, 내부 고성능 통신이면 gRPC, 유연한 데이터 조합이면 GraphQL.
- 세 방식은 배타적이지 않다 — 외부 공개는 REST, 서비스 간 내부 통신은 gRPC, 프론트 집약(BFF)은 GraphQL처럼 한 시스템에서 혼용하는 경우가 흔하다.

## 비교
| 축 | [[network/rest\|REST]] | [[network/grpc\|gRPC]] | [[network/graphql\|GraphQL]] |
|---|---|---|---|
| 추상화 | 자원(URL) + HTTP 메서드 | 원격 함수 호출(RPC) | 단일 엔드포인트 질의 |
| 전송 포맷 | JSON/XML (텍스트) | Protocol Buffers (바이너리) | 보통 JSON |
| 전송 계층 | HTTP/1.1 (대개) | HTTP/2 | HTTP (POST 단일) |
| 스키마/계약 | 느슨(OpenAPI 선택) | 강함(`.proto` 필수) | 강함(GraphQL 스키마) |
| 페칭 | 오버/언더페칭 발생 | 고정 메시지 | 클라이언트가 필드 선택 |
| 캐싱 | HTTP 캐싱 쉬움 | 기본 캐싱 없음 | HTTP 캐싱 어려움 |
| 브라우저 직접 호출 | 쉬움 | 어려움(gRPC-Web 필요) | 쉬움 |
| 대표 용도 | 공개 웹/모바일 API | 마이크로서비스·IoT | 복잡한 데이터 집약 UI |

## 관련 Source
- [[sources/conversation/2026-06-19-rest-api-설명]]
