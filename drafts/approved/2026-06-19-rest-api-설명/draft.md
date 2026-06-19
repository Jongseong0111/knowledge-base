---
id: draft-2026-06-19-rest-api-설명
draft_for: conversation/2026-06-19-rest-api-설명
created: 2026-06-19T00:00:00Z
type: draft
status: pending
---

# Draft: REST API 설명

## 1. Source 정보
- **title**: REST API 설명
- **url**: https://chatgpt.com/share/6a34ea32-fbe4-83e8-93c3-4a56008a5b09
- **source_type**: conversation
- **captured**: 2026-06-19
- **author**: (없음)
- **language**: ko

## 2. 제안 — 개념 트리 (사람이 고르는 곳)
```
network/
  api-architecture.md  [개념] API 아키텍처 (REST/gRPC/GraphQL 비교 표)
  rest.md              [개념] REST API
  grpc.md              [개념] gRPC
  graphql.md           [개념] GraphQL
```

**New concepts (4):** `network/api-architecture`, `network/rest`, `network/grpc`, `network/graphql`
**Updated concepts:** (없음)

**Aspects (별도 파일 아님 — 부모 본문에 흡수):**
- `Protocol Buffers` → network/grpc 의 ## 핵심/동작 방식
- `RPC` 모델 → network/grpc 의 ## 핵심
- `Stateless(무상태)` → network/rest 의 ## 핵심
- `오버페칭/언더페칭` → network/rest(단점) + network/graphql(해결)
- `HTTP/2 멀티플렉싱·스트리밍` → network/grpc 의 ## 동작 방식

**Note:** 카테고리는 `network/` (사용자 지정). REST/gRPC/GraphQL은 api-architecture 를 부모로 하는 평면 배치(depth 2).

## 3. 파일별 미리보기 (위치)
- `files/concepts/network/_index.md` — 카테고리 한 줄 설명.
- `files/concepts/network/api-architecture.md` — 세 방식 비교(추상화 단위·포맷·캐싱·용도) 표 + 혼용 관점.
- `files/concepts/network/rest.md` — 자원/메서드/무상태, 안전·멱등, HATEOAS, 오버페칭 단점.
- `files/concepts/network/grpc.md` — RPC·Protobuf·HTTP/2, 4가지 스트리밍, 브라우저 제약.
- `files/concepts/network/graphql.md` — 클라이언트 주도 페칭, 단일 엔드포인트, 리졸버·N+1·캐싱 약화.

## 4. 중복/alias 자동 체크 결과
- `REST API` / `REST` / `RESTful API` → hits: (없음) → **new**
- `gRPC` → hits: (없음) → **new**
- `GraphQL` → hits: (없음) → **new**
- `API 아키텍처` → hits: (없음) → **new**

기존 concepts 트리는 `ai/`, `language/` 뿐이라 충돌 없음.

## 6. 내가 가진 질문
- gRPC의 HTTP/2 스트리밍은 REST의 폴링/SSE/WebSocket 대비 어떤 경우에 실질적 이득인가?
- GraphQL 단일 엔드포인트는 HTTP 캐싱을 잃는데 persisted query·CDN·DataLoader로 어떻게 보완하나?
- 한 시스템에서 REST(외부) + gRPC(내부) + GraphQL(BFF) 혼용 시 경계와 트레이드오프는?

## 7. Review checklist
- [ ] 트리의 개념/언급 구분이 맞나 (병합/제외/추가/이동할 것 표시)
- [ ] `network/` 평면 배치가 맞나
- [ ] 정의 1줄이 명확한가
- [ ] 중복/alias 누락 없나
- [ ] 빠뜨린 핵심 개념 없나 (예: Protocol Buffers 를 별도 개념으로 승격할지)

## 8. Approve 시 적용될 변경
- **create** `concepts/network/_index.md` (카테고리 인덱스)
- **create** `concepts/network/api-architecture.md`
- **create** `concepts/network/rest.md`
- **create** `concepts/network/grpc.md`
- **create** `concepts/network/graphql.md`
- **source-finalize** `sources/conversation/2026-06-19-rest-api-설명.md` (status: drafted → archived)
- commit: `kb: ingest REST API 설명 (4 concepts)`
