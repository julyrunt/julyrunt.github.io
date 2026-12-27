---
{"dg-publish":true,"permalink":"/tools/github/10-image-storage-and-pages-limits/","title":"이미지가 Git 저장소와 GitHub Pages 용량에 미치는 영향","created":"2026-12-26","updated":"2026-12-26","dg-note-properties":{"title":"이미지가 Git 저장소와 GitHub Pages 용량에 미치는 영향","created":"2026-12-26","updated":"2026-12-26","comments":true,"tags":null}}
---


원본 vault와 Digital Garden 발행 저장소를 따로 운영하면, 발행한 이미지가 양쪽 저장소에 들어간다. 공개 사이트의 크기는 배포된 결과물을 기준으로 본다.

| 위치 | 용량에 포함되는 것 |
| --- | --- |
| 원본 vault 저장소 | Git으로 추적하는 이미지와 이전 버전의 이력 |
| Digital Garden 발행 저장소 | 발행한 노트가 참조하는 이미지와 이전 버전의 이력 |
| 배포된 GitHub Pages 사이트 | 빌드 결과에 포함된 이미지와 기타 사이트 파일 |

> [!example] 스크린샷 100장의 용량
> 평균 300 KiB 이미지 100장은 약 29 MiB다. 두 저장소에 모두 들어가면 각 저장소에 약 29 MiB씩 추가된다. 이전 버전 이력은 별도다.

GitHub는 저장소를 가급적 **1 GB 미만**으로 유지하길 권장한다. 일반 Git 푸시에서 **100 MiB를 초과하는 단일 파일**은 차단된다. GitHub Pages에 배포된 사이트의 크기 제한은 **1 GB**다.

용량을 비교할 때는 현재 보이는 이미지의 합계와 Git 이력의 크기를 따로 확인한다. 이미지를 교체하거나 삭제해도 이전 커밋에 남을 수 있다.

[GitHub 대용량 파일 안내](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github) · [GitHub Pages 한도](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits) · [Digital Garden의 발행 경로](https://github.com/oleeskild/obsidian-digital-garden/blob/main/README.md#publishing-into-a-subfolder--monorepo)
