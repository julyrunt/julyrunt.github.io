---
{"dg-publish":true,"permalink":"/ai-models/30-quantization/23-gguf-quantization-names/","title":"GGUF 양자화 이름 읽기","created":"2026-12-27","updated":"2026-12-27","dg-note-properties":{"title":"GGUF 양자화 이름 읽기","created":"2026-12-27","updated":"2026-12-27","comments":true,"tags":null}}
---


`.gguf`는 [[ai-models/20-model-discovery/15-model-file-formats\|파일 형식]]이다. `Q4_K_M`은 그 파일 안의 가중치를 표현하는 방식이다. [[ai-models/30-quantization/20-model-weight-quantization#양자화\|양자화]]는 가중치를 더 적은 비트로 표현한다.

## 대표적인 양자화 방식

양자화 이름은 **접두어와 숫자 → 저장 방식 → 추가 변형** 순서로 읽는다.

| 접두어와 숫자 | 저장 방식 표기 | 추가 변형 표기 | 예시 |
| --- | --- | --- | --- |
| `Q` + 기본 비트 수 | `_0` 또는 `_1` | — | `Q4_0`, `Q4_1`, `Q8_0` |
| `Q` + 기본 비트 수 | `_K` | `_S`, `_M`, `_L` 등이 붙을 수 있음 | `Q3_K_L`, `Q4_K_M`, `Q6_K` |
| `IQ` + 기본 비트 수 | `_NL`, `_XS` 등 | — | `IQ4_NL`, `IQ4_XS` |
| `TQ` + 방식 번호 | `_0` | — | `TQ1_0`, `TQ2_0` |

### Q 표기

`Q`는 Quantization(양자화) 표기다. 배율은 가중치를 복원할 때 곱하는 값이다.

| 저장 방식 | 묶음에 저장하는 복원 정보 | 예시 |
| --- | --- | --- |
| `_0` | 배율 | `Q4_0` |
| `_1` | 배율과 최솟값 | `Q4_1` |
| `_K` | 작은 묶음들을 큰 블록으로 구성해 저장한 복원 정보 | `Q4_K_M` |

#### K 방식의 변형

| 변형 표기 | 뜻 | 예시 |
| --- | --- | --- |
| `_S` | Small | `Q4_K_S` |
| `_M` | Medium | `Q4_K_M` |
| `_L` | Large | `Q3_K_L` |

같은 `Q4_K`에서 `_M`은 `_S`보다 일부 가중치에 더 많은 비트를 쓴다. [llama.cpp 형식 표](https://github.com/ggml-org/llama.cpp/wiki/Tensor-Encoding-Schemes) · [변형 명칭](https://github.com/ggml-org/llama.cpp/blob/master/src/llama-model-loader.cpp)

### IQ 표기

아래 두 I-quants 방식은 가중치를 표현할 때 간격이 서로 다른 근삿값을 쓴다.

| 뒷표기 | 뜻 | 가중치당 비트 | 예시 |
| --- | --- | --- | --- |
| `_NL` | Non-Linear(비선형) | 4.50 | `IQ4_NL` |
| `_XS` | Extra Small(더 작은 변형) | 4.25 | `IQ4_XS` |

[`IQ4_XS`의 XS 풀이](https://docs.rs/engram-parser/latest/engram_parser/gguf/enum.DType.html) · [llama.cpp 형식 표](https://github.com/ggml-org/llama.cpp/wiki/Tensor-Encoding-Schemes)

### TQ 표기

`T`는 Ternary(세 가지 값)를 뜻한다. 두 방식 모두 `−1`, `0`, `+1`을 사용하고 묶음에 공통 배율을 적용한다.

| 방식 번호 | 값 저장 방식 | 가중치당 평균 비트 | 예시 |
| --- | --- | ---: | --- |
| `1` | 주로 값 다섯 개를 한 바이트에 묶어 저장 | 1.69 | `TQ1_0` |
| `2` | 값 하나를 2비트로 저장 | 2.06 | `TQ2_0` |

[TQ 이름 도입 기록](https://github.com/ggml-org/llama.cpp/pull/8151)

## 파일명 읽기 예시

> [!example] `llama-3.1-8b-q4_k_m.gguf`
> - **모델 규모** — `8b`, 약 80억 파라미터
> - **파일 형식** — `.gguf`
> - **양자화 방식** — `Q4`(4비트 기반) → `_K`(K 방식) → `_M`(Medium)

## 이름에서 확인할 수 있는 범위

- **이름 해석** — `Q3_0`은 3비트 기반에 `_0`이 붙은 형태로 읽힌다.
- **도구 지원** — 실행 가능 여부는 도구의 지원 목록에서 확인한다. 현재 `llama-quantize`의 `Q` 옵션은 숫자 뒤에 `_0`, `_1`, `_K`를 쓴다. 과거의 `Q4_2`와 `Q4_3`은 제거됐다. [현재 옵션 목록](https://github.com/ggml-org/llama.cpp/blob/master/tools/quantize/quantize.cpp) · [과거 형식의 제거 기록](https://github.com/ggml-org/llama.cpp/blob/master/ggml/include/ggml.h)
- **중요도 행렬** — 계산에 영향이 큰 부분의 양자화 오차를 줄이는 정보다. IQ와 K 방식에 모두 쓸 수 있다. 사용 여부는 배포 설명에서 확인한다. [중요도 행렬 도입 기록](https://github.com/ggml-org/llama.cpp/pull/4861)

표기를 읽은 뒤에는 [[ai-models/30-quantization/26-compare-quantized-model-files\|같은 모델의 양자화 파일 비교하기]]에서 파일 크기와 실행 메모리를 비교한다.
