---
id: function
title: CloudFront Function
aliases:
  - CloudFront Functions
  - CFF
category: aws/cloudfront
type: concept
parents:
  - aws/cloudfront/cloudfront
children: []
related:
  - aws/lambda-at-edge
  - aws/cloudfront/behavior
sources:
  - blog/2026-05-14-aws-cloudfront-요청-헤더-기반-컨텐츠-캐싱
created: 2026-05-14
updated: "2026-05-14"
---

# CloudFront Function

## 정의
> CloudFront Edge에서 viewer-request/response 단계에 도는 경량 JavaScript 실행 환경. 매우 짧은 latency·매우 낮은 비용 대신 기능과 자원 한계가 좁다.

## 왜 존재하는가
헤더/URL 수준의 단순 변경(redirect, header rewrite, 단순 차단)을 Lambda@Edge로 돌리는 건 과하다. 더 가벼운 옵션이 필요했다.

## 어떤 문제를 해결하는가
요청 1건당 sub-millisecond 수준의 추가 지연으로 단순 edge 로직을 실행한다.

## 핵심 특징
- viewer-request, viewer-response 단계만 지원.
- 외부 호출, 파일시스템 접근 없음.
- 메모리·CPU·실행 시간 매우 제한적.
- 배포가 [[aws/lambda-at-edge|Lambda@Edge]]보다 훨씬 빠르다.

## 장점
- 비용·지연이 매우 낮다.
- 배포 사이클이 빠르다.

## 단점 / 트레이드오프
- 외부 API 호출, 큰 페이로드, request body 접근 같은 케이스는 못 한다 → Lambda@Edge로.
- Origin request/response 단계 hooks가 없다.

## 실무 사용 사례
- Referer 화이트리스트로 403 반환 (이 source).
- 단순 header rewrite, redirect.

## 주의할 점
- 차단 응답이 캐싱되지 않도록 cache key 분리 ([[networking/cdn-error-response-poisoning]]).

## 관련 개념
- [[aws/lambda-at-edge|Lambda@Edge]]
- [[aws/cloudfront/behavior|Behavior]]

## 관련 Source
- [[sources/blog/2026-05-14-aws-cloudfront-요청-헤더-기반-컨텐츠-캐싱]]
