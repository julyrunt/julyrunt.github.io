---
{"dg-publish":true,"dg-permalink":"obsidian-markdown-test","permalink":"/obsidian-markdown-test/","title":"Obsidian 마크다운 테스트","dg-note-properties":{"title":"Obsidian 마크다운 테스트","comments":true,"tags":null}}
---


## 텍스트 서식

**굵게**, *기울임*, ~~취소선~~, ==형광펜==, `인라인 코드`

본문 태그도 테스트해 보자. #테스트/마크다운

---

## 목록과 체크박스

1. 첫 번째 항목
2. 두 번째 항목
   - 들여쓴 하위 항목

- [x] 테스트 노트 만들기
- [ ] 읽기 모드에서 체크해 보기

## 링크와 이미지

- 웹 링크: [Obsidian 공식 도움말](https://help.obsidian.md/)
- 다른 노트 링크: [[Home\|홈으로 이동]]
- 이 노트의 제목으로 이동: [[tests/obsidian-markdown-test#텍스트 서식\|#텍스트 서식]]

이 문단은 블록 링크의 대상이야.
{ #markdown-test-block}


- 위 문단으로 이동: [[tests/obsidian-markdown-test#^markdown-test-block\|#^markdown-test-block]]

아래 로고로 이미지 임베드가 표시되는지 확인해 봐.

![assets/shared/julyrunt-logo.png](/img/user/assets/shared/julyrunt-logo.png)

## 인용과 콜아웃

> 이 문장은 인용문이야.

> [!tip] 일반 콜아웃
> 제목과 아이콘, 본문이 어떻게 표시되는지 확인할 수 있어.

> [!example]- 눌러서 열기
> 제목을 클릭하면 접혀 있던 내용이 펼쳐져.

## 표

| 기능 | 확인할 내용 | 상태 |
| :--- | :--- | :---: |
| 표 | 열 정렬과 줄 표시 | 확인 중 |
| 코드 | 문법 강조 | 대기 |
| 수식 | 기호와 분수 | 대기 |

## 코드 블록

```javascript
const note = "Obsidian 마크다운 테스트";
console.log(note);
```

## 수식

인라인 수식은 $E = mc^2$처럼 문장 안에 넣을 수 있어.

$$
\frac{1}{2} + \frac{1}{4} = \frac{3}{4}
$$

## Mermaid 다이어그램

```mermaid
flowchart LR
    A[노트 작성] --> B[읽기 모드로 확인]
    B --> C[Digital Garden에 발행]
```

## 각주와 주석

문장 끝에 각주를 붙여 봤어.[^example]

[^example]: 이 문장은 각주 영역에 표시돼.


