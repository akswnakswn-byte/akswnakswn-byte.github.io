# akswnakswn-byte.github.io — 간호공부 학습 허브

`https://akswnakswn-byte.github.io/` 루트 허브(사용자 사이트 저장소)입니다.

## 이 저장소가 하는 일

- 루트 404 문제를 없애고, 검색엔진이 읽을 수 있는 정적 허브 페이지를 제공합니다.
- 하위 GitHub Pages 사이트로 연결합니다.
  - `/nursing-cbt/` — 간호조무사·요양보호사 CBT (80+80문항)
  - `/rn-cbt/` — 간호사 국가고시·NCLEX-RN CBT (120+100문항)
  - `/ovnic-nutridone-guide/` — 오브닉·뉴트리던 제품 안내

## 파일

| 파일 | 설명 |
| --- | --- |
| `index.html` | 허브 메인 — 사이트 카드, 2027 시험 안내, 합격 전략, 학습자료 링크, FAQ(구조화 데이터 포함) |
| `about.html` | 사이트 소개·만든 사람·문항 제작/검수 기준·광고 고지 |
| `contact.html` | 문의 채널(네이버 카페 간호나라, 프리미엄콘텐츠, GitHub 이슈)과 오류 신고 요령 |
| `privacy.html` | 개인정보처리방침(AdSense·쿠키·localStorage) — 하위 사이트 전체에 적용 |
| `404.html` | 없는 주소로 들어왔을 때 보여줄 페이지 |
| `robots.txt` | 전체 허용 + AI 검색/학습 크롤러 12종 명시 허용 + 사이트맵 2개(허브·브랜드 가이드) 지정 |
| `sitemap.xml` | 허브 4개 + 학습 가이드 6개 + 하위 사이트(nursing-cbt 8·rn-cbt 12) + 브랜드 가이드 4개 = 34개 URL |
| `llms.txt` | AI 검색·요약 서비스용 사이트 안내(구조, 운영자, 시험 구성, 가이드, 브랜드 정보, 인용 규칙) |
| `ads.txt` | **게시자 ID 발급 전 주석 상태.** AdSense 승인 후 pub- ID로 교체 필요 |
| `styles.css` | 공통 스타일 |
| `.nojekyll` | GitHub Pages에서 Jekyll 처리 생략 |

## 배포 방법

이 폴더는 `main` 브랜치 루트에 그대로 올리면 됩니다.

```bash
git init -b main
git add -A
git commit -m "간호공부 학습 허브 초기 배포"
git remote add origin https://github.com/akswnakswn-byte/akswnakswn-byte.github.io.git
git push -u origin main
```

저장소 이름은 반드시 `akswnakswn-byte.github.io` 여야 `https://akswnakswn-byte.github.io/` 루트로 열립니다.
저장소를 만든 뒤 Settings → Pages → Source 를 `Deploy from a branch` / `main` / `(root)` 로 설정하세요.

## 애드센스 신청 전 체크

1. `ads.txt`의 주석을 풀고 `pub-` 게시자 ID를 넣는다.
2. 애드센스에 `akswnakswn-byte.github.io` 도메인을 추가한다 (루트 도메인 기준).
3. 하위 사이트의 `privacy.html`·`about.html`이 모두 살아 있는지 확인한다.
4. 네이버 서치어드바이저는 호스트 단위(`akswnakswn-byte.github.io`)로 등록하고 `sitemap.xml`을 제출한다.
   - 소유 확인용 HTML 파일(`naverXXXX.html`)을 이 폴더 루트에 두면 루트에서 검증됩니다.
