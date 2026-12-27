---
{"dg-publish":true,"permalink":"/ai-models/30-quantization/26-compare-quantized-model-files/","title":"같은 모델의 양자화 파일 비교하기","created":"2026-12-27","updated":"2026-12-27","dg-note-properties":{"title":"같은 모델의 양자화 파일 비교하기","created":"2026-12-27","updated":"2026-12-27","comments":true,"tags":null}}
---


같은 모델의 여러 [[ai-models/30-quantization/20-model-weight-quantization#양자화\|양자화]] 파일을 비교할 때는 **파일 크기**, **실행 메모리**, **답변 품질**을 함께 본다.

## 같은 모델의 파일 비교

> [!example] 같은 Llama 3.1 8B의 파일 크기 비교
> | 양자화 | 가중치당 평균 비트 | 파일 크기 |
> | --- | ---: | ---: |
> | `Q4_K_S` | 4.67 | 4.36 GiB |
> | `Q4_K_M` | 4.89 | 4.58 GiB |
> | `Q8_0` | 8.50 | 7.95 GiB |
>
> [llama.cpp 측정값](https://github.com/ggml-org/llama.cpp/tree/master/tools/quantize)

[[ai-models/30-quantization/23-gguf-quantization-names\|GGUF 양자화 이름]]의 `Q4`는 기본 표현이 4비트 계열이라는 뜻이다. 가중치 묶음의 복원 정보와 일부 가중치에 쓰는 정밀도 때문에 `Q4`의 실제 평균이 4비트보다 클 수 있다.

## 실행해서 비교할 항목

같은 원본 모델의 양자화 파일을 골라 한 번에 하나만 불러온다. 같은 기기와 엔진 버전에서 컨텍스트 길이, GPU에 나눠 맡기는 양, 응답 생성 설정을 맞춘다.

| 확인할 항목 | 비교 방법 |
| --- | --- |
| **실행 메모리** | 파일을 불러온 직후와 같은 입력을 처리하는 중에 시스템 메모리와 GPU 메모리를 각각 기록한다. 대화 문맥을 처리하는 공간도 포함된다. |
| **답변** | 새 대화에서 같은 입력을 주고, 미리 정해 둔 사실과 형식이 맞는지 확인한다. 실제 사용할 작업에서도 비교한다. |

> [!example] 같은 입력으로 사실 추출 비교하기
> - **입력** — “수리는 월요일에 접수했고 목요일 오후 3시에 완료됐다. 완료 요일과 시각만 한 줄로 적어 줘.”
> - **확인 기준** — 답에 ‘목요일’과 ‘오후 3시’가 모두 들어가고, 접수 요일이나 설명을 덧붙이지 않았는지 확인한다.

[llama.cpp 정밀도 배분 구현](https://github.com/ggml-org/llama.cpp/blob/master/src/llama-quant.cpp)
