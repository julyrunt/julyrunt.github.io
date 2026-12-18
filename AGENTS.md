# 저장소 작업 지침

작업 전에 루트의 `AGENTS.md`와 `README.md`를 읽고 `git status --short --branch`, `git rev-parse HEAD`, `git ls-remote --exit-code origin refs/heads/main`으로 작업 트리와 기준 커밋을 확인한다. Codex Cloud에서는 기존 체크아웃을 사용한다.

## README.md와 AGENTS.md 갱신 기준

- **README.md**는 이 저장소를 처음 방문한 사람을 위한 안내서다. 게시 사이트 주소, 원본을 내려받는 방법, 콘텐츠의 위치, 로컬 미리보기, 배포 흐름을 설명한다. 방문자가 따라야 하는 주소, 경로, 명령 또는 절차가 바뀌면 갱신한다.
- **AGENTS.md**는 저장소에서 작업하는 사람이 따를 공통 지침이다. 변경 유형별 수정 위치, 검증 명령과 확인 대상, 산출물 처리, 브랜치와 PR 규칙을 기록한다. 작업 규칙이나 검증 절차가 바뀌면 이 문서를 갱신한다. Claude Code와 Gemini CLI에서 참조하는 공통 지침도 여기에 둔다.
- 게시 주소, 콘텐츠 경로, 미리보기 명령, 배포 원본이나 빌드 방식처럼 두 문서에 영향을 주는 변경은 해당 변경을 담은 PR에서 두 문서를 함께 고친다. 예를 들어 미리보기 포트를 바꿀 때는 README의 실행 명령과 브라우저 주소, AGENTS.md의 실행 명령과 검증 URL을 함께 갱신한다. 주소와 명령은 실제 설정 및 실행 결과와 대조한다.
- README의 설명 문구를 다듬거나 AGENTS.md의 PR 작성 규칙만 바꾸는 경우에는 해당 문서만 수정한다.

## 수정 위치

| 작업 | 위치 |
| --- | --- |
| 홈과 추가 공개 노트 | `src/site/notes/`. 홈은 `Home.md`이며 홈 태그 `gardenEntry`를 가진 노트는 하나만 둔다. |
| 노트 첨부 이미지 | Digital Garden 플러그인이 `src/site/img/user/`에 추가한다. |
| 템플릿과 공통 구성 요소 | `src/site/_includes/`와 `src/plugins/` |
| 스타일과 사이트 표시 설정 | `src/site/styles/`와 루트 `.env`. `.env`에는 공개 사이트 설정만 넣는다. |
| 배포 설정 | `.github/workflows/pages.yml` |
| 저장소 소개와 공통 작업 지침 | 각각 `README.md`와 `AGENTS.md`. Claude Code와 Gemini CLI에서 같은 지침을 불러온다. |

## 로컬 검증

`.nvmrc`에 지정된 Node.js를 사용한다. 저장소 루트에서 아래 명령으로 설치, 테스트, 빌드를 실행한다.

```sh
npm ci
npm test
npm run build
git diff --check
git diff --cached --check
```

빌드 후 `python3 -m http.server 3000 --bind 127.0.0.1 --directory dist`로 미리 보기를 실행한다. `/`와 `/notes/about/`을 열고 수정한 노트, 내부 링크, 이미지가 예상대로 표시되는지 확인한다. 노트 간 링크를 바꿨으면 검색과 백링크도 확인한다. 네트워크 정책으로 검증하지 못한 항목은 PR에 남긴다. 커밋 후에는 `git diff --check <기준-커밋>...HEAD`로 확인한다.

## GitHub Pages 배포

Pages의 게시 원본은 **GitHub Actions**다. PR에서는 테스트와 Eleventy 빌드를 실행한다. Obsidian에서 노트를 게시하거나 PR을 병합해 `main`이 갱신되면, Pages 워크플로가 같은 검증을 실행하고 성공한 빌드의 `dist/`를 게시한다. 배포 후 Actions 실행 결과와 사이트의 변경 경로를 확인한다.

공개 노트와 자산, 템플릿, 의존성 잠금 파일은 커밋한다. `dist/`, `node_modules/`, 로컬 Vault 설정과 토큰은 커밋하지 않는다.

- [GitHub Pages 설정](https://github.com/julyrunt/julyrunt.github.io/settings/pages)
- [Actions 실행 기록](https://github.com/julyrunt/julyrunt.github.io/actions)
- [게시 사이트](https://julyrunt.github.io/)

## 노트 게시와 작업 브랜치

Obsidian Digital Garden 플러그인으로 공개 노트와 해당 첨부 파일을 기본 브랜치인 `main`에 직접 게시한다. **Advanced → Publish branch**는 기본값을 사용한다. 게시 명령을 실행하기 전에 노트와 첨부 파일을 확인한다. 공개 저장소에서는 커밋이 올라가는 즉시 원본을 열람할 수 있다.

템플릿, 디자인, 사이트 표시 설정, 의존성, 배포 설정 및 문서 변경은 원격 `main`에서 작업 브랜치를 만들어 PR로 검토한다. Obsidian의 사이트 표시 설정을 바꿀 때도 PR 절차를 적용한다. 저장소에서 직접 편집한 변경은 작업 브랜치에 푸시하고 PR의 대상을 `main`으로 지정한다. 사용자가 명시적으로 요청할 때만 PR을 병합한다.

PR 본문에 변경 요약, 검증한 기준 커밋, 실제 실행한 명령과 결과, 확인한 페이지·링크, 실패하거나 실행하지 못한 검증과 그 사유를 남긴다.
