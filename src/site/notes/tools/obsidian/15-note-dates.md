---
{"dg-publish":true,"permalink":"/tools/obsidian/15-note-dates/","title":"Obsidian 노트의 생성일과 수정일 기록하기","created":"2026-12-27","updated":"2026-12-27","dg-note-properties":{"title":"Obsidian 노트의 생성일과 수정일 기록하기","created":"2026-12-27","updated":"2026-12-27","comments":true,"tags":null,"verification_status":"docs-only"}}
---


Obsidian은 생성일과 수정일에 기본 노트 속성 이름을 지정하지 않는다. 속성에 직접 기록하려면 생성일은 `created`, 수정일은 `updated`나 `modified`처럼 이름을 정해 통일한다.

| 날짜의 출처 | 생성일 | 수정일 |
| --- | --- | --- |
| 노트에 저장한 사용자 정의 속성 | `created` | `updated` 또는 `modified` |
| Bases에서 읽는 파일의 시간 정보 | `file.ctime` | `file.mtime` |

노트에 저장한 날짜는 파일과 함께 복사된다. 파일의 시간 정보는 복사하거나 복원한 환경에서 달라질 수 있다. 사용자 정의 속성의 값은 직접 입력하거나 자동화로 갱신한다.

> [!example] 직접 기록하는 날짜 속성
> ```yaml
> created: 2026-12-20
> updated: 2026-12-27
> ```

- [Obsidian 공식 도움말 · 속성](https://obsidian.md/help/properties)
- [Obsidian 공식 도움말 · Bases 문법](https://obsidian.md/help/bases/syntax)
