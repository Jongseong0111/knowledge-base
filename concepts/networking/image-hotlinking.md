---
id: image-hotlinking
title: Image Hotlinking
aliases:
  - hotlinking
  - image leeching
  - 이미지 무단 임베드
category: networking
type: concept
parents: []
children: []
related:
  - networking/referer-based-access-control
  - networking/referer-header
sources:
  - blog/2026-05-14-aws-cloudfront-요청-헤더-기반-컨텐츠-캐싱
created: 2026-05-14
updated: "2026-05-14"
---

# Image Hotlinking

## 정의
> 외부 사이트가 우리 도메인의 이미지 URL을 그대로 임베드/링크해서 우리 origin/CDN에서 트래픽이 발생하게 만드는 행위.

## 왜 존재하는가
(N/A — 외부의 행위 패턴)

## 어떤 문제를 해결하는가
(N/A)

## 핵심 특징
- 트래픽 비용이 우리 쪽으로 전가된다.
- "이미지 URL이 공개돼 있다"는 기본 가정 위에 발생한다.
- 외부 플랫폼이 상품 상세에 우리 이미지 URL을 그대로 노출시키는 패턴이 흔하다.

## 장점
(N/A)

## 단점 / 트레이드오프
- 의미 있는 비율의 트래픽(이 source의 케이스에선 웹만 ~3%)이 도메인 외부에서 발생한다.
- 모바일 앱까지 포함하면 비율은 더 커진다.

## 실무 사용 사례
- 외부 플랫폼이 상품 상세에 우리 CloudFront 이미지를 그대로 가져가 사용 → 우리 CDN 트래픽 비용 발생.

## 주의할 점
- 차단 정책 도입 시 정상 사용자(파트너, 자체 모바일 앱) 트래픽까지 막지 않도록 화이트리스트·예외 룰 설계.

## 관련 개념
- [[networking/referer-based-access-control|Referer-based Access Control]]
- [[networking/referer-header|HTTP Referer]]

## 관련 Source
- [[sources/blog/2026-05-14-aws-cloudfront-요청-헤더-기반-컨텐츠-캐싱]]
