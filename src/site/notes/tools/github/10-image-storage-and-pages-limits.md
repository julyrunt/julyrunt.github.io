---
{"dg-publish":true,"permalink":"/tools/github/10-image-storage-and-pages-limits/","title":"이미지가 Git 저장소와 GitHub Pages 용량에 미치는 영향","created":"2026-12-26","updated":"2026-12-28","dg-note-properties":{"title":"이미지가 Git 저장소와 GitHub Pages 용량에 미치는 영향","created":"2026-12-26","updated":"2026-12-28","comments":true,"tags":null}}
---


이미지를 추가할 때는 **개별 파일 크기**, **Git 저장소 크기**, **배포된 사이트 크기**를 따로 확인한다. 같은 이미지도 어디에 포함되느냐에 따라 적용되는 한도가 다르다.

| 확인 대상 | 크기에 포함되는 범위 | GitHub 기준 |
| --- | --- | --- |
| 개별 파일 | 일반 Git으로 푸시하는 파일 하나 | 100 MiB 초과 차단 |
| Git 저장소 | 현재 파일과 이전 커밋에 남은 버전 등 Git 객체 | 1 GB 미만 권장 |
| 배포된 GitHub Pages 사이트 | 빌드 결과에 포함된 이미지, HTML, CSS 등 | 1 GB 이하 |

[GitHub 대용량 파일 안내](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github) · [GitHub Pages 한도](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits)

## 어느 크기를 확인할까?

- **큰 이미지가 들어가는지** 보려면 이미지 하나의 파일 크기를 확인한다.
- **저장소가 얼마나 커졌는지** 보려면 저장소에서 `git count-objects -vH`를 실행한다. `size`는 압축 팩에 들어가지 않은 객체의 크기, `size-pack`은 팩 파일의 크기다. 이미지를 교체하거나 삭제해도 이전 버전이 커밋에 남을 수 있다. [Git 객체 용량 확인](https://git-scm.com/docs/git-count-objects)
- **사이트가 배포 한도에 가까운지** 보려면 실제로 배포할 빌드 결과 폴더의 전체 크기를 확인한다.

> [!example] 저장소에 있는 사진 중 일부만 사이트에 넣을 때
> 같은 크기인 300 KiB 이미지 100장을 Git에 추가하면 현재 이미지 파일의 합계는 약 29 MiB다.
> 빌드에서 그중 20장만 원본 크기로 복사하면 사이트 결과물에 포함되는 이미지 합계는 약 5.9 MiB다.
> Git 저장소의 디스크 사용량은 기존 이력과 압축 방식에 따라 달라진다.
