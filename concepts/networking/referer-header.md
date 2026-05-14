---
id: referer-header
title: HTTP Referer Header
aliases:
  - Referer
  - Referer header
  - Referrer header
category: networking
type: concept
parents: []
children: []
related:
  - networking/referer-based-access-control
  - networking/image-hotlinking
sources:
  - blog/2026-05-14-aws-cloudfront-요청-헤더-기반-컨텐츠-캐싱
created: 2026-05-14
updated: "2026-05-14"
---

# HTTP Referer Header

## 정의
> HTTP 요청 헤더 중 하나로, 이 요청을 발생시킨 페이지의 URL을 서버에 알려주는 값. 스펙상 오타(`Referer`)가 그대로 표준이 되었다.

## 왜 존재하는가
서버가 트래픽 출처(어느 페이지에서 link/asset이 호출됐는지)를 알면 분석·접근 제어·attribution이 가능해진다.

## 어떤 문제를 해결하는가
"이 요청이 어디서 시작됐는가"를 명시적인 헤더로 제공한다 — 하지만 신뢰할 수 있는 출처 신호가 아니다.

## 핵심 특징
- privacy 강화 브라우저, `Referrer-Policy: no-referrer`로 누락될 수 있다.
- 네이티브 앱·CLI·직접 HTTP 호출에서는 임의로 조작 가능.
- HTTPS → HTTP cross-scheme 요청에선 보통 누락.

## 장점
- 일반 웹 사용 환경에서 출처를 빠르게 식별할 수 있다.

## 단점 / 트레이드오프
- 보안 신뢰 신호로 쓰면 안 된다. 클라이언트가 자유롭게 조작/누락 가능 ([[networking/referer-based-access-control]]).

## 실무 사용 사례
- 외부 사이트의 image hotlink 차단 ([[networking/image-hotlinking]]).
- 광고/분석에서 traffic source attribution.

## 주의할 점
- 차단에 사용할 때 "Referer 없음" 케이스를 어떻게 처리할지 명시적으로 정해야 한다.
- "보안"이 아니라 "거친 트래픽 제어"의 도구다.

## 관련 개념
- [[networking/referer-based-access-control|Referer-based Access Control]]
- [[networking/image-hotlinking|Image Hotlinking]]

## 관련 Source
- [[sources/blog/2026-05-14-aws-cloudfront-요청-헤더-기반-컨텐츠-캐싱]]
