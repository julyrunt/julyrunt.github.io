---
{"dg-publish":true,"permalink":"/tools/lm-studio/40-library/15-model-domain/","title":"LM Studio에서 모델의 Domain 유형 구분하기","created":"2026-12-27","updated":"2026-12-27","dg-note-properties":{"title":"LM Studio에서 모델의 Domain 유형 구분하기","created":"2026-12-27","updated":"2026-12-27","comments":true,"tags":null,"docs_checked_on":"2026-12-27","tool_version":"0.4.32","last_tested":"2026-12-27","verification_status":"tested"}}
---


**Domain**은 LM Studio가 모델을 어떤 용도로 분류하는지 보여 준다. **Library → 모델 기본 구성 편집 → Info → Domain Control**에서 확인한다.

## 모델 유형

| 화면 이름 | API의 유형 값 | 하는 일 | 예시 |
| --- | --- | --- | --- |
| **LLM** | `llm` | 텍스트를 생성한다. | 질문에 답하기 |
| **Text Embedding** | `embedding` | 글을 의미 비교에 쓸 수 있는 숫자 목록으로 바꾼다. | 두 문장의 의미가 얼마나 비슷한지 비교하기 |
| **Decision** | `decision` | 미리 정한 판정 질문에 답한다. | 문의에 결제 문제가 포함됐는지 판단하기 |

**Override Domain Type**에서 유형을 지정할 수 있다. **No Override**는 앱이 감지한 모델 유형을 그대로 사용한다.

유형 이름은 앱에서 확인했다. 유형 변경은 실습하지 않았다.

[LM Studio 모델 유형](https://lmstudio.ai/docs/developer/rest/list) · [임베딩 API](https://lmstudio.ai/docs/developer/openai-compat/embeddings) · [Decision API](https://lmstudio.ai/docs/developer/openai-compat/decisions)
