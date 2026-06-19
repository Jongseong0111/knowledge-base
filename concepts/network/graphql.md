---
id: graphql
title: GraphQL
aliases:
  - graphql
  - Graph Query Language
category: network
type: concept
parents:
  - network/api-architecture
children: []
related:
  - network/rest
  - network/grpc
sources:
  - conversation/2026-06-19-rest-api-설명
created: 2026-06-19
updated: "2026-06-19"
---

# GraphQL

## 정의
> 클라이언트가 필요한 데이터의 구조와 필드를 직접 지정해 요청하는 API 쿼리 언어이자 런타임. 보통 단일 HTTP 엔드포인트로 모든 질의를 처리한다.

## 핵심
- **클라이언트 주도 페칭** — 클라이언트가 원하는 필드만 질의문으로 명시하면 서버가 정확히 그 모양으로 응답한다.
- **오버/언더페칭 해결** — 필요한 필드만 가져와 과다 전송을 막고, 한 번의 질의로 연관 데이터를 묶어 라운드트립을 줄인다.
- **단일 엔드포인트 + 스키마** — 자원별 URL 대신 하나의 엔드포인트(`/graphql`). 강타입 스키마(타입·쿼리·뮤테이션·서브스크립션)가 계약 역할을 한다.
- **3가지 연산** — Query(조회), Mutation(변경), Subscription(실시간 구독).

## 동작 방식
- 스키마가 타입과 필드를 정의하고, 각 필드에 **리졸버(resolver)** 가 매핑돼 실제 데이터를 채운다. 여러 백엔드/DB 소스를 한 그래프로 통합할 수 있다.
- 단일 엔드포인트라 보통 POST 하나로 동작 — 이 때문에 URL/메서드 기반 HTTP 캐싱이 어렵고, persisted query·CDN·정규화 캐시(클라이언트)로 보완한다.
- **N+1 문제** — 리졸버가 연관 데이터를 항목마다 따로 조회하면 쿼리가 폭증 → DataLoader 같은 배치/캐시 계층으로 완화.

## 트레이드오프
- **장점** — 유연한 데이터 요청, API 호출 횟수 감소, 프론트엔드 개발 속도 향상(필요한 모양을 클라이언트가 결정).
- **단점** — 초기 스키마 설계·서버 구축 복잡, HTTP 캐싱 약화, 파일 업로드 등 특정 기능 구현이 까다로움, 무거운 임의 질의로 인한 성능/보안(쿼리 깊이·복잡도 제한 필요) 부담.

## 비교
- vs [[network/rest|REST]] — REST의 오버/언더페칭을 필드 단위 질의로 해소하지만, REST가 누리는 HTTP 캐싱·단순함을 일부 포기한다.

## 실무 사용 사례
- 다양한 데이터 조합이 필요한 복잡한 웹/모바일 화면, 여러 백엔드 소스를 하나로 통합(BFF)해야 할 때.

## 관련 Source
- [[sources/conversation/2026-06-19-rest-api-설명]]
