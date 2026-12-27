---
{"dg-publish":true,"permalink":"/tools/lm-studio/40-library/30-model-inference-defaults/","title":"LM Studio Library의 Inference 탭에서 응답 생성 기본값 이해하기","created":"2026-12-27","updated":"2026-12-27","dg-note-properties":{"title":"LM Studio Library의 Inference 탭에서 응답 생성 기본값 이해하기","created":"2026-12-27","updated":"2026-12-27","comments":true,"tags":null,"docs_checked_on":"2026-12-27","tool_version":"0.4.32","last_tested":"2026-12-27","verification_status":"tested"}}
---


**Library → 모델 기본 구성 편집 → Inference**에서는 모델에 어떤 입력을 보내고 응답을 어떻게 생성할지 정하는 기본값을 본다. 표시되는 옵션은 모델에 따라 달라질 수 있다.

| 화면에 표시되는 구역 | 하는 일 |
| --- | --- |
| **시스템 프롬프트** | 답변 방식이나 역할처럼 대화에 공통으로 적용할 지시를 정한다. |
| **Custom Fields** | 모델이 제공하는 전용 설정을 확인한다. |
| **Reasoning** | 지원하는 모델에서 추론 관련 설정을 고른다. |
| **Settings** | 모델의 생성 관련 기본 설정을 확인한다. |
| **Reasoning Parsing** | 응답에서 추론 구간을 구분하는 설정을 확인한다. |
| **Sampling** | 다음 토큰을 고르는 방식을 조절한다. 예를 들어 Temperature나 Top P를 설정한다. |
| **Structured Output** | 지정한 구조에 맞춰 응답을 생성하도록 설정한다. |
| **Speculative Decoding** | 초안 모델을 활용해 응답 생성을 빠르게 하는 옵션을 확인한다. |
| **Prompt Template** | 시스템·사용자·어시스턴트 메시지를 모델 입력 형식으로 바꾸는 규칙을 확인한다. |

> [!example] 지시 내용과 메시지 형식 구분하기
> “한국어로 간결하게 답해 줘” 같은 지시는 **시스템 프롬프트**에 둔다. 모델이 그 지시를 사용자 메시지와 구분해 읽도록 감싸는 형식은 **Prompt Template**이 담당한다.

화면의 구역은 앱에서 확인했다. 설정별 동작은 공식 문서를 기준으로 정리했다.

[LM Studio 생성 설정 프리셋](https://lmstudio.ai/docs/app/presets) · [모델별 Custom Fields](https://lmstudio.ai/docs/app/modelyaml) · [Prompt Template](https://lmstudio.ai/docs/app/advanced/prompt-template)
