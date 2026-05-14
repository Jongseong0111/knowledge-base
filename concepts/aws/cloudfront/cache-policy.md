---
id: cache-policy
title: CloudFront Cache Policy
aliases:
  - Cache Policy
  - CloudFront 캐시 정책
category: aws/cloudfront
type: concept
parents:
  - aws/cloudfront/cloudfront
children: []
related:
  - aws/cloudfront/cache-key
  - aws/cloudfront/behavior
sources:
  - blog/2026-05-14-aws-cloudfront-요청-헤더-기반-컨텐츠-캐싱
created: 2026-05-14
updated: "2026-05-14"
---

# CloudFront Cache Policy

## 정의
> 어떤 헤더/쿠키/쿼리스트링을 cache key에 포함시킬지, 어떤 TTL을 적용할지 정의하는 CloudFront 리소스.

## 왜 존재하는가
모든 Behavior가 각자 캐시 키 구성을 적어두면 중복·실수가 많아진다. 공통 정책을 재사용 가능한 리소스로 두기 위함.

## 어떤 문제를 해결하는가
"이 요청은 어떤 cache key로 식별되고 얼마나 오래 캐싱되는가"를 한 곳에서 통제한다.

## 핵심 특징
- Cache key에 포함할 헤더 최대 10개 ([[aws/cloudfront/cache-key]]에 직접 영향).
- Query string은 all / none / 화이트리스트 형태로 선택 가능.
- Cookies도 유사한 정책.
- Min/Default/Max TTL 설정.
- 정책 자체는 Behavior에 연결되어야 발효 ([[aws/cloudfront/behavior]]).

## 장점
- 정책 단위 재사용이 가능하다.
- 잘못된 cache key가 만든 사고를 한 정책만 고치면 전 분야에 반영.

## 단점 / 트레이드오프
- 헤더를 늘리면 cache hit rate가 떨어진다 — cardinality vs 정확성 trade-off.
- 정책 변경 후 edge 전파 시간이 있다.

## 실무 사용 사례
- Referer를 cache key에 넣어 정상/외부 요청을 분리 ([[networking/referer-based-access-control]]).
- Accept-Language별 다국어 응답 분리.

## 주의할 점
- "캐시 안 함"이 필요한 응답(예: 인증 토큰별 응답)은 cache policy로 다 막기보다 Origin Cache-Control 헤더와 함께 설계.

## 관련 개념
- [[aws/cloudfront/cache-key|Cache Key]]
- [[aws/cloudfront/behavior|Behavior]]
- [[aws/cloudfront/cloudfront|CloudFront]]

## 관련 Source
- [[sources/blog/2026-05-14-aws-cloudfront-요청-헤더-기반-컨텐츠-캐싱]]
