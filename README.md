# HTML 파일 하나를 GitHub Pages로 배포하는 예시

이 저장소의 `index.html` 하나가 그대로 웹 페이지가 됩니다.

- 배포된 주소: https://flowcoder-lecture.github.io/pages/
- 화면: 실습용 가상 데이터로 만든 제품 분기 실적 대시보드(차트 · 표 · 다크 모드)

## 내 저장소로 따라 하기 (터미널 없이 웹 화면에서)

1. GitHub에 로그인한 뒤 오른쪽 위 `+` → **New repository**를 누릅니다. 이름을 정하고 **Public**을 고른 다음 **Create repository**를 누릅니다.
2. 새 저장소 화면에서 **uploading an existing file**(또는 **Add file → Upload files**)을 누르고 HTML 파일을 끌어다 놓습니다. 파일 이름은 **`index.html`**로 둡니다. 이름이 다르면 주소 끝에 파일 이름까지 붙여야 열립니다.
3. 아래 **Commit changes**를 누릅니다.
4. 저장소 위쪽 **Settings** → 왼쪽 **Pages**로 갑니다.
5. **Build and deployment** 아래 Source를 **Deploy from a branch**로 두고, Branch를 **main**, 폴더를 **/ (root)**로 고른 다음 **Save**를 누릅니다.
6. 1~2분 기다린 뒤 Pages 화면 위쪽에 뜨는 주소를 엽니다. 주소 모양은 `https://<계정 이름>.github.io/<저장소 이름>/`입니다.

파일을 고치면 같은 이름으로 다시 올리고 Commit 하면 됩니다. 1~2분 뒤 같은 주소에 반영됩니다.

## 알아 둘 것

- **누구나 볼 수 있습니다.** 무료 계정의 Pages는 공개 저장소에서만 되고, 배포된 페이지도 주소를 아는 사람은 누구나 엽니다. 회사 자료 · 고객 정보 · 개인정보가 든 파일은 올리지 않습니다.
- **파일 하나로 끝내려면 CSS · 자바스크립트 · 데이터를 HTML 안에 넣습니다.** 이 예시처럼 외부 파일을 부르지 않으면 `index.html` 하나만 올려도 그대로 동작합니다. 이미지나 다른 파일을 따로 쓴다면 같은 저장소에 함께 올리고, HTML에서는 상대 경로(`img/chart.png`)로 부릅니다.
- 이 저장소는 `main` 대신 `gh-pages` 브랜치에서 배포하도록 설정했습니다. 내 저장소에서는 위 5번처럼 `main`을 고르면 됩니다.
