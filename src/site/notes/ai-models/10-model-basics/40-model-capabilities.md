---
{"dg-publish":true,"permalink":"/ai-models/10-model-basics/40-model-capabilities/","title":"로컬 AI 모델의 지원 기능 확인하기","created":"2026-12-27","updated":"2026-12-27","dg-note-properties":{"title":"로컬 AI 모델의 지원 기능 확인하기","created":"2026-12-27","updated":"2026-12-27","comments":true,"tags":null}}
---


**지원 기능**은 사용할 수 있는 입력이나 모델에 맡길 수 있는 작업을 알려 준다. 모델 카드와 실행 도구의 기능 표시를 함께 확인한다.

## 자주 보는 기능 표시

| 항목 | 뜻 | 예시 |
| --- | --- | --- |
| **Vision** | 이미지를 입력으로 받아 내용을 처리한다. | 사진을 주고 무엇이 있는지 묻기 |
| **Tool use** | 모델이 외부 함수나 도구를 호출해 달라고 요청할 수 있다. | 계산기 사용 요청 |

**Tool use**에서 모델은 호출할 도구와 입력값을 제안한다. 실제 호출은 앱이 실행한다.

> [!example] 사진을 설명할 모델 고르기
> 1. 모델 카드에서 **이미지 입력**과 **텍스트 출력**을 지원하는지 확인한다.
> 2. 실행 엔진이 그 모델의 [[ai-models/10-model-basics/30-model-architectures\|아키텍처]]와 이미지 입력을 지원하는지 확인한다.

[Gemma 4 모델 카드](https://gemma.ai/models/gemma-4/model-card/) · [Transformers 도구 호출 문서](https://huggingface.co/docs/transformers/en/chat_extras)
