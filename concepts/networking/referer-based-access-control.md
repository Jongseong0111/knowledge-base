---
id: referer-based-access-control
title: Referer-based Access Control
aliases:
  - hotlink prevention
  - Referer 화이트리스트
  - Referer 블랙리스트
category: networking
type: concept
parents: []
children: []
related:
  - networking/referer-header
  - networking/image-hotlinking
  - networking/cdn-error-response-poisoning
  - aws/cloudfront-cache-key
sources:
  - blog/2026-05-14-aws-cloudfront-요청-헤더-기반-컨텐츠-캐싱
created: 2026-05-14
updated: "2026-05-14"
---

# Referer-based Access Control

## 정의
> 요청의 [[networking/referer-header|Referer]] 값을 화이트리스트/블랙리스트와 비교해 허용 여부를 결정하는 패턴. 주로 image hotlink 차단에 쓰인다.

## 왜 존재하는가
외부 플랫폼이 우리 자산 URL을 그대로 가져다 쓰면 무단 트래픽이 우리 비용으로 발생한다. 가벼운 차단이 필요했다.

## 어떤 문제를 해결하는가
일반 브라우저 환경에서 외부 사이트 임베드/스크래핑으로 들어오는 요청을 거른다.

## 핵심 특징
- "정공법"이 아니라 "현실적 완화 조치." Referer는 조작·누락 가능.
- CDN에서 적용할 때는 차단 응답(403)이 캐싱돼서 정상 사용자에게 가지 않도록 [[aws/cloudfront-cache-key|cache key]] 분리가 필요 ([[networking/cdn-error-response-poisoning]]).
- 화이트리스트(허용 목록) vs 블랙리스트(차단 목록) 운영 비용이 다르다.

## 장점
- 구현이 단순하고 origin 변경 없이 edge에서 끝낼 수 있다.
- 트래픽·비용 통제에 효과적.

## 단점 / 트레이드오프
- 보안적으로 약함. 모바일 앱/CLI에서는 우회 가능.
- "Referer 없는 정상 요청"을 차단 대상에서 빼는 룰을 추가로 두어야 한다.
- 외부 플랫폼이 추가·변경되면 deny-list 업데이트 운영이 따라온다.

## 실무 사용 사례
- CloudFront Function이 Referer를 보고 deny-list면 403 반환하는 구성 (이 source).
- Origin 직접 차단보다 edge 차단이 일반적.

## 주의할 점
- 정공법은 signed URL/cookie, Origin Access Control(OAC) 같은 인증 기반 방법. Referer 기반은 보조 수단으로만.
- 알람: Referer별 4xx/2xx 분포를 모니터링해서 새 abusing platform을 조기 발견.

## 관련 개념
- [[networking/referer-header|HTTP Referer]]
- [[networking/image-hotlinking|Image Hotlinking]]
- [[networking/cdn-error-response-poisoning|CDN Error Response Poisoning]]
- [[aws/cloudfront-cache-key|CloudFront Cache Key]]

## 관련 Source
- [[sources/blog/2026-05-14-aws-cloudfront-요청-헤더-기반-컨텐츠-캐싱]]
