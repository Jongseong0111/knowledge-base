---
id: cloudfront
title: AWS CloudFront
aliases:
  - CloudFront
  - AWS CDN
category: aws/cloudfront
type: concept
parents: []
children:
  - aws/cloudfront/cache-policy
  - aws/cloudfront/cache-key
  - aws/cloudfront/behavior
  - aws/cloudfront/function
  - aws/lambda-at-edge
related: []
sources:
  - blog/2026-05-14-aws-cloudfront-요청-헤더-기반-컨텐츠-캐싱
created: 2026-05-14
updated: "2026-05-14"
---

# AWS CloudFront

## 정의
> AWS의 글로벌 CDN 서비스. Origin 앞에 edge POP를 두고 응답을 캐싱·전송한다.

## 왜 존재하는가
Origin이 모든 지역의 사용자에게 직접 응답하면 지연도 크고 비용도 비싸다. Edge에서 캐싱·압축·라우팅을 처리해서 latency와 origin 부하를 낮춘다.

## 어떤 문제를 해결하는가
글로벌 사용자에 대한 응답 지연, origin 트래픽 비용, 단순 access control(헤더 기반, 지역 기반 등) 같은 문제를 edge 레벨에서 처리한다.

## 핵심 특징
- 응답을 캐싱하는 단위는 [[aws/cloudfront/cache-key|Cache Key]]로 결정된다.
- 라우팅·캐시 규칙은 [[aws/cloudfront/behavior|Behavior]] 단위로 묶인다.
- Edge에서 코드 실행이 필요하면 [[aws/cloudfront/function|CloudFront Function]] 또는 [[aws/lambda-at-edge|Lambda@Edge]]를 쓴다.
- HTTPS, 압축, gzip/brotli, signed URL/cookie, OAC 등 다양한 부가 기능.

## 장점
- Origin 부하·egress 비용 절감.
- Edge 코드 실행으로 가벼운 요청 조작이 가능.

## 단점 / 트레이드오프
- 캐시 키 설계 실수가 곧 cache poisoning/hit rate 저하로 이어진다 ([[networking/cdn-error-response-poisoning]]).
- 정책 변경 배포 시간(예: Lambda@Edge replication)이 길 수 있음.

## 실무 사용 사례
- 이미지/정적 파일 CDN.
- API 응답 캐싱.
- Referer/header 기반 접근 제어 ([[networking/referer-based-access-control]]).

## 주의할 점
- "URL이 같다" = "응답이 같다"는 가정이 기본값. 헤더·쿠키·쿼리스트링을 캐시 키에 넣을지 명시적으로 정해야 한다 ([[aws/cloudfront/cache-policy]]).

## 관련 개념
- [[aws/cloudfront/cache-policy|Cache Policy]]
- [[aws/cloudfront/cache-key|Cache Key]]
- [[aws/cloudfront/behavior|Behavior]]
- [[aws/cloudfront/function|CloudFront Function]]
- [[aws/lambda-at-edge|Lambda@Edge]]

## 관련 Source
- [[sources/blog/2026-05-14-aws-cloudfront-요청-헤더-기반-컨텐츠-캐싱]]
