# 우리만나볼래요? · 공개 홈페이지

1:1 큐레이션 소개팅 & 연애 컨설팅 소개 페이지 + 지원서 접수 페이지입니다.

- 공개 주소: https://woorimeet.github.io/
- 구조: `index.html` 단일 파일 (GitHub Pages, `main` 브랜치 루트 `/`, HTTPS)
- 이전 주소(유지): https://jaehohan93-blip.github.io/woori-meet/

## 지원서는 어디로 저장되나요

화면의 지원서 폼은 숨은 iframe으로 **Google Apps Script 웹 앱**에 POST하고,
그 스크립트가 **Google 시트**에 한 줄씩 append 합니다.

- 저장 시트: `우리만나볼래요? · 지원자 응답 DB`
  https://docs.google.com/spreadsheets/d/1xaeS_RXxBVROgUuEUYa2DQR-78OTDqbBz2ZHkl-Rifk/edit
- 엔드포인트(Apps Script 웹 앱):
  https://script.google.com/macros/s/AKfycby6gzKVMx5OctWwxdBYbxLqDVKZpiRnxNiNmz38PPRsd6Q4JOXI6_x9W-3nEV24L1z1vw/exec
- 함께 쓰는 Google Form(비상용/직접 입력): `우리만나볼래요? · 1:1 소개팅 지원서`
  https://docs.google.com/forms/d/e/1FAIpQLSd7IPkSIVjl4sph8pPFXS5cSOS7ypE33qkwKYbEpaUrr0c7_Q/viewform

폼 필드 이름(`entry.xxxx`)은 두 경로(시트 헤더 11개 항목)에 그대로 대응합니다.
엔드포인트는 `woori-meet` 시절 그대로이며, 주소가 바뀌어도 저장 위치는 같습니다.

## 수정 방법

페이지 문구·요금·FAQ는 `index.html`만 고쳐서 `main`에 push하면 1분 안에 반영됩니다.

    git clone https://github.com/woorimeet/woorimeet.github.io.git
    # index.html 수정 후
    git commit -am "문구 수정" && git push

지원서 항목을 추가하려면 Apps Script의 `FIELDS` 배열과 시트 헤더를 함께 맞춰야 합니다.

## 이 저장소에 대해

`woorimeet.github.io`는 GitHub Pages의 **조직 루트 사이트** 저장소입니다.
저장소 이름이 `<조직>.github.io`이므로 페이지가 `https://woorimeet.github.io/` 루트로 열립니다.
