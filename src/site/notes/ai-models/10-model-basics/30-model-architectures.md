---
{"dg-publish":true,"permalink":"/ai-models/10-model-basics/30-model-architectures/","title":"로컬 AI 모델의 아키텍처 이름 읽기","created":"2026-12-27","updated":"2026-12-27","dg-note-properties":{"title":"로컬 AI 모델의 아키텍처 이름 읽기","created":"2026-12-27","updated":"2026-12-27","comments":true,"tags":null}}
---


**아키텍처 식별자**는 모델 파일을 불러올 때 **어떤 가중치를 읽고 어떤 순서로 계산할지** 선택하는 데 쓰는 이름이다. 모델명은 배포한 모델을 식별하고, 파일 형식은 데이터가 저장된 방식을 알려 준다.

## 대표 아키텍처 식별자와 차이

아래는 GGUF의 `general.architecture`에서 쓰이는 대표 값이다. 구조 차이는 **이전 토큰을 참고하는 방식**, **토큰마다 실행하는 계산 부분**, **사진 같은 입력을 결합하는 방식**에서 볼 수 있다. 용어는 [[ai-models/10-model-basics/35-language-model-architecture-types\|대표 아키텍처 구분하기]]에서 확인한다. 표에 없는 값은 엔진의 등록 목록을 확인한다. [GGUF 규격](https://github.com/ggml-org/ggml/blob/master/docs/gguf.md#general) · [llama.cpp에 등록된 식별자](https://github.com/ggml-org/llama.cpp/blob/master/src/llama-arch.cpp)

| 식별자 | 모델을 계산하는 방식 | 모델 예시 |
| --- | --- | --- |
| `llama` | 글을 생성하는 Transformer 계열이다. Llama 3.1은 어텐션 계산 여러 개가 이전 토큰의 참조 데이터를 공유한다(GQA). | [Llama 3.1 8B](https://huggingface.co/meta-llama/Llama-3.1-8B-Instruct) |
| `qwen3` | Qwen3의 Dense 방식이다. 어텐션에서 토큰끼리 비교할 때 쓰는 값의 크기를 정규화한 뒤 계산한다. | [Qwen3 8B](https://arxiv.org/html/2505.09388v1) |
| `qwen3moe` | Qwen3의 MoE 방식이다. 토큰마다 128개 계산 모듈 중 8개를 골라 실행한다. | [Qwen3 30B A3B](https://arxiv.org/html/2505.09388v1) |
| `qwen3vl` | 이미지 인코더가 여러 층에서 뽑은 시각 정보를 언어 모델의 초기 계산 층에 전달한다. | [Qwen3-VL 2B](https://huggingface.co/Qwen/Qwen3-VL-2B-Instruct) |
| `gemma4` | 최근 토큰을 보는 층과 전체 문맥을 보는 층을 섞는다. Dense와 MoE 변형이 같은 식별자를 쓸 수 있다. | [[ai-models/10-model-basics/36-gemma-4-architecture\|Gemma 4 아키텍처]] |
| `deepseek2` | 이전 토큰의 참조 데이터를 압축해 저장하는 어텐션(MLA)과 MoE 계산을 사용한다. | [DeepSeek-V3](https://huggingface.co/docs/transformers/model_doc/deepseek_v3) |
| `gpt-oss` | 최근 128토큰을 보는 층과 전체 문맥을 보는 층을 교대로 쓴다. MoE 층에서는 토큰당 모듈 4개를 고른다. | [gpt-oss-20b](https://deploymentsafety.openai.com/gpt-oss/evaluation) |
| `mamba` | 이전 토큰의 정보를 내부 상태에 담고, 새 토큰을 처리할 때마다 상태를 갱신하는 방식(SSM)을 쓴다. | [Mamba 2.8B](https://huggingface.co/docs/transformers/model_doc/mamba) |
| `jamba` | 내부 상태를 갱신하는 Mamba 층과 어텐션 층을 섞고 일부 층에 MoE를 적용한다. | [Jamba](https://huggingface.co/docs/transformers/model_doc/jamba) |

> [!example] Qwen3 8B가 열리는 엔진에서 다른 Qwen3 GGUF를 고를 때
> - **30B A3B로 바꾸기** — 엔진이 `qwen3moe`도 지원하는지 확인한다. 이름에 Qwen3가 들어 있어도, 이 변형은 토큰마다 모듈을 고르는 계산이 필요하다.
> - **VL 2B로 사진 설명하기** — 엔진이 `qwen3vl`과 이미지 입력을 지원하는지 확인한다. GGUF 배포 설명에 별도 이미지 처리 파일이 안내돼 있다면 그것도 확인한다.
>
> [Qwen3 Dense·MoE 설계](https://arxiv.org/html/2505.09388v1) · [Qwen3-VL 이미지 처리](https://huggingface.co/docs/transformers/model_doc/qwen3_vl)

## 아키텍처 식별자 확인하기

- **GGUF 배포본** — 파일 메타데이터의 `general.architecture`를 본다. [GGUF 규격](https://github.com/ggml-org/ggml/blob/master/docs/gguf.md#general)
- **Transformers 호환 배포본** — `config.json`의 `model_type`을 본다. 같은 파일의 `architectures`에는 모델 클래스 이름이 표시될 수 있다. [Transformers 모델 로딩 문서](https://huggingface.co/docs/transformers/model_doc/auto)

변환 방식과 파일 형식에 따라 같은 모델의 식별자 표기가 달라질 수 있다. 예를 들어 **gpt-oss-20b**는 GGUF에서 `gpt-oss`, Transformers 설정에서 `gpt_oss`다. 일부 **Mistral 7B** GGUF는 구조 식별자로 `llama`를 쓴다. [gpt-oss 설정](https://huggingface.co/openai/gpt-oss-20b/blob/main/config.json) · [Mistral 변환 코드](https://github.com/ggml-org/llama.cpp/blob/master/conversion/llama.py)

## 실행 호환성 확인하기

- **아키텍처** — 실행 엔진이 모델의 계산 구조를 지원하는지 확인한다.
- **파일 형식** — 같은 모델도 여러 형식으로 배포될 수 있다. 엔진이 선택한 [[ai-models/20-model-discovery/15-model-file-formats\|파일 형식]]을 읽을 수 있는지 확인한다.
- **지원 기능** — 사진 입력이나 도구 호출이 필요하면 [[ai-models/10-model-basics/40-model-capabilities\|모델과 엔진의 지원 기능]]을 확인한다.

- **종류와 차이** — [[ai-models/10-model-basics/35-language-model-architecture-types\|언어 모델의 대표 아키텍처 구분하기]]
- **모델명과 배포 정보** — [[ai-models/20-model-discovery/10-read-model-card\|모델 이름과 모델 카드 읽기]]
