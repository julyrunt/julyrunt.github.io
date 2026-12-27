---
{"dg-publish":true,"permalink":"/ai-models/10-model-basics/36-gemma-4-architecture/","title":"Gemma 4는 글과 사진을 어떻게 처리하나","created":"2026-12-27","updated":"2026-12-27","dg-note-properties":{"title":"Gemma 4는 글과 사진을 어떻게 처리하나","created":"2026-12-27","updated":"2026-12-27","comments":true,"tags":null}}
---


**Gemma 4는 글과 사진을 입력받고, 다음 토큰을 하나씩 만들어 글로 답한다.** 같은 세대 안에서도 사진을 처리하는 방식이나 토큰마다 쓰는 계산 부분이 모델에 따라 다르다.

## 사진을 보고 글로 답하기

**Gemma 4 26B A4B에 사진과 질문을 함께 넣으면** 다음 순서로 처리한다.

1. **사진 읽기** — 이미지를 작은 조각으로 나눈다. 이미지 인코더가 조각에서 특징을 뽑아 숫자로 표현한다.
2. **질문과 결합** — 이미지의 숫자 표현을 언어 모델이 읽을 수 있는 형태로 맞춘 뒤, 질문의 토큰과 함께 넣는다.
3. **답변 만들기** — 텍스트 디코더가 사진과 질문을 바탕으로 다음 토큰을 계산하고, 생성한 토큰을 이어 답변을 만든다.

**12B Unified**는 이미지 조각을 언어 모델에 맞는 숫자 표현으로 직접 바꾼다. 26B A4B와 31B에는 특징을 먼저 뽑는 별도 이미지 인코더가 있다. [Google의 Gemma 4 구조 안내](https://github.com/google-gemma/docs/blob/main/docs/tutorials/visual-guides/gemma-4.md) · [Gemma 4 모델 카드](https://gemma.ai/models/gemma-4/model-card/)

## 짧은 문맥과 긴 문맥 보기

텍스트를 생성할 때 디코더는 앞의 문맥을 보는 범위가 다른 두 종류의 층을 섞는다.

| 어텐션 | 토큰을 볼 수 있는 범위 |
| --- | --- |
| **로컬** | 현재 위치까지의 최근 토큰. 26B A4B와 31B의 로컬 범위는 1,024토큰이다. |
| **전역** | 현재 입력 문맥에서 앞부분까지 직접 참조할 수 있는 전체 범위 |

> [!example] 문서 첫머리의 조건을 끝에서 묻기
> 첫머리의 조건이 현재 위치에서 1,024토큰보다 멀면 로컬 층은 그 토큰을 직접 볼 수 없다. 전역 층은 문맥에 남아 있는 그 조건을 직접 참조할 수 있다.

로컬 층을 섞으면 모든 층에서 긴 입력 전체에 어텐션을 계산하는 비용을 줄일 수 있다. [Gemma 4 기술 보고서](https://arxiv.org/abs/2607.02770) · [모델별 로컬 범위](https://gemma.ai/models/gemma-4/model-card/)

## 26B A4B와 31B의 계산 차이

| 모델 | 텍스트 디코더 층 수 | 층 안의 계산 방식 |
| --- | ---: | --- |
| **Gemma 4 26B A4B** | 30 | **MoE**. 토큰마다 128개 계산 모듈 가운데 8개를 고르고, 공통 모듈도 함께 쓴다. |
| **Gemma 4 31B** | 60 | **Dense**. 각 층에서 모든 토큰이 같은 계산 모듈을 거친다. |

**A4B**는 토큰당 활성 파라미터가 약 40억 개라는 표시다. 토큰마다 선택될 모듈이 달라질 수 있으므로, 내려받을 파일 크기는 실제 배포본에서 확인한다. [Gemma 4 모델 카드](https://gemma.ai/models/gemma-4/model-card/)

두 배포본의 `model_type`은 모두 `gemma4`다. 26B A4B는 `enable_moe_block`이 `true`, 31B는 `false`다. [26B A4B 설정](https://huggingface.co/google/gemma-4-26B-A4B-it/blob/main/config.json) · [31B 설정](https://huggingface.co/google/gemma-4-31B-it/blob/main/config.json)
