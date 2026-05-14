---
id: cdn-error-response-poisoning
title: CDN Error Response Poisoning
aliases:
  - cached 403 trap
  - 차단 응답 캐싱 함정
  - cache poisoning by error
category: networking
type: concept
parents: []
children: []
related:
  - aws/cloudfront-cache-key
  - networking/referer-based-access-control
sources:
  - blog/2026-05-14-aws-cloudfront-요청-헤더-기반-컨텐츠-캐싱
created: 2026-05-14
updated: "2026-05-14"
---

# CDN Error Response Poisoning

## 정의
> Cache key가 분리되지 않은 상태에서 일부 요청에 대한 에러 응답(예: 403)이 캐싱되어, 같은 URL을 부르는 정상 요청자에게도 그 에러 응답이 돌아가는 함정.

## 왜 존재하는가
CDN의 기본은 "URL이 같으면 같은 응답." 이 가정 위에 access control을 응답 분기로만 처리하면, 그 분기가 만든 에러 응답까지 캐싱 대상이 된다.

## 어떤 문제를 해결하는가
(N/A — 해결책이 아닌 함정 패턴)

## 핵심 특징
- 증상: 차단 룰을 켠 직후 정상 사용자에게서도 403/4xx가 보이기 시작한다.
- 원인: edge 함수의 403 응답이 cache key에 access-decision 변수가 빠진 채 캐싱됨.
- 해결: access decision의 입력(Referer, 인증 토큰 hash 등)을 cache key에 포함시켜 정상/차단 응답을 서로 다른 캐시 엔트리로 분리 ([[aws/cloudfront-cache-key]]).
- 보조: 에러 응답에 `Cache-Control: no-store`를 명시.

## 장점
(N/A)

## 단점 / 트레이드오프
- 키에 access-decision 변수를 넣으면 hit rate가 떨어진다. 정상/차단 트래픽 비율에 따라 영향이 달라진다.

## 실무 사용 사례
- CloudFront Function으로 Referer 차단 정책을 추가하면서 cache policy에 Referer를 미리 넣어 둔 케이스 (이 source — 함정을 사전에 회피).

## 주의할 점
- 차단 룰을 켜기 전에 "차단 응답이 어떤 cache key 아래 들어가는가"를 먼저 묻기.
- "정상은 200, 외부는 403"이라는 의도가 캐시 키에 반영돼야 비로소 안전하다.

## 관련 개념
- [[aws/cloudfront-cache-key|CloudFront Cache Key]]
- [[networking/referer-based-access-control|Referer-based Access Control]]

## 관련 Source
- [[sources/blog/2026-05-14-aws-cloudfront-요청-헤더-기반-컨텐츠-캐싱]]
