---
{"dg-publish":true,"permalink":"/ai-models/30-quantization/20-model-weight-quantization/","title":"로컬 AI 모델의 가중치 양자화 이해하기","created":"2026-12-27","updated":"2026-12-27","dg-note-properties":{"title":"로컬 AI 모델의 가중치 양자화 이해하기","created":"2026-12-27","updated":"2026-12-27","comments":true,"tags":null}}
---


## 양자화

**가중치 양자화**는 모델이 계산에 쓰는 [[ai-models/10-model-basics/08-model-weights\|가중치]]를 더 적은 비트로 표현하는 방법이다. 비트는 데이터를 담는 기본 단위다. 비트를 줄이면 표현할 수 있는 값의 종류가 줄어들어 원래 값에 가까운 값을 저장한다.

> [!example] 반올림으로 생각하기
> 가중치 두 개를 소수 첫째 자리로 반올림하면 `[0.731, 0.742]`가 `[0.7, 0.7]`이 된다. 두 가중치는 계산에서 각자의 자리에 쓰이고, 양자화한 뒤에는 같은 값을 사용한다.

**파라미터 개수는 그대로다.** `7B` 모델을 양자화하면 약 70억 개의 값이 각각 차지하는 공간이 줄어든다.

- **이점** — 모델 파일이 작아지고, 가중치를 메모리에 올릴 때 필요한 공간도 보통 줄어든다.
- **비용** — 숫자를 근사한 만큼 응답 품질이 떨어질 수 있다. 영향은 모델과 질문에 따라 달라진다.

[Hugging Face 양자화 개요](https://huggingface.co/docs/transformers/main/quantization/overview)

## GGUF 양자화 이름 읽기

`Q4_K_M` 같은 이름은 [[ai-models/30-quantization/23-gguf-quantization-names\|GGUF 양자화 이름 읽기]]에서 풀어 본다.

파일 크기와 실행 메모리를 비교할 때는 [[ai-models/30-quantization/26-compare-quantized-model-files\|같은 모델의 양자화 파일 비교하기]]를 참고한다.
