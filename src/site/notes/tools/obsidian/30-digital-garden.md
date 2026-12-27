---
{"dg-publish":true,"permalink":"/tools/obsidian/30-digital-garden/","title":"Digital Garden으로 Obsidian 노트 발행하기","created":"2026-12-26","updated":"2026-12-27","dg-note-properties":{"title":"Digital Garden으로 Obsidian 노트 발행하기","created":"2026-12-26","updated":"2026-12-27","comments":true,"tags":null,"verification_status":"docs-only"}}
---


**Digital Garden**은 선택한 Obsidian 노트를 웹사이트에 발행하는 플러그인이다. 아래 절차는 플러그인에 발행 대상이 연결된 상태에서 시작한다.

1. 발행할 노트에 `dg-publish: true` 속성을 추가한다.
2. 제목, 링크와 임베드를 확인한다. 링크한 노트도 공개하려면 해당 노트를 따로 발행한다.
3. 해당 노트를 열고 명령 팔레트에서 **Digital Garden: Publish Active Note**를 실행한다.

**확인할 결과** — 사이트 빌드가 끝나면 공개 페이지에서 제목, 본문, 이미지와 링크를 확인할 수 있다.

[Digital Garden 시작하기](https://docs.forestry.md/getting-started/01-getting-started/) · [발행 명령](https://docs.forestry.md/getting-started/02-commands/)

## 공개 페이지에 표시할 날짜

**Appearance Settings → Timestamps Settings**에서 생성일과 수정일 표시를 각각 켤 수 있다. 날짜를 읽을 속성 이름을 비워 두면 해당 파일 시간을 사용한다. 속성 이름을 지정하면 노트에 저장한 값을 읽는다. [[tools/obsidian/15-note-dates\|노트의 생성일과 수정일 기록하기]]에서 속성 예시를 볼 수 있다.

파일 시간은 파일을 만들거나 저장한 시점을 보여 준다. 글을 처음 공개한 날이나 독자에게 영향을 주는 내용을 마지막으로 고친 날을 표시하려면, 그 의미에 맞는 날짜를 노트 속성에 기록하고 표시할 키로 지정한다.

[Digital Garden 날짜 표시 설정](https://docs.forestry.md/getting-started/04-appearance-settings/#timestamps-settings)
