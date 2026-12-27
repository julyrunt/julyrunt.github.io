---
{"dg-publish":true,"permalink":"/tools/lm-studio/40-library/10-model-info/","title":"LM Studio Library의 Info 탭에서 모델 확인하기","created":"2026-12-27","updated":"2026-12-27","dg-note-properties":{"title":"LM Studio Library의 Info 탭에서 모델 확인하기","created":"2026-12-27","updated":"2026-12-27","comments":true,"tags":null,"docs_checked_on":"2026-12-27","tool_version":"0.4.32","last_tested":"2026-12-27","verification_status":"tested"}}
---


**Library → 모델 기본 구성 편집 → Info**에서 선택한 모델의 파일과 지원 기능을 확인한다.

| 항목                                                                                 | 어떤 질문에 답하나                | 예시                                      |
| ---------------------------------------------------------------------------------- | ------------------------- | --------------------------------------- |
| **Model**                                                                          | 어떤 모델인지 식별하는 이름은 무엇인가?    | `example/sample-7b`                     |
| **File**                                                                           | 실제로 사용하는 파일 이름은 무엇인가?     | `sample-7b-q4_k_m.gguf`                 |
| [[ai-models/20-model-discovery/15-model-file-formats\|Format]]                     | 모델 파일은 어떤 방식으로 저장됐나?      | `GGUF`                                  |
| [[ai-models/30-quantization/23-gguf-quantization-names\|Quantization]]             | 모델을 이루는 숫자를 어떤 정밀도로 저장했나? | `Q4_K_M`                                |
| [[ai-models/10-model-basics/30-model-architectures\|Arch]] | 모델의 계산 구조를 어떤 이름으로 식별하나? | `llama`, `mistral`, `gemma4` |
| [[ai-models/10-model-basics/40-model-capabilities\|Capabilities]] | 이 모델로 어떤 기능을 쓸 수 있나? | **Vision**은 이미지 입력, **Tool use**는 도구 호출 |
| [[tools/lm-studio/40-library/15-model-domain\|Domain]]                             | LM Studio에서 어느 유형으로 분류되나? | `llm`, `embedding`, `decision`          |
| **Size on disk**                                                                   | 모델 파일이 저장 공간을 얼마나 차지하나?   | `4.6 GB`                                |

**Source File**에서는 연결된 모델 파일을 바꿀 수 있다.

> [!example] Gemma 4 26B A4B의 모델 정보 읽기
> - **Arch** — `gemma4`로 아키텍처를 식별한다.
> - **Format과 Quantization** — `GGUF` 파일 안에 `Q4_K_M` 방식으로 가중치가 들어 있다.
> - **Domain** — `llm`은 언어 모델을 뜻한다.
> - **Capabilities** — 사진을 설명할 모델을 찾을 때는 **Vision** 표시를 확인한다.
>
> [LM Studio 모델 목록의 예시 응답](https://lmstudio.ai/docs/developer/rest/list)

화면 항목은 앱에서 확인했다. 원본 파일 변경은 실습하지 않았다.

[LM Studio 모델 유형](https://lmstudio.ai/docs/developer/rest/list)
