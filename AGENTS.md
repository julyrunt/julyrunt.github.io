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
| 홈 콘텐츠와 마크업 | 루트의 `index.html`. 초기 상태에는 줄바꿈 한 개만 있다. |
| 추가 정적 페이지 | 페이지의 URL에 맞는 경로. 예를 들어 `about/index.html`은 `/about/`으로 제공된다. |
| 템플릿과 공통 구성 요소 | 현재 템플릿이나 레이아웃 디렉터리가 없으므로 기존 페이지의 HTML을 수정한다. |
| 이미지와 기타 정적 자산 | 기존 자산 디렉터리가 없다. 새 이미지는 `assets/images/`에 두고 해당 페이지에서 참조한다. |
| 저장소 소개와 공통 작업 지침 | 각각 `README.md`와 `AGENTS.md`. Claude Code와 Gemini CLI에서 같은 지침을 불러온다. |

## 로컬 검증

별도의 의존성 설치, 로컬 빌드 명령, 자동 테스트는 현재 없다. 저장소 루트에서 필요할 때 Python 3 정적 서버를 실행한다.

```sh
python3 -m http.server 3000 --bind 127.0.0.1
```

다른 터미널의 저장소 루트에서 아래 명령을 실행한다. 첫 명령은 Bash에서 실행한다.

```bash
(set -o pipefail; curl -fsS --max-time 5 http://127.0.0.1:3000/ | cmp - index.html)
git diff --check
git diff --cached --check
```

`/`와 변경된 페이지를 확인하고, 수정한 내부 링크와 이미지 URL이 예상한 파일을 제공하는지 검사한다. 홈에 내용을 추가하면 본문 표시와 해당 링크도 확인한다. 외부 링크 검증이 네트워크 정책으로 차단되면 PR에 기록한다. 커밋 후에는 기준 커밋부터의 변경도 `git diff --check <기준-커밋>...HEAD`로 확인한다.

## GitHub Pages 배포

GitHub Pages API에서 확인한 게시 설정은 **Deploy from a branch**, 브랜치 `main`, 원본 폴더 `/`이다. 저장소에 `.github/workflows/` 설정은 없으며, GitHub가 관리하는 `pages-build-deployment` 워크플로가 빌드와 배포를 수행한다. 현재 `.nojekyll` 파일이 없어 브랜치 게시에는 GitHub Pages의 기본 Jekyll 처리가 적용된다. 로컬 Python 서버는 정적 파일을 그대로 제공한다.

게시 원본의 변경 사항이 `main`에 반영되면 Pages 빌드와 배포가 시작된다. 작업 브랜치 푸시나 PR 생성 단계에서는 이 사이트에 게시되지 않는다. HTML과 이미지 등 게시 원본을 커밋하고, Pages가 생성하는 산출물과 로컬 캐시는 커밋하지 않는다. 배포 후 Actions의 Pages 실행 결과와 실제 사이트의 변경 경로를 확인한다.

- [GitHub Pages 설정](https://github.com/julyrunt/julyrunt.github.io/settings/pages)
- [Actions 실행 기록](https://github.com/julyrunt/julyrunt.github.io/actions)
- [게시 사이트](https://julyrunt.github.io/)

## 작업 브랜치와 PR

원격 `main`을 기준으로 작업 브랜치를 만들어 커밋하고 해당 브랜치를 푸시한다. PR의 대상 브랜치는 `main`으로 지정한다. `main`에 직접 푸시하지 않으며, 사용자가 명시적으로 요청할 때만 PR을 병합한다.

PR 본문에 변경 요약, 검증한 기준 커밋, 실제 실행한 명령과 결과, 확인한 페이지·링크, 실패하거나 실행하지 못한 검증과 그 사유를 남긴다.
