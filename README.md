# julyrunt.github.io

Obsidian Digital Garden으로 작성한 공개 노트를 GitHub Pages에서 보여주는 사이트입니다. [게시 사이트](https://julyrunt.github.io/)

## 소스 내려받기

```sh
git clone https://github.com/julyrunt/julyrunt.github.io.git
cd julyrunt.github.io
```

홈은 [Home.md](src/site/notes/Home.md), 다른 공개 노트는 [src/site/notes/](src/site/notes/)에 있습니다. Obsidian 플러그인은 노트와 첨부 이미지를 각각 `src/site/notes/`와 `src/site/img/user/`에 넣습니다. 사이트 템플릿은 `src/site/_includes/`, 스타일은 `src/site/styles/`에 있습니다.

## Obsidian에서 공개 노트 보내기

1. Digital Garden 커뮤니티 플러그인(게시 브랜치 설정은 2.103.7에서 확인)을 설치합니다. GitHub 연동 설정에 사용자 `julyrunt`와 저장소 `julyrunt.github.io`를 입력합니다.
2. 이 저장소로 범위를 제한한 세분화된 액세스 토큰을 발급하고 플러그인 설정에만 입력합니다. 플러그인이 안내하는 **Contents**와 **Pull requests**의 읽기·쓰기 권한을 사용합니다.
3. 플러그인의 **Advanced → Publish branch**에 기본 브랜치인 `main`을 지정합니다. 값을 비워 기본 브랜치를 사용해도 됩니다.
4. 공개할 노트에 `dg-publish: true`를 지정하고 Obsidian에서 게시 명령을 실행합니다. 홈을 Obsidian에서 관리한다면 Vault 루트의 `Home.md`에 `dg-home: true`도 지정하세요. 기존 홈 파일을 대신할 때는 경로를 일치시켜 홈이 하나만 생성되도록 합니다. 연결할 노트도 각각 공개 대상으로 지정합니다.
5. 게시한 노트와 첨부 파일은 `main`에 바로 올라갑니다. GitHub Actions에서 테스트와 빌드가 통과해 배포가 끝나면 게시 사이트에서 변경한 페이지를 확인합니다.

이 저장소는 공개되어 있으므로 게시 명령을 실행하기 전에 노트와 첨부 파일의 내용을 확인하세요. 토큰은 Obsidian의 로컬 설정에 보관하세요. [Digital Garden 공식 문서](https://dg-docs.ole.dev/)

## 로컬 미리 보기

[.nvmrc](.nvmrc)에 지정된 Node.js 22로 저장소 루트에서 실행하세요.

```sh
npm ci
npm run build
python3 -m http.server 3000 --bind 127.0.0.1 --directory dist
```

브라우저에서 [로컬 홈](http://127.0.0.1:3000/)과 [정원 안내](http://127.0.0.1:3000/about/)를 열어 보세요. 파일을 바꾸면 `npm run build`를 다시 실행합니다.

## 배포

템플릿, 디자인, 사이트 표시 설정, 배포 설정을 변경할 때는 최신 `main`에서 작업 브랜치를 만들고 `main`을 대상으로 PR을 여세요. 플러그인이 제공하는 사이트 표시 설정은 Obsidian에서 편집하고, 설정을 발행할 때는 이 작업 브랜치를 게시 대상으로 지정하세요. 노트를 발행하기 전 게시 대상을 `main`으로 되돌리세요. PR에서 변경 내용과 테스트·빌드 결과를 검토한 뒤 병합합니다.

GitHub Pages 설정에서 게시 원본은 **GitHub Actions**입니다. [배포 워크플로](.github/workflows/pages.yml)는 PR에서 테스트와 Eleventy 빌드를 실행합니다. Obsidian에서 노트를 게시하거나 변경 PR을 병합해 `main`이 갱신되면, 같은 검증을 실행하고 성공한 빌드의 `dist/`를 GitHub Pages에 배포합니다. [Actions 실행 기록](https://github.com/julyrunt/julyrunt.github.io/actions)

공통 작업 지침은 [AGENTS.md](AGENTS.md)를 참고하세요. 사이트 템플릿은 [Obsidian Digital Garden의 MIT 라이선스 소스](https://github.com/oleeskild/digitalgarden/tree/6f961b793e9c4713c4790b6f1199d9fa2a38583e)를 사용합니다.
