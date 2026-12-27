---
{"dg-publish":true,"permalink":"/tools/lm-studio/40-library/25-model-engines/","title":"LM Studio에서 모델 실행 엔진 이해하기","created":"2026-12-27","updated":"2026-12-27","dg-note-properties":{"title":"LM Studio에서 모델 실행 엔진 이해하기","created":"2026-12-27","updated":"2026-12-27","comments":true,"tags":null,"docs_checked_on":"2026-12-27","tool_version":"0.4.32","verification_status":"docs-only"}}
---


**엔진**은 모델 파일을 읽고, 그 안의 [[ai-models/10-model-basics/08-model-weights\|가중치]]로 계산하는 소프트웨어다. LM Studio 문서에서는 엔진을 **LM Runtime**이라고도 부른다.

**추론**은 학습이 끝난 모델을 사용해 답변 같은 결과를 만드는 과정이다.

## 엔진별로 실행할 수 있는 모델

| 엔진            | 지원 환경                  | 실행하는 모델과 특징                                                |
| ------------- | ---------------------- | ---------------------------------------------------------- |
| **llama.cpp** | Windows, Linux, macOS  | GGUF 모델. CPU로 실행하거나 지원되는 GPU로 계산을 가속한다.                    |
| **MLX**       | Apple Silicon Mac      | MLX용으로 배포된 모델. Apple의 MLX 라이브러리로 계산한다.                     |
| **oMLX**      | Apple Silicon Mac      | MLX 기반 모델. 이미 계산한 입력 일부를 재사용하도록 저장하는 기능과 동시 요청 처리에 초점을 둔다. |
| **Splash**    | 지원되는 Apple Silicon Mac | 이 엔진이 지원하는 특정 모델에 맞춰 계산을 최적화한다. 호환되는 GGUF·MLX 모델도 일부 지원한다. |

`MLX 모델`은 Apple의 MLX 프레임워크용으로 배포된 모델을 뜻한다. 가중치의 [[ai-models/20-model-discovery/15-model-file-formats\|파일 형식]]은 배포 목록에서 확인할 수 있다. [Apple MLX 소개](https://developer.apple.com/videos/play/wwdc2025/315/)

Apple의 제품 기능과의 관계는 [[ai-models/40-apple-mlx-and-siri-ai\|Apple의 MLX와 Siri AI는 어떻게 다른가]]에서 살펴본다.

[LM Studio 지원 엔진](https://lmstudio.ai/docs/app) · [LM Studio 변경 이력](https://lmstudio.ai/changelog/lmstudio) · [oMLX 프로젝트](https://github.com/jundot/omlx) · [Splash 소개](https://lmstudio.ai/blog/splash-engine)

## llama.cpp의 하드웨어 백엔드

**백엔드**는 엔진이 어떤 장치로 계산할지 구분하는 이름이다.

| 백엔드 | 계산에 쓰는 장치 |
| --- | --- |
| **CPU-only** | CPU |
| **CUDA** | 지원되는 NVIDIA GPU |
| **ROCm** | 지원되는 AMD GPU |
| **Vulkan** | Vulkan을 지원하는 GPU |
| **Metal** | Mac의 GPU |

[LM Studio 런타임 변형](https://lmstudio.ai/blog/lmstudio-v0.3.9) · [llama.cpp 백엔드 문서](https://github.com/ggml-org/llama.cpp/blob/master/docs/build.md)

> [!example] GGUF 모델로 답변 만들기
> - **파일** — `.gguf` 파일에 가중치가 들어 있다.
> - **엔진** — `llama.cpp` 기반 엔진이 파일을 읽고 답변을 계산한다.
> - **백엔드** — 지원되는 NVIDIA GPU가 있으면 CUDA 변형으로 계산을 가속할 수 있다.

## 모델별 엔진 지정

**Library → 모델 기본 구성 편집 → Load → Engine Override**에서 모델에 사용할 엔진을 지정한다. 선택 가능한 엔진은 [[ai-models/20-model-discovery/15-model-file-formats\|파일 형식]]과 실행 환경에 따라 달라진다.

호환되는 엔진이 여럿이면 같은 모델 파일과 설정에서 **첫 답변이 나오기까지 걸리는 시간**, **생성 속도**, **실행 메모리**를 비교할 수 있다.

엔진의 역할과 지원 형식은 공식 문서에서 확인했다.

[LM Runtime 안내](https://lmstudio.ai/docs/app/offline#downloading-runtimes) · [LM Studio 모델별 로딩 기본값](https://lmstudio.ai/docs/app/advanced/per-model)
