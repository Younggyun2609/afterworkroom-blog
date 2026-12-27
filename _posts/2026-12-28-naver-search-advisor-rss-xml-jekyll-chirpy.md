---
title: "네이버 서치어드바이저 RSS 제출 오류 해결 방법 (Jekyll Chirpy)"
description: "GitHub Pages(Jekyll Chirpy)의 기본 feed.xml(Atom 1.0)이 네이버 서치어드바이저 RSS 제출에서 거절될 때, 루트에 RSS 2.0 형식의 rss.xml을 추가해 제출한 실제 기록입니다."
date: 2026-12-28 07:15:00 +0900
categories: [웹사이트 제작·배포]
tags: [GitHubPages, Jekyll, Chirpy, 네이버서치어드바이저, RSS, rss.xml, SEO]
---

> **3줄 핵심 요약**
> - Jekyll Chirpy 테마가 기본으로 만드는 `/feed.xml`은 **Atom 1.0 형식**이며, 네이버 서치어드바이저 RSS 제출 거절의 원인으로 추정됩니다(정확한 거절 사유는 미확인).
> - 저장소 루트에 **`rss.xml`(RSS 2.0 + Liquid 템플릿)** 파일 하나(29줄)를 직접 추가해 `git push`했고, `https://afterworkroom.com/rss.xml`에서 `HTTP/2 200` (`content-type: application/xml`) 응답과 네이버 서치어드바이저 RSS 제출 완료를 확인했습니다.
> - 기존 Atom 피드 구독 환경을 유지하기 위해 `feed.xml`은 변경하지 않았습니다.

GitHub Pages에 Jekyll Chirpy 블로그(`afterworkroom.com`)를 올린 뒤 구글 서치콘솔과 네이버 서치어드바이저에 사이트를 등록했습니다. 사이트맵은 통과했는데, 네이버 서치어드바이저 **RSS 제출** 단계에서 Chirpy 기본 피드(`feed.xml`)가 거절됐습니다. 실제로 해결한 과정을 기록합니다.

## 1. 어떤 오류이고 해결 결과는 무엇인가?

- **환경**: GitHub Pages + Jekyll(`Chirpy` 테마) + GitHub Actions 자동 배포(`pages-deploy.yml`) + 커스텀 도메인 `afterworkroom.com`
- **증상**: 2026-12-26 네이버 서치어드바이저에서 사이트 소유 확인을 마친 뒤 기본 피드 `/feed.xml`을 넣었으나 제출이 받아들여지지 않았습니다.
- **최종 결과**: 저장소 루트에 `rss.xml`(RSS 2.0)을 추가해 커밋(`1eb35fd`)·배포했고, `HTTP/2 200` 응답 확인 및 네이버 서치어드바이저 RSS 제출 완료까지 확인했습니다. (별도 RSS 규격 유효성 검사기 통과 여부는 별도로 확인하지 않았습니다.)

| 주소 | 형식 | 응답 확인 (2026-12-28) | 용도 |
| --- | --- | --- | --- |
| `https://afterworkroom.com/feed.xml` | Atom 1.0 (테마 기본) | `HTTP/2 200` · `application/xml` | 기존 Atom 피드 구독 환경 유지 |
| `https://afterworkroom.com/rss.xml` | RSS 2.0 (직접 추가) | `HTTP/2 200` · `application/xml` | 네이버 서치어드바이저 RSS 제출 |

## 2. 왜 이 오류가 발생했는가?

Jekyll Chirpy는 내부적으로 `jekyll-feed` 플러그인을 통해 `/feed.xml`을 자동 생성합니다. 이 파일은 **RSS 2.0이 아니라 Atom 1.0 규격**입니다.

네이버 제출기 내부의 정확한 파싱 거절 사유는 공개되지 않아 **Atom 1.0 형식 비호환이 원인으로 추정됩니다(미확인).**

## 3. 어떻게 해결했는가? (복붙용 `rss.xml` 29줄)

기존 `feed.xml`을 변경하지 않고, **저장소 루트에 `rss.xml` 파일 하나만 추가**했습니다.

1. 저장소 루트(`/`)에 `rss.xml`을 새로 만듭니다. (아래 전체 코드를 그대로 복사해 붙여 넣으면 됩니다.)
2. `git add rss.xml` → `git commit` → `git push`로 GitHub Actions 배포를 돌립니다.
3. 배포 완료 후 `https://본인도메인/rss.xml`을 브라우저로 열어 `<rss version="2.0">`과 최근 글 `<item>` 목록이 보이는지 확인합니다.
4. 네이버 서치어드바이저 → `요청` → `RSS 제출`에 `https://본인도메인/rss.xml`을 입력해 제출합니다.

```xml
---
layout: none
permalink: /rss.xml
sitemap: false
---
<?xml version="1.0" encoding="UTF-8"?>
<rss version="2.0" xmlns:atom="http://www.w3.org/2005/Atom">
  <channel>
    <title>{{ site.title | xml_escape }}</title>
    <link>{{ site.url }}/</link>
    <description>{{ site.description | xml_escape }}</description>
    <language>ko-KR</language>
    <atom:link href="{{ site.url }}/rss.xml" rel="self" type="application/rss+xml" />
    {%- for post in site.posts %}
    <item>
      <title>{{ post.title | xml_escape }}</title>
      <link>{{ site.url }}{{ post.url }}</link>
      <guid isPermaLink="true">{{ site.url }}{{ post.url }}</guid>
      <pubDate>{{ post.date | date_to_rfc822 }}</pubDate>
      {%- if post.description %}
      <description>{{ post.description | xml_escape }}</description>
      {%- endif %}
      {%- for category in post.categories %}
      <category>{{ category | xml_escape }}</category>
      {%- endfor %}
    </item>
    {%- endfor %}
  </channel>
</rss>
```

**핵심 포인트 3가지**

- `layout: none`: 테마 HTML 레이아웃이 XML 앞뒤에 붙는 걸 막아 줍니다.
- `sitemap: false`: `sitemap.xml`에 RSS 파일 자체가 검색 대상 페이지로 섞이지 않게 뺍니다.
- `xml_escape` · `date_to_rfc822`: 제목·설명의 `&`, `<` 같은 특수문자와 발행일 형식을 RSS 2.0 규격에 맞게 자동 변환합니다.

## 4. 해결되지 않는다면 무엇을 확인해야 하는가?

- **배포 파일에 `<rss`가 없고 HTML이 보이는 경우**: 파일 맨 위 프런트매터(`--- ... ---`)에 `layout: none`이 빠졌거나, 앞줄에 빈 줄이 들어가 Liquid가 처리되지 않은 것입니다.
- **`site.url`이 비어 있거나 `github.io`로 찍히는 경우**: `_config.yml`의 `url:` 항목이 실제 커스텀 도메인(`https://afterworkroom.com`)으로 되어 있는지 확인합니다.
- **PWA·브라우저 캐시로 예전 응답이 보이는 경우**: 응답 헤더(`curl -sI https://본인도메인/rss.xml`)에서 캐시 상태를 확인하고, `curl -s https://본인도메인/rss.xml`로 실제 XML 본문을 확인합니다.

## 5. 최종 확인 및 참고 자료

- **실제 커밋**: `1eb35fd` (2026-12-26 08:38 KST, `rss.xml` 29줄 추가)
- **실측 확인**: 2026-12-28 `curl -sI` 기준 `/rss.xml`·`/feed.xml` 모두 `HTTP/2 200`, `content-type: application/xml`
- **공식 참고**:
  - [Jekyll 공식 문서 — Liquid Filters(`xml_escape`, `date_to_rfc822`)](https://jekyllrb.com/docs/liquid/filters/) (2026-12-28 확인)
  - [RSS 2.0 Specification](https://www.rssboard.org/rss-specification) (2026-12-28 확인)
  - [네이버 서치어드바이저 웹마스터 도구](https://searchadvisor.naver.com/) (2026-12-26 제출 확인)

**함께 보면 좋은 글**

- [GitHub Pages HTTPS 인증서 발급 안 될 때 해결법｜인증서 발급 7시간 멈춤 사례](/posts/github-pages-https-certificate-stuck-cloudflare/)
- [크몽 서비스 심사 반려 해결법｜메인 이미지 수정 후 재제출한 실제 사례](/posts/kmong-review-rejected-resubmitted-approved/)

> **결과 요약**
> - **소요 시간**: 약 10분 (`rss.xml` 작성·배포·제출)
> - **실제 비용**: 0원
> - **최종 결과**: `/rss.xml` `HTTP/2 200` 응답 확인 및 네이버 서치어드바이저 RSS 제출 완료 (RSS 규격 유효성 검사기 별도 확인 미실시)
> - **재현 조건**: Jekyll / GitHub Pages / Chirpy 테마 (`_config.yml`에 `url` 설정 필수)
> - **마지막 검증일**: 2026-12-28
