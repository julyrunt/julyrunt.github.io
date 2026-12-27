---
{"dg-publish":true,"permalink":"/ai-models/20-model-discovery/10-read-model-card/","title":"로컬 AI 모델의 이름과 모델 카드 읽기","created":"2026-12-26","updated":"2026-12-27","dg-note-properties":{"title":"로컬 AI 모델의 이름과 모델 카드 읽기","created":"2026-12-26","updated":"2026-12-27","comments":true,"tags":null}}
---


검색 결과의 이름만으로는 사용 조건을 모두 알 수 없다. 한 후보를 검토할 때 **모델 계열, 파라미터 규모, 학습 목적, 배포처**부터 확인한다.

**모델 계열**은 개발사가 관련 모델을 묶어 부르는 이름이다. 계열마다 여러 세대와 세부 모델이 나올 수 있다. 찾아볼 모델은 개발사의 공식 모델 목록이나 [[ai-models/20-model-discovery/05-hugging-face-hub\|Hugging Face Hub]]에서 확인한다.

> [!example] `Qwen/Qwen2.5-7B-Instruct-GGUF` 읽기
> - **저장소 게시자** — `Qwen/`
> - **모델 계열과 시리즈** — Qwen 계열의 `Qwen2.5`
> - **모델 규모** — `7B`, 약 70억 개의 [[ai-models/10-model-basics/08-model-weights#모델 이름의 7B\|파라미터]]
> - **학습 목적** — `Instruct`, 지시 수행에 맞춰 학습
> - **파일 형식** — `GGUF`

모델 카드에서는 다음 세 가지를 확인한다.

- **용도와 입력** — 채팅용인지, 이미지 등을 입력할 수 있는지, 어떤 언어를 다루는지 살펴본다.
- **원본과 배포처** — 원본 모델과 다운로드하려는 변환본의 관계를 확인한다.
- **라이선스와 한계** — 모델 카드의 라이선스 링크, 알려진 한계, 권장 사용법을 살펴본다.

[Hugging Face 모델 카드 안내](https://huggingface.co/docs/hub/model-cards) · [Qwen 예시 모델 카드](https://huggingface.co/Qwen/Qwen2.5-7B-Instruct-GGUF)
