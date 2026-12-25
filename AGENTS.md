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

## 공개 리소스 요청이 HTTP 403을 반환할 때

1. `curl -w 'CONNECT %{http_connect}, HTTP %{http_code}\n'`과 Cloud egress 허용 목록을 확인한다. HTTPS 프록시가 `CONNECT 403`을 반환하고 원본 응답이 `000`이면 Cloud에서 연결이 막힌 상태이므로 게시 사이트의 장애 여부는 별도로 확인한다. 원본 서버가 403을 반환하면 해당 서비스의 권한과 설정을 확인한다.
2. 사용자가 Cloud 외부에서 확인하거나 가져오도록 요청한 공개 URL은 GitHub 호스팅 러너에서 검증할 수 있다. 필요한 경우 `main`에서 작업 브랜치를 만들고 해당 임시 브랜치에서만 실행되는 워크플로를 사용한다. 사이트 배포를 확인할 때는 해당 커밋의 배포가 성공한 뒤 공개 URL에서 HTTP 상태와 예상 본문을 검사한다. 이미지 등 파일을 가져올 때는 형식도 확인한다. 외부 실행의 입력을 대상 공개 URL로 제한한다. 비공개 리소스와 인증이 필요한 요청은 서비스가 승인한 접근 경로로 처리한다.
3. 관련 PR 본문에 대상 URL, 실행 링크, 실제 검증 결과를 남기고 임시 브랜치의 목적이 끝나면 검증용 브랜치를 정리한다. 임시 워크플로는 해당 브랜치에만 둔다.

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

Pages의 게시 원본은 **GitHub Actions**다. PR에서는 테스트와 Eleventy 빌드를 실행한다. PR이 `main`에 병합되면 Pages 워크플로가 다시 빌드하고 `dist/`를 게시한다. 배포 후 Actions 실행 결과와 사이트의 변경 경로를 확인한다.

공개 노트와 자산, 템플릿, 의존성 잠금 파일은 커밋한다. `dist/`, `node_modules/`, 로컬 Vault 설정과 토큰은 커밋하지 않는다. Obsidian 플러그인의 게시 대상은 미리 만들어 둔 작업 브랜치로 지정하고, PR에 들어갈 공개 노트와 첨부 파일을 검토한다.

- [GitHub Pages 설정](https://github.com/julyrunt/julyrunt.github.io/settings/pages)
- [Actions 실행 기록](https://github.com/julyrunt/julyrunt.github.io/actions)
- [게시 사이트](https://julyrunt.github.io/)

## 작업 브랜치와 PR

원격 `main`을 기준으로 작업 브랜치를 만들어 커밋하고 해당 브랜치를 푸시한다. PR의 대상 브랜치는 `main`으로 지정한다. `main`에 직접 푸시하지 않으며, 사용자가 명시적으로 요청할 때만 PR을 병합한다.

PR 본문에 변경 요약, 검증한 기준 커밋, 실제 실행한 명령과 결과, 확인한 페이지·링크, 실패하거나 실행하지 못한 검증과 그 사유를 남긴다.
