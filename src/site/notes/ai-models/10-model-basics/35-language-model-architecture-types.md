---
{"dg-publish":true,"permalink":"/ai-models/10-model-basics/35-language-model-architecture-types/","title":"언어 모델의 대표 아키텍처 구분하기","created":"2026-12-27","updated":"2026-12-27","dg-note-properties":{"title":"언어 모델의 대표 아키텍처 구분하기","created":"2026-12-27","updated":"2026-12-27","comments":true,"tags":null}}
---


모델 카드에 **Transformer**, **디코더**, **MoE**가 함께 나올 수 있다. 각각 **토큰 사이의 정보 전달**, **입력과 출력의 구성**, **토큰마다 쓰는 계산 부분**을 설명한다.

- **토큰** — 모델이 처리하는 글의 단위
- **어텐션** — 토큰을 처리할 때 관련 있는 다른 토큰의 정보를 얼마나 반영할지 계산하는 방식

## 대표 아키텍처

| 대표 구조 | 처리 방식 | 모델 예시 |
| --- | --- | --- |
| **Transformer** | 어텐션을 사용해 관련 토큰의 정보를 반영한다. | Llama 3.1, Qwen2 |
| **순환 신경망 계열(RNN)** | 앞 토큰까지 계산한 상태를 다음 토큰에 넘겨 갱신한다. | RWKV의 실행 방식 |
| **SSM(상태 공간 모델)** | 입력을 순서대로 처리하면서 앞의 정보를 내부 상태에 반영한다. | Mamba |
| **Transformer–SSM 하이브리드** | 어텐션 층과 상태 공간 모델 층을 함께 사용한다. | Jamba |

RNN과 SSM은 모두 이전 정보가 담긴 상태를 갱신한다. Mamba 같은 SSM은 입력에 따라 어떤 정보를 상태에 남길지 조절한다. [Transformer 구성](https://huggingface.co/learn/llm-course/en/chapter1/6) · [Qwen2](https://huggingface.co/docs/transformers/model_doc/qwen2) · [RWKV 논문](https://aclanthology.org/2023.findings-emnlp.936/) · [Mamba](https://huggingface.co/docs/transformers/model_doc/mamba) · [Jamba](https://huggingface.co/docs/transformers/model_doc/jamba)

### Transformer의 인코더·디코더 구성

| 구성 | 처리 방식 | 대표 용도 | 모델 예시 |
| --- | --- | --- | --- |
| **인코더만** | 입력 전체를 읽고 의미를 계산한다. | 문장 분류 | BERT |
| **디코더만** | 앞의 토큰을 바탕으로 다음 토큰을 하나씩 생성한다. | 채팅, 글 생성 | Llama, GPT |
| **인코더와 디코더** | 인코더가 입력을 읽고 디코더가 그 정보를 바탕으로 출력한다. | 번역, 요약 | T5, BART |

## Dense와 MoE

| 구성 | 토큰을 처리할 때 쓰는 부분 | 모델 예시 |
| --- | --- | --- |
| **Dense** | 해당 층의 같은 계산 부분을 모든 토큰에 사용한다. | Mistral 7B, Gemma 4 12B |
| **MoE(Mixture of Experts)** | 토큰마다 여러 계산 부분 중 일부를 골라 사용한다. | Mixtral 8x7B, Gemma 4 26B A4B |

토큰 처리 구조와 계산 부분 선택 방식은 서로 다른 기준이다. 예를 들어 Mixtral 8x7B는 **Transformer**이면서 **MoE**다. [Mixtral의 MoE 구성](https://mistral.ai/news/mixtral-of-experts/) · [Gemma 4 모델 카드](https://gemma.ai/models/gemma-4/model-card/)

> [!example] 같은 Gemma 4에서 Dense와 MoE 비교
> - **Gemma 4 12B** — Dense 방식으로 계산한다.
> - **Gemma 4 26B A4B** — MoE 방식이다. 전체 약 260억 개의 파라미터 중 토큰당 약 40억 개가 활성화된다.
>
> [Gemma 4 모델 카드](https://gemma.ai/models/gemma-4/model-card/) · [[ai-models/10-model-basics/36-gemma-4-architecture\|Gemma 4의 실제 계산 방식]]

모델 파일이나 설정에 기록된 아키텍처는 [[ai-models/10-model-basics/30-model-architectures\|로컬 AI 모델의 아키텍처 이름 읽기]]에서 확인한다.
