---
{"dg-publish":true,"permalink":"/tools/lm-studio/40-library/20-model-load-defaults/","title":"LM Studio Library의 Load 탭에서 로딩 기본값 이해하기","created":"2026-12-27","updated":"2026-12-27","dg-note-properties":{"title":"LM Studio Library의 Load 탭에서 로딩 기본값 이해하기","created":"2026-12-27","updated":"2026-12-27","comments":true,"tags":null,"docs_checked_on":"2026-12-27","tool_version":"0.4.32","last_tested":"2026-12-27","verification_status":"tested"}}
---


**Library → 모델 기본 구성 편집 → Load**에서는 모델을 메모리에 올릴 때 적용할 기본값을 본다.

| 화면 구역 | 항목 | 하는 일 |
| --- | --- | --- |
| **Engine Override** | [[tools/lm-studio/40-library/25-model-engines\|Engine Override]] | 이 모델을 실행할 엔진을 지정한다. 엔진을 바꾸면 이미 불러온 이 모델의 인스턴스가 내려간다. |
| **Context and Offload** | **컨텍스트 길이** | 모델이 한 번에 다룰 입력과 출력 문맥의 길이를 설정한다. |
| **Context and Offload** | **GPU 오프로딩** | 모델의 일부를 GPU에서 처리하도록 배분한다. |
| **Advanced** | 고급 로딩 옵션 | 표시되는 항목은 모델과 엔진에 따라 달라질 수 있다. |

모델별 로딩 기본값은 다음에 해당 모델을 불러올 때 적용된다.

> [!example] 한 모델에만 컨텍스트 길이 적용하기
> 긴 문서를 다룰 모델을 선택하고 **Load**에서 컨텍스트 길이를 지정한다. 변경한 값은 해당 모델을 다시 불러올 때 확인한다.

화면의 구역과 항목은 앱에서 확인했다. 설정별 동작은 공식 문서를 기준으로 정리했다.

[LM Studio 모델별 로딩 기본값](https://lmstudio.ai/docs/app/advanced/per-model) · [모델 로딩 옵션](https://lmstudio.ai/docs/developer/rest/load)
