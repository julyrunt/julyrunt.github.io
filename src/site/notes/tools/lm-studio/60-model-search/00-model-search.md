---
{"dg-publish":true,"permalink":"/tools/lm-studio/60-model-search/00-model-search/","title":"LM Studio의 Model Search에서 모델 찾고 비교하기","created":"2026-12-26","updated":"2026-12-27","dg-note-properties":{"title":"LM Studio의 Model Search에서 모델 찾고 비교하기","created":"2026-12-26","updated":"2026-12-27","comments":true,"tags":null,"docs_checked_on":"2026-12-26","verification_status":"docs-only"}}
---


**Model Search**는 내려받을 모델을 찾는 화면이다. 첫 화면의 **Staff Picks**는 LM Studio 팀이 고른 추천 목록이다. 목록 밖의 모델은 검색해서 찾을 수 있다.

## 검색에서 다운로드까지

1. 왼쪽 사이드바에서 **Model Search**를 연다. `Hugging Face에서 모델 검색...` 입력란에 모델 이름을 입력한다.
2. 검색 결과에서 저장소와 다운로드 파일을 비교한다.
3. 선택한 파일을 내려받고 **Library → My Models**에 추가됐는지 확인한다.

검색란의 **Hugging Face에서 모델 검색**은 [[ai-models/20-model-discovery/05-hugging-face-hub\|Hugging Face Hub]]의 모델을 찾는 기능이다. 특정 저장소를 찾으려면 `게시자/저장소` 이름이나 저장소 주소를 입력한다.

## 후보 비교 기준

| 보는 곳 | 확인할 항목 |
| --- | --- |
| 검색 결과 | 게시자, 저장소 이름 |
| 모델 카드 | 원본 모델, 파일 배포처 |
| 파일 목록 | 파일 이름, 형식, 양자화 표기, 다운로드 크기 |
| 실행 환경 | 지원하는 형식, 사용 가능한 메모리 |

같은 모델도 배포처나 파일 형식이 다르면 결과가 여러 개 나올 수 있다. 다시 찾을 후보라면 저장소 이름과 정확한 파일 이름을 기록한다.

> [!example] 저장 공간 5 GB 안에서 같은 모델의 두 파일 비교하기
> 1. 검색창에 `bartowski/Qwen2.5-7B-Instruct-GGUF`를 입력해 배포처와 원본 모델을 확인한다.
> 2. `Q4_K_M`(4.68 GB)과 `Q8_0`(8.10 GB) 가운데 저장 공간에 맞는 `Qwen2.5-7B-Instruct-Q4_K_M.gguf`를 후보로 고른다.
> 3. 엔진과 실행 메모리까지 확인한 후 내려받는다. **Library → My Models**에서 해당 모델의 **모델 기본 구성 편집 → Info**를 열어 **File**과 **Quantization**이 고른 값과 일치하는지 확인한다.
>
> [배포 파일과 크기](https://huggingface.co/bartowski/Qwen2.5-7B-Instruct-GGUF)

[LM Studio 모델 검색과 다운로드](https://lmstudio.ai/docs/app/basics/download-model) · [LM Studio 모델 카탈로그](https://lmstudio.ai/models) · [예시 저장소의 모델 카드](https://huggingface.co/Qwen/Qwen2.5-7B-Instruct-GGUF)
