# TOSEL · TOSEL LAB 서울6·서울4 지역본부 — 송파·강동 특화 공식 홈페이지

- **사이트 주소**: https://toselsongpa.github.io/
- **지역 특화**: 송파·강동·강남·서초 (송파·강동 우선)
- **공식 명의**: `[서울6/서울4] 강남구 · 서초구 · 송파구 · 강동구` TOSEL · TOSEL LAB 본부장 **김미경**
- **연락처**: Direct 02-883-0153 · Mobile 010-6325-2769 · Fax 0504-273-2769 · powereduc@daum.net
- **온라인 상담 채널**: 네이버 톡톡 https://talk.naver.com/ct/w5urqp · 카카오톡 1:1 오픈채팅 https://open.kakao.com/o/sONtlq2i
- **사무실 주소**
  - **압구정점**: 서울특별시 강남구 압구정로18길 5, 3층 (우편번호 06031) · 네이버 지도 https://map.naver.com/p/entry/place/1514293863
  - **용산점**: 서울특별시 용산구 원효로77길 10 (원효로1가 27-11, 지하1층 B01호) · 네이버 지도 https://map.naver.com/p/entry/place/1189766154
- **토셀랩 지정교육기관 고정 신청 링크**: https://tosel.org/lab?code=ALX238 (추천코드 `ALX238` 자동 적용)
- **파워교육컨설팅 공식 홈페이지**: https://powereduc-kr.github.io/

## 구성

| 파일 | 설명 |
|---|---|
| `index.html` | 메인 (히어로 · CM송 플레이어 · 공신력 스트립 · 비교 · 8대 혜택/수익 모델 · AI 진단 · 운영 사례/공식 자료 · 시험 일정 · 포스터 · 고사장 현장 · 본부장 · FAQ · CTA) |
| `styles.css` / `script.js` | 디자인(퍼플·화이트·아이보리·딥네이비)과 인터랙션(헤더·모바일 메뉴·포스터/명함/고사장 모달·문자 상담신청·CM송 플레이어·플로팅 상담 버튼) |
| `assets/` | 포스터 4종, 공식 명함·명패, 실제 고사장 현장 27장, CM송(`assets/tosel/tosel-cm-song.mp3`), OG 이미지, 파비콘 |
| `robots.txt` / `sitemap.xml` | 검색 로봇 허용 및 사이트맵 (`https://toselsongpa.github.io/sitemap.xml`) |
| `404.html` | GitHub Pages 404 안내 페이지 (`noindex, follow`) |

## 운영 메모

- 배포: GitHub Pages — `main` 브랜치 `/ (root)`.
- SEO: `<meta name="robots" content="index, follow">`, canonical·OG·Twitter·JSON-LD(`EducationalOrganization`·`LocalBusiness`·`WebSite`·`Service`·`FAQPage`) 모두 `https://toselsongpa.github.io/` 기준이며, 제목·H1·메타·`areaServed`는 송파·강동을 먼저 표기합니다.
- 정적 자산을 수정하면 `index.html`·`404.html`의 `styles.css?v=` · `script.js?v=` 값을 올려 캐시를 갱신합니다.
- 토셀·토셀랩 외 타 프로그램 이름은 넣지 않으며, 파워교육컨설팅 연결은 공식 홈페이지 링크만 사용합니다.
