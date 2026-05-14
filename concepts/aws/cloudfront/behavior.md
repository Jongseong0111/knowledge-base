---
id: behavior
title: CloudFront Behavior
aliases:
  - Behavior
  - 동작
  - cache behavior
category: aws/cloudfront
type: concept
parents:
  - aws/cloudfront/cloudfront
children: []
related:
  - aws/cloudfront/cache-policy
  - aws/cloudfront/function
  - aws/lambda-at-edge
sources:
  - blog/2026-05-14-aws-cloudfront-요청-헤더-기반-컨텐츠-캐싱
created: 2026-05-14
updated: "2026-05-14"
---

# CloudFront Behavior

## 정의
> CloudFront Distribution 안에서 path pattern 단위로 어떤 Origin, Cache Policy, Edge 함수를 묶을지 정의하는 라우팅 단위.

## 왜 존재하는가
하나의 도메인 안에서도 path별로 다른 origin/캐시/보안 정책이 필요하다. Behavior가 그 분기를 표현한다.

## 어떤 문제를 해결하는가
"이 URL 패턴은 다른 origin / 다른 캐시 정책 / 다른 edge 함수"를 한 distribution 안에서 깔끔히 표현.

## 핵심 특징
- path pattern (예: `/image/*`)으로 매칭, 첫 매치 우선.
- 각 Behavior에 [[aws/cloudfront/cache-policy|Cache Policy]] 1개, viewer/origin request response 단계에 함수 0~1개씩 연결.
- Origin Request Policy로 origin forward 항목을 별도 제어.

## 장점
- Distribution 분리 없이도 path별 정책 분기 가능.

## 단점 / 트레이드오프
- Behavior가 많아지면 매칭 순서 관리가 복잡해진다.
- Path pattern 매칭이 prefix가 아닌 glob 스타일이라 의도와 다른 매치를 만들기 쉽다.

## 실무 사용 사례
- 이미지 path에만 Referer 기반 cache policy + CloudFront Function 차단을 거는 케이스.

## 주의할 점
- Cache policy를 새로 만들었으면 Behavior에 연결해야 발효 — 이걸 잊으면 정책 변경이 무효.

## 관련 개념
- [[aws/cloudfront/cache-policy|Cache Policy]]
- [[aws/cloudfront/function|CloudFront Function]]
- [[aws/lambda-at-edge|Lambda@Edge]]

## 관련 Source
- [[sources/blog/2026-05-14-aws-cloudfront-요청-헤더-기반-컨텐츠-캐싱]]
