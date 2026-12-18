# julyrunt.github.io

이 저장소는 GitHub Pages로 게시하는 개인 정적 사이트의 원본입니다. 현재 홈 파일에는 줄바꿈만 들어 있어 사이트를 열면 빈 화면이 표시됩니다. [게시 사이트](https://julyrunt.github.io/)

## 내려받기와 콘텐츠 위치

```sh
git clone https://github.com/julyrunt/julyrunt.github.io.git
cd julyrunt.github.io
```

홈 페이지는 저장소 루트의 [index.html](index.html)에 있습니다. 새 페이지는 원하는 URL에 맞는 경로에 만드세요. 예를 들어 `about/index.html`은 `/about/`에서 열립니다. 새 이미지는 `assets/images/`에 두고 사용하는 HTML에서 해당 경로를 참조하세요.

## 로컬에서 미리 보기

Python 3가 설치되어 있다면 저장소 루트에서 다음 명령을 실행하세요. 별도로 설치할 패키지나 로컬 빌드 단계는 없습니다.

```sh
python3 -m http.server 3000 --bind 127.0.0.1
```

브라우저에서 [로컬 홈](http://127.0.0.1:3000/)과 변경한 페이지를 열어 내용, 링크, 이미지가 예상대로 표시되는지 확인하세요. 서버를 종료하려면 실행 중인 터미널에서 `Ctrl+C`를 누르세요.

## 변경 사항 게시하기

1. 최신 `main`에서 작업 브랜치를 만들고 변경 사항을 로컬에서 확인하세요.
2. 작업 브랜치를 푸시하고 `main`을 대상으로 PR을 여세요. PR에 확인한 페이지와 검증 결과를 남기세요.
3. PR이 `main`에 병합되면 GitHub Pages가 저장소 루트(`/`)를 원본으로 Jekyll 빌드와 배포를 실행합니다. [Actions 실행 기록](https://github.com/julyrunt/julyrunt.github.io/actions)에서 성공을 확인한 뒤 [게시 사이트](https://julyrunt.github.io/)에서 변경한 경로를 확인하세요.

브랜치와 검증에 관한 자세한 작업 지침은 [AGENTS.md](AGENTS.md)를 참고하세요.
