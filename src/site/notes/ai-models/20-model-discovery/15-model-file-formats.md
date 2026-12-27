---
{"dg-publish":true,"permalink":"/ai-models/20-model-discovery/15-model-file-formats/","title":"로컬 AI 모델의 파일 형식 구분하기","created":"2026-12-27","updated":"2026-12-27","dg-note-properties":{"title":"로컬 AI 모델의 파일 형식 구분하기","created":"2026-12-27","updated":"2026-12-27","comments":true,"tags":null}}
---


**파일 형식**은 모델 데이터를 담는 구조다. 모델을 실행하려면 사용할 도구가 해당 형식과 모델을 지원해야 한다.

## 대표적인 모델 파일 형식

| 파일 형식 | 담는 내용 | 실행 도구 예 |
| --- | --- | --- |
| GGUF (`.gguf`) | 가중치, 모델 구조 정보, 토크나이저 정보 | llama.cpp |
| Safetensors (`.safetensors`) | 가중치 같은 숫자 데이터. 모델 설정과 토크나이저는 보통 별도 파일로 제공된다. | Hugging Face Transformers, Apple MLX |
| ONNX (`.onnx`) | 모델의 계산 순서와 연결 관계. 가중치는 같은 파일이나 별도 파일에 들어 있다. | ONNX Runtime |

- **GGUF** — 흔히 **GGML Universal File**로 풀어 쓴다. GGML 계열 도구에서 쓰는 모델 파일 형식이다. [GGUF 명칭](https://pronom.nationalarchives.gov.uk/fmt/2097) · [GGUF 규격](https://github.com/ggml-org/ggml/blob/master/docs/gguf.md)
- **GGML 라이브러리** — 모델의 가중치 등에 필요한 수치 계산을 처리한다. `llama.cpp`는 이 라이브러리를 사용한다. 이름의 `GG`는 개발자 Georgi Gerganov의 이니셜, `ML`은 Machine Learning이다. [GGML 소개](https://huggingface.co/blog/introduction-to-ggml) · [명칭 풀이](https://www.ibm.com/think/topics/gguf-versus-ggml)
- **옛 GGML 파일 형식** — GGML이라는 이름은 GGUF가 나오기 전에 쓰던 파일 형식도 가리킨다. [GGUF 규격](https://github.com/ggml-org/ggml/blob/master/docs/gguf.md)
- **토크나이저** — 글을 모델이 처리할 수 있는 작은 단위로 나누는 도구다.

[GGUF 형식 안내](https://huggingface.co/docs/hub/gguf) · [Safetensors 문서](https://huggingface.co/docs/safetensors/en/index) · [ONNX Runtime 문서](https://onnxruntime.ai/docs/api/python/api_summary.html)

## 배포 파일에서 확인할 것

- **가중치 파일** — 확장자로 파일 형식을 확인한다.
- **함께 쓰는 파일** — 모델 카드에서 설정이나 토크나이저 파일이 필요한지 확인한다.
- **실행 도구** — 모델 카드에 적힌 실행 도구나 라이브러리를 확인한다.

> [!example] MLX 모델의 파일 목록
> - **가중치 파일** — `model.safetensors`
> - **설정 파일** — `config.json`
> - **실행 환경** — Apple Silicon용 기계학습 프레임워크인 MLX
>
> [Qwen3-8B-4bit MLX 배포 파일](https://huggingface.co/mlx-community/Qwen3-8B-4bit/tree/main)

`Q4_K_M` 같은 파일명 표기는 [[ai-models/30-quantization/23-gguf-quantization-names\|GGUF 양자화 이름 읽기]]에서 확인한다.
