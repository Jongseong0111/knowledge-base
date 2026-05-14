---
id: cache-key
title: CloudFront Cache Key
aliases:
  - Cache Key
  - CloudFront 캐시 키
  - header-based caching
  - Header 기반 캐싱
category: aws/cloudfront
type: concept
parents:
  - aws/cloudfront/cloudfront
children: []
related:
  - aws/cloudfront/cache-policy
  - networking/cdn-error-response-poisoning
  - networking/referer-header
sources:
  - blog/2026-05-14-aws-cloudfront-요청-헤더-기반-컨텐츠-캐싱
created: 2026-05-14
updated: "2026-05-14"
---

# CloudFront Cache Key

## 정의
> CloudFront가 캐시 hit/miss를 판단할 때 사용하는 합성 식별자. 기본은 URL이고, Cache Policy 설정에 따라 헤더/쿠키/쿼리스트링이 합쳐진다.

## 왜 존재하는가
같은 URL이라도 응답이 달라야 하는 경우가 많다(언어, Referer, A/B 그룹 등). 그 차이를 키에 반영하지 않으면 잘못된 응답이 다른 사용자에게 돌아간다.

## 어떤 문제를 해결하는가
"URL만 같으면 같은 응답"이 깨지는 모든 상황 — 헤더에 따라 응답이 분기되는 정책, 쿠키 기반 분기, 쿼리스트링 기반 변형 — 을 캐시 레벨에서 정확히 표현한다.

## 핵심 특징
- 기본 키: HTTP method + URL.
- Cache Policy에서 명시한 헤더/쿠키/쿼리스트링이 키에 합쳐진다.
- 키 구성요소가 많을수록 cardinality가 늘어 hit rate가 떨어진다.
- 캐시 키와 origin으로 forward되는 항목은 별개 (Origin Request Policy).

## 장점
- "응답이 달라야 하는" 분기를 캐시 레벨에서 정확히 분리할 수 있다.
- [[networking/cdn-error-response-poisoning|에러 응답 캐시 오염]] 같은 함정을 cache key 분리로 회피.

## 단점 / 트레이드오프
- Header를 키에 넣을수록 hit rate 하락. 트래픽이 작은 origin은 한꺼번에 부하가 갈 수 있다.
- 키 카디널리티 폭발은 캐시 메모리도 잡아먹는다.

## 실무 사용 사례
- Referer를 키에 포함시켜 정상/외부 요청 응답을 분리한 hotlink 차단 케이스 ([[networking/referer-based-access-control]]).
- Accept-Language별 응답 분리.

## 주의할 점
- 캐시 키에 포함하지 않은 헤더 값으로 응답을 분기하면 즉시 cross-user 누설 위험.
- "차단을 위한 403"도 응답이다. 차단 로직 이전에 키 분리부터 ([[networking/cdn-error-response-poisoning]]).

## 관련 개념
- [[aws/cloudfront/cache-policy|Cache Policy]]
- [[networking/cdn-error-response-poisoning|CDN Error Response Poisoning]]
- [[networking/referer-header|Referer Header]]

## 관련 Source
- [[sources/blog/2026-05-14-aws-cloudfront-요청-헤더-기반-컨텐츠-캐싱]]
