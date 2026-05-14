---
id: lambda-at-edge
title: Lambda@Edge
aliases:
  - "Lambda at Edge"
  - L@E
category: aws
type: concept
parents:
  - aws/cloudfront/cloudfront
children: []
related:
  - aws/cloudfront/function
  - aws/cloudfront/behavior
sources:
  - blog/2026-05-14-aws-cloudfront-요청-헤더-기반-컨텐츠-캐싱
created: 2026-05-14
updated: "2026-05-14"
---

# Lambda@Edge

## 정의
> CloudFront Edge에서 viewer-request, origin-request, origin-response, viewer-response 4단계에 도는 Lambda 함수. CloudFront Function보다 무겁고 강력.

## 왜 존재하는가
Edge에서 외부 API 호출, request body 접근, 복잡한 로직이 필요한 경우가 있다. CloudFront Function의 한계를 넘는 곳에서 이를 채운다.

## 어떤 문제를 해결하는가
Edge 단에서 origin까지 못 보내는 정책 결정(인증, 동적 redirect, A/B 분기)을 가능하게 한다.

## 핵심 특징
- 4개 trigger 지점(viewer/origin × request/response).
- 외부 호출, 파일 처리 가능.
- 배포가 느리다 (전 region replication).
- 비용·지연이 [[aws/cloudfront/function]]보다 비싸다.

## 장점
- Edge에서 복잡한 로직.

## 단점 / 트레이드오프
- 배포 시간이 길어 운영 변경이 느림.
- 비용·지연이 CloudFront Function 대비 비싸다.
- 디버깅·로깅이 다지역 CloudWatch에 흩어진다.

## 실무 사용 사례
- Referer deny-list로 차단 + 외부 service 검증을 같이 하는 경우.
- 동적 redirect, 인증된 사용자에 따른 분기.

## 주의할 점
- 단순 차단·rewrite는 [[aws/cloudfront/function]]으로 가는 게 일반적으로 더 낫다.

## 관련 개념
- [[aws/cloudfront/function|CloudFront Function]]
- [[aws/cloudfront/behavior|Behavior]]

## 관련 Source
- [[sources/blog/2026-05-14-aws-cloudfront-요청-헤더-기반-컨텐츠-캐싱]]
