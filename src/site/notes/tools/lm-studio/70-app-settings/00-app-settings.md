---
{"dg-publish":true,"permalink":"/tools/lm-studio/70-app-settings/00-app-settings/","title":"LM Studio의 앱·모델·채팅 설정 구분하기","created":"2026-12-26","updated":"2026-12-27","dg-note-properties":{"title":"LM Studio의 앱·모델·채팅 설정 구분하기","created":"2026-12-26","updated":"2026-12-27","comments":true,"tags":null,"docs_checked_on":"2026-12-26","verification_status":"docs-only"}}
---


사이드바 하단의 **App Settings**에서 앱 전반의 설정을 연다. 모델별 로딩 설정과 답변 생성 설정은 각각 다른 화면에서 다룬다.

| 설정 범위 | 위치 | 예시 |
| --- | --- | --- |
| 앱 동작 | **App Settings → Developer** | Developer Mode 켜기 |
| 모델 로딩 | 모델을 불러올 때의 설정 또는 **Library → 모델 기본 구성 편집 → Load** | 컨텍스트 길이, GPU 오프로딩 |
| 응답 생성 | 채팅의 생성 설정 또는 프리셋 | Temperature, Top P, 응답 토큰 한도, 시스템 프롬프트 |

**컨텍스트 길이**는 모델이 한 번에 처리할 수 있는 입력·대화·출력의 범위와 관련된다. **응답 토큰 한도**는 한 번의 생성에서 출력할 토큰 수를 제한한다. 같은 채팅에서 긴 답변만 줄이고 싶다면 응답 토큰 한도를 먼저 확인한다.

모델별 로딩 기본값을 저장하면 **다음 로딩부터** 해당 모델에 적용된다. 현재 대화의 생성 옵션을 반복해서 쓰려면 프리셋으로 저장할 수 있다.

[모델별 로딩 기본값](https://lmstudio.ai/docs/app/advanced/per-model) · [생성 설정 프리셋](https://lmstudio.ai/docs/app/presets)
