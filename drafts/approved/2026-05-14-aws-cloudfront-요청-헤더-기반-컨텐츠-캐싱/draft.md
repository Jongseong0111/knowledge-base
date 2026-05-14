---
id: draft-2026-05-14-aws-cloudfront-요청-헤더-기반-컨텐츠-캐싱
draft_for: blog/2026-05-14-aws-cloudfront-요청-헤더-기반-컨텐츠-캐싱
created: 2026-05-14T00:00:00Z
type: draft
status: pending
---

# Draft: [AWS] Cloudfront - 요청 헤더 기반 컨텐츠 캐싱

## 1. Source 정보
- **title**: [AWS] Cloudfront - 요청 헤더 기반 컨텐츠 캐싱
- **url**: https://blog.naver.com/leon1111/224282632525
- **source_type**: blog
- **captured**: 2026-05-14
- **author**: hkja
- **published**: 2026-05-12
- **language**: ko

## 2. 변경 사항 요약
- New concepts (10):
  - aws/cloudfront
  - aws/cloudfront-cache-policy
  - aws/cloudfront-cache-key
  - aws/cloudfront-behavior
  - aws/cloudfront-function
  - aws/lambda-at-edge
  - networking/referer-header
  - networking/referer-based-access-control
  - networking/image-hotlinking
  - networking/cdn-error-response-poisoning
- Updated concepts: (none — no overlap with existing 17 concepts in KB)
- Proposed tree:
```
concepts/
├── aws/
│   ├── cloudfront.md
│   ├── cloudfront-cache-policy.md
│   ├── cloudfront-cache-key.md
│   ├── cloudfront-behavior.md
│   ├── cloudfront-function.md
│   └── lambda-at-edge.md
└── networking/
    ├── referer-header.md
    ├── referer-based-access-control.md
    ├── image-hotlinking.md
    └── cdn-error-response-poisoning.md
```

## 3. 파일별 미리보기 (위치)
- `files/concepts/aws/cloudfront.md` — AWS의 CDN 서비스. 이 글의 모든 다른 CloudFront 개념의 부모.
- `files/concepts/aws/cloudfront-cache-policy.md` — 어떤 헤더/쿠키/쿼리스트링을 cache key에 포함시킬지 정의하는 resource. 헤더는 최대 10개.
- `files/concepts/aws/cloudfront-cache-key.md` — CloudFront가 캐시 hit/miss를 판단하는 합성 키. Header-based caching의 정확한 정의.
- `files/concepts/aws/cloudfront-behavior.md` — path pattern 단위로 라우팅과 cache policy를 묶는 단위.
- `files/concepts/aws/cloudfront-function.md` — Edge에서 도는 경량 JS 함수. viewer-request/response 단계.
- `files/concepts/aws/lambda-at-edge.md` — Edge에서 도는 full Lambda. CloudFront Function보다 무겁고 강력.
- `files/concepts/networking/referer-header.md` — HTTP Referer 헤더의 정의, 누락/조작 가능성.
- `files/concepts/networking/referer-based-access-control.md` — Referer로 hotlink을 막는 패턴, 한계와 trade-off.
- `files/concepts/networking/image-hotlinking.md` — 외부 사이트가 우리 자산을 직접 참조해 무단 트래픽이 발생하는 문제.
- `files/concepts/networking/cdn-error-response-poisoning.md` — 에러 응답이 cache key 분리 없이 캐싱되어 정상 사용자에게도 돌아가는 함정.

## 4. 중복/alias 자동 체크 결과
- 기존 17 concepts (k8s/zombie-container 도메인) 와 candidate 10 사이에 키워드 중첩 0건. 모두 신규.

## 6. 내가 가진 질문
- CloudFront Function vs Lambda@Edge: 단순 Referer 체크의 비용/지연 차이와 권장 경계?
- Cache Key에 헤더를 넣었을 때 실제 hit rate 영향은 어떻게 측정/허용하는가?
- Origin Access Control, signed URL/cookie 같은 정공법이 hotlink 방어로 더 적합한 경우는?
- Referer가 없는 정상 트래픽(privacy browser, 네이티브 앱)을 차단에서 제외하는 방법?
- 새 abusing platform을 조기에 발견하려면 어떤 metric (Referer별 4xx/2xx 분포)이 필요한가?

## 7. Review checklist
- [ ] 개념 분해 입자도 적절한가 (특히 `cloudfront-cache-key`와 `cloudfront-cache-policy`를 분리할 만한가, 합쳐도 되는가)
- [ ] `cdn-error-response-poisoning`이 별도 개념인지, `cloudfront-cache-key` 안의 한 섹션이어야 하는지
- [ ] `referer-based-access-control`을 networking/security/ 같은 서브카테고리로 옮길지 (지금은 networking/ 평면)
- [ ] parents/children/related 정확한가
- [ ] 정의 1줄로 명확한가
- [ ] 누락된 trade-off 없나 (Signed URL/Cookie, OAC와의 비교가 빠져 있음)

## 8. Approve 시 적용될 변경
- create 10개:
  - `files/concepts/aws/cloudfront.md` → `concepts/aws/cloudfront.md`
  - `files/concepts/aws/cloudfront-cache-policy.md` → `concepts/aws/cloudfront-cache-policy.md`
  - `files/concepts/aws/cloudfront-cache-key.md` → `concepts/aws/cloudfront-cache-key.md`
  - `files/concepts/aws/cloudfront-behavior.md` → `concepts/aws/cloudfront-behavior.md`
  - `files/concepts/aws/cloudfront-function.md` → `concepts/aws/cloudfront-function.md`
  - `files/concepts/aws/lambda-at-edge.md` → `concepts/aws/lambda-at-edge.md`
  - `files/concepts/networking/referer-header.md` → `concepts/networking/referer-header.md`
  - `files/concepts/networking/referer-based-access-control.md` → `concepts/networking/referer-based-access-control.md`
  - `files/concepts/networking/image-hotlinking.md` → `concepts/networking/image-hotlinking.md`
  - `files/concepts/networking/cdn-error-response-poisoning.md` → `concepts/networking/cdn-error-response-poisoning.md`
- source-finalize: `sources/blog/2026-05-14-aws-cloudfront-요청-헤더-기반-컨텐츠-캐싱.md`
- commit_message: `kb: ingest [AWS] Cloudfront - 요청 헤더 기반 컨텐츠 캐싱 (10 concepts)`
