---
id: 2026-05-14-aws-cloudfront-요청-헤더-기반-컨텐츠-캐싱
title: "[AWS] Cloudfront - 요청 헤더 기반 컨텐츠 캐싱"
source_type: blog
url: https://blog.naver.com/leon1111/224282632525
author: hkja
published: 2026-05-12
captured: 2026-05-14
language: ko
type: source
extracted_concepts:
  - aws/cloudfront/cloudfront
  - aws/cloudfront/cache-policy
  - aws/cloudfront/cache-key
  - aws/cloudfront/behavior
  - aws/cloudfront/function
  - aws/lambda-at-edge
  - networking/referer-header
  - networking/referer-based-access-control
  - networking/image-hotlinking
  - networking/cdn-error-response-poisoning
related_concepts: []
status: archived
local_archive: ""
---

## 요약
운영 중인 서비스의 CloudFront URL이 외부 플랫폼에 그대로 노출돼 무단 트래픽이 발생하던 상황에서, Referer 헤더를 캐시 키에 포함시키고 허용되지 않은 Referer에 CloudFront Function으로 403을 반환하는 식으로 hotlink을 차단한 케이스. 핵심은 "캐시 키 분리 없이 403만 반환하면 그 403 자체가 캐시돼서 정상 요청자에게도 돌아간다"는 함정과, 그래서 Referer를 cache key에 넣어 정상/외부 응답을 분리해야 한다는 점.

## 핵심 주장
- CloudFront는 기본적으로 URL 기준으로 캐시한다. 호출자가 다르더라도 같은 URL이면 같은 캐시가 반환된다.
- CloudFront의 Header-based caching을 켜면 특정 HTTP 헤더 값을 cache key에 포함시켜 응답을 분리할 수 있다.
- 캐시 키 분리 없이 외부 Referer에 403만 응답하면 그 403이 캐싱되어 이후 정상 요청자에게도 403이 돌아간다.
- 이를 방지하려면 Cache Key에 Referer 헤더를 넣어 정상 요청과 외부 요청이 서로 다른 캐시 엔트리를 갖게 만들어야 한다.
- 이미지 URL 자체가 공개돼 있으므로 이 방식은 완벽한 보안이 아니라 "일반적인 웹 사용 환경에서의 제한"에 가깝다.
- 모바일 앱이나 직접 HTTP 호출에서는 Referer가 없거나 조작 가능하므로 차단 효과가 약하다.
- 캐시 키에 포함할 헤더는 CloudFront Cache Policy에서 최대 10개까지 지정 가능, Query String도 함께 설정 가능.

## 내가 가진 질문
- CloudFront Function vs Lambda@Edge: 단순 Referer 체크의 경우 비용/지연 차이가 얼마나 되는가? 권장 경계는?
- Cache Key에 헤더를 넣으면 hit rate가 떨어진다. 실제로 hit rate 변화를 정량적으로 어떻게 측정/허용하나?
- Origin Access Control (OAC), 또는 signed URL/signed cookie 같은 다른 정공법이 hotlink 방어로 더 적합하지 않은가? 이번 사례에서 Referer를 고른 trade-off는?
- "Referer 없는 정상 트래픽"(privacy browser, 네이티브 앱)을 어떻게 구분해서 차단에서 제외할 수 있는가?
- 외부 플랫폼 신규 추가/제거 시 deny-list 업데이트 운영(deploy latency: CloudFront Function vs Lambda@Edge)은 어느 쪽이 운영 부담이 적은가?
- 새 abusing platform을 조기에 발견하려면 어떤 metric을 두어야 하나 (Referer별 4xx/2xx 분포 등)?

## 추출된 개념
- ✅ aws/cloudfront/cloudfront (new)
- ✅ aws/cloudfront/cache-policy (new)
- ✅ aws/cloudfront/cache-key (new)
- ✅ aws/cloudfront/behavior (new)
- ✅ aws/cloudfront/function (new)
- ✅ aws/lambda-at-edge (new)
- ✅ networking/referer-header (new)
- ✅ networking/referer-based-access-control (new)
- ✅ networking/image-hotlinking (new)
- ✅ networking/cdn-error-response-poisoning (new)

## 메모
