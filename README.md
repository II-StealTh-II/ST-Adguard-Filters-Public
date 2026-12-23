# ST AdGuard Filters

개인용 AdGuard 필터 모음입니다.

## 필터

| 파일 | 용도 |
| --- | --- |
| [`Adguard_Filters.txt`](./Adguard_Filters.txt) | 웹페이지 요소 숨김, 스크립트 제어, 사이트별 차단 예외 |
| [`Adguard_DNS_Filters.txt`](./Adguard_DNS_Filters.txt) | 도메인 단위 차단 및 허용 |

## 구독 주소

### AdGuard

```text
https://cdn.jsdelivr.net/gh/II-StealTh-II/ST-Adguard-Filters-Public@main/Adguard_Filters.txt
```

### AdGuard DNS / AdGuard Home

```text
https://cdn.jsdelivr.net/gh/II-StealTh-II/ST-Adguard-Filters-Public@main/Adguard_DNS_Filters.txt
```

필터 갱신 주기는 7일입니다.

버전은 `연도.월일.순번` 형식이며 월 앞에 0을 붙이지 않습니다(예: 1월 5일은 `2027.105.0`, 12월 23일은 `2026.1223.0`). `0105`처럼 쓰면 semver가 아니어서 `@latest` 주소가 그 태그를 무시합니다.

버전 태그를 푸시하면 GitHub Actions가 `@main`·`@latest` 주소의 jsDelivr 캐시를 삭제합니다.
