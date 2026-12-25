---
title: "GitHub Pages HTTPS 인증서 발급 안 될 때 해결법｜인증서 발급 7시간 멈춤 사례"
description: "GitHub Pages에 Cloudflare DNS를 정상 연결했는데도 HTTPS 인증서가 7시간 동안 발급되지 않은 문제를 해결한 실제 사례입니다. DNS 확인부터 Custom domain 재등록, GitHub Actions 재배포까지 단계별로 정리했습니다."
date: 2026-12-26 07:15:00 +0900
categories: [웹사이트 제작·배포]
tags: [GitHubPages, HTTPS, SSL인증서, Cloudflare, 커스텀도메인, DNS]
---

> **3줄 핵심 요약**
> - Cloudflare DNS에 GitHub Pages용 `A` 레코드 4개와 `www` `CNAME`을 정상으로 넣었는데도, `https_certificate: false` 상태로 7시간 동안 HTTPS 인증서 발급이 시작되지 않았습니다.
> - `Settings → Pages → Custom domain`에서 도메인을 `Remove`한 뒤 다시 입력하고 `Save`하자 인증서 상태가 `approved`로 바뀌었고, `Enforce HTTPS`를 켤 수 있었습니다.
> - 인증서 승인 직후 `https://afterworkroom.com`에서 404가 떴습니다. 인증서 문제와는 별개의 문제였고, GitHub Actions 배포 워크플로를 재실행(`rerun`)한 뒤 약 2분 후 `200 OK`로 복구됐습니다.

GitHub Pages에 커스텀 도메인을 붙이면 HTTPS 인증서는 보통 자동으로 발급됩니다. 이번에는 DNS 설정이 정상인데도 7시간째 그대로여서, Pages API와 DNS 레코드를 직접 확인해 조치했습니다. 과정을 **문제 A(인증서 발급 지연)** 와 **문제 B(승인 후 404)** 로 나눠 정리합니다.

## 1. 어떤 오류이고 해결 결과는 무엇인가?

- **환경**: GitHub Pages + Jekyll(Chirpy) + 사용자 지정 GitHub Actions 워크플로(`pages-deploy.yml`) + Cloudflare Registrar·DNS
- **증상**: 2026-12-26 00:19 DNS 레코드 등록·전파 후 `http://afterworkroom.com`은 `200 OK`였지만, 07:03까지 API에서 `https_certificate: false`, `https_enforced: false`
- **오류**: `curl: (60) SSL: no alternative certificate subject name matches target hostname 'afterworkroom.com'`
- **최종 결과**: `state: "approved"` · `https_enforced: true` · `https://afterworkroom.com` `200 OK` · `http://` → `301 -> https://`

| 확인 항목 | 조치 전 (07:03) | 조치 후 (07:06~07:08) |
| --- | --- | --- |
| `https_certificate` | `false` | `state: "approved"` |
| `https_enforced` | `false` | `true` |
| `https://afterworkroom.com` | `curl: (60)` SSL 오류 | `HTTP/2 200` |
| `http://afterworkroom.com` | `200 OK` | `301 -> https://afterworkroom.com/` |

**문제 A**는 인증서가 발급되지 않아 HTTPS가 안 되는 문제, **문제 B**는 인증서 승인 후 HTTPS 접속에서 404가 나는 문제입니다. 원인이 다를 수 있는 별개 문제라 해결 방법도 나눠 적었습니다.

<div class="awr-diagram">
<img src="/assets/img/diagrams/github-pages-dns-https-structure-pc.webp" class="w-awr-pc" alt="Cloudflare DNS에서 GitHub Pages를 거쳐 afterworkroom.com으로 이어지는 연결 구조 도식 — A 레코드 4개(185.199.108~111.153)와 www CNAME(younggyun2609.github.io), Custom domain afterworkroom.com, 인증서 state approved, Enforce HTTPS, HTTPS HTTP/2 200과 HTTP 301 리다이렉트" width="1040" height="520" loading="lazy">
<img src="/assets/img/diagrams/github-pages-dns-https-structure-mobile.webp" class="w-awr-m" alt="Cloudflare DNS에서 GitHub Pages를 거쳐 afterworkroom.com으로 이어지는 연결 구조 도식 — A 레코드 4개(185.199.108~111.153)와 www CNAME(younggyun2609.github.io), Custom domain afterworkroom.com, 인증서 state approved, Enforce HTTPS, HTTPS HTTP/2 200과 HTTP 301 리다이렉트" width="720" height="922" loading="lazy">
</div>

## 2. 왜 이 오류가 발생했나? (확인된 사실 vs 추정)

**확인된 사실 — 2026-12-26 07:03 조회 결과**

- `afterworkroom.com`의 `A` 레코드는 GitHub Pages 공식 IPv4 4개뿐이었습니다: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
- 같은 시점에 `AAAA`, `CNAME`, `CAA` 레코드는 응답이 없었고, `www.afterworkroom.com`의 `CNAME`은 `younggyun2609.github.io.`로 정상이었습니다.
- Cloudflare DNS는 이 사례에서 `DNS only`(회색 구름)로 두었습니다. 검증 중 변수를 줄이려는 환경 설정이며, 프록시(주황 구름)가 반드시 발급 실패를 일으킨다고 단정할 수는 없습니다.

**추정 — 원인 미확정**

- GitHub은 인증서 발급이 멈춘 내부 원인을 공개하지 않습니다. 첫 배포 시점에 DNS 전파와 도메인 등록 타이밍이 어긋나 발급이 자동으로 재시도되지 않았을 가능성이 있다고 보지만, 확인된 원인은 아닙니다.

**함께 확인한 것 — `CNAME` 파일**

- 저장소 루트의 `CNAME` 파일은 사용자 지정 GitHub Actions 워크플로(`pages-deploy.yml`)로 배포하는 환경에서는 필수 조건이 아닙니다. 연결 기준은 `Settings → Pages`의 Custom domain 설정입니다.

## 3. 문제 A 해결: 멈춘 인증서 발급 재시작

GitHub 공식 문서는 인증서 발급이 몇 분이 지나도 진행되지 않으면 Custom domain을 제거했다가 다시 등록해 보라고 안내합니다. 이 사례의 **7시간은 실제로 기다린 시간**일 뿐이고, 독자가 7시간을 기다려야 한다는 뜻은 아닙니다.

공식 문서: [Securing your GitHub Pages site with HTTPS](https://docs.github.com/en/pages/getting-started-with-github-pages/securing-your-github-pages-site-with-https) · [Troubleshooting custom domains and GitHub Pages](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/troubleshooting-custom-domains-and-github-pages) (2026-12-26 확인)

실제 순서는 이랬습니다.

1. DNS 레코드에 충돌이 없는지 확인했습니다(2절의 `A`·`AAAA`·`CNAME`·`CAA` 조회).
2. `Settings → Pages → Custom domain`에서 `Remove`를 누르고, `afterworkroom.com`을 다시 입력한 뒤 `Save`했습니다.
3. 직후 GitHub Pages API를 조회하니 `https_certificate: true`, `state: "approved"`("The certificate has been approved.")로 바뀌었습니다.
4. 같은 화면에서 `Enforce HTTPS`를 체크했습니다(`https_enforced: true`, `http://` → `301 -> https://`).

`Remove → 다시 입력 → Save`는 인증서 프로비저닝을 취소하고 다시 시작하게 하는 조치입니다. 이 사례에서는 직후 상태가 `approved`로 바뀌었지만, 발급이 빨라진 정확한 이유까지는 확인하지 않았습니다.

## 4. 문제 B 해결: 인증서 승인 후 HTTPS 404

`Enforce HTTPS`까지 켰는데 `https://afterworkroom.com`이 **404**를 반환했습니다.

- 당시 도메인 재등록과 배포 설정 변경이 함께 이루어졌으므로 **정확한 원인은 확인하지 못했습니다.**
- 기존 GitHub Actions 배포 워크플로(run `51805009894`)를 재실행(`rerun`)한 뒤 약 2분 후 워크플로가 `success`로 끝나면서 `https://afterworkroom.com`이 `200 OK`로 복구됐습니다. 이는 원인을 확정한 결과가 아니라 시간적 선후관계입니다.

공식 문서: [Managing a custom domain for your GitHub Pages site](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site) (2026-12-26 확인)

<div class="awr-diagram">
<img src="/assets/img/diagrams/github-pages-certificate-404-flow-pc.webp" class="w-awr-pc" alt="GitHub Pages HTTPS 문제 A와 문제 B 해결 흐름 도식 — 문제 A는 07:03 https_certificate false에서 Custom domain을 제거·재등록해 07:06 인증서 approved·Enforce HTTPS 전환, 문제 B는 HTTPS 404에서 Actions 워크플로(run 51805009894) rerun 후 약 2분 뒤 HTTP/2 200 복구" width="1040" height="689" loading="lazy">
<img src="/assets/img/diagrams/github-pages-certificate-404-flow-mobile.webp" class="w-awr-m" alt="GitHub Pages HTTPS 문제 A와 문제 B 해결 흐름 도식 — 문제 A는 07:03 https_certificate false에서 Custom domain을 제거·재등록해 07:06 인증서 approved·Enforce HTTPS 전환, 문제 B는 HTTPS 404에서 Actions 워크플로(run 51805009894) rerun 후 약 2분 뒤 HTTP/2 200 복구" width="720" height="972" loading="lazy">
</div>

## 5. 독자용 문제 해결 순서 (중단 기준 포함)

| 순서 | 확인 사항 | 다음 조치 · 중단 기준 |
| --- | --- | --- |
| 1 | DNS 레코드 확인 | 잘못된 레코드를 수정합니다. `A` 4개와 `www` `CNAME`을 먼저 봅니다. |
| 2 | GitHub Pages 도메인 확인 | `Settings → Pages → Custom domain` 등록 여부를 보고, 빠졌거나 발급이 멈췄으면 재등록(`Remove → Save`)합니다. |
| 3 | 인증서 승인 상태 확인 | **승인 전에는 `Enforce HTTPS`를 강제로 설정하지 않습니다.** `state`가 `approved`가 될 때까지 기다립니다. |
| 4 | 인증서 승인 후 404 | 배포 상태와 Actions 로그를 확인하고, 필요하면 마지막 배포 워크플로를 `rerun`합니다. |
| 5 | HTTP 200 확인 | HTTPS 리다이렉트(`301 -> https://`)까지 최종 검증합니다. |

### 확인용 명령어

DNS 확인:

```bash
dig afterworkroom.com A
dig afterworkroom.com AAAA
dig afterworkroom.com CNAME
dig afterworkroom.com CAA
dig www.afterworkroom.com CNAME
```

HTTPS 응답 확인:

```bash
curl -Iv https://afterworkroom.com
```

HTTP 리다이렉트 확인:

```bash
curl -sS -o /dev/null \
  -w "%{http_code} -> %{redirect_url}\n" \
  http://afterworkroom.com
```

GitHub Pages API 상태 확인:

```bash
gh api repos/OWNER/REPO/pages
```

`OWNER/REPO`는 본인 저장소의 소유자/이름(예: `Younggyun2609/afterworkroom-blog`)으로 바꿔야 하고, GitHub CLI에 인증된 환경이 필요합니다. 응답의 `https_certificate.state`와 `https_enforced`로 인증서 승인과 HTTPS 강제 여부를 확인할 수 있습니다.

### 해결되지 않을 때 더 확인할 것

- DNS 전파는 최대 24시간, HTTPS 활성화는 최대 1시간까지 걸릴 수 있습니다(GitHub 공식 문서).
- `CAA` 레코드가 **있을 때만** `letsencrypt.org` 발급을 허용하는지 확인합니다. 레코드가 없는 것과 잘못 설정된 것은 다릅니다.
- Cloudflare를 쓴다면 검증 중 `DNS only`(회색 구름)로 두는 설정을 한 번 정리해 볼 수 있습니다(이 사례에서 쓴 설정).

## 6. 최종 확인 결과 (2026-12-26)

```text
$ curl -Iv https://afterworkroom.com
→ HTTP/2 200, server: GitHub.com

$ curl -sS -o /dev/null -w "%{http_code} -> %{redirect_url}\n" http://afterworkroom.com
→ 301 -> https://afterworkroom.com/

$ gh api repos/Younggyun2609/afterworkroom-blog/pages
→ "https_certificate": { "state": "approved", "expires_at": "2027-03-26" }, "https_enforced": true
```

## 하단 결과 요약

- **소요 시간**: 실제 조치 약 3분 (대기 7시간 제외)
- **실제 비용**: 0원 (도메인 연 $11.17 별도)
- **최종 결과**: `https://afterworkroom.com` 200 OK · `Enforce HTTPS` 활성
- **재현 조건**: GitHub Pages + Actions 워크플로 + Cloudflare DNS
- **마지막 검증일**: 2026-12-26
- **공식 출처**: GitHub Docs 3개 — Securing your GitHub Pages site with HTTPS · Troubleshooting custom domains and GitHub Pages · Managing a custom domain for your GitHub Pages site (본문 3·4절 링크, 2026-12-26 확인)
