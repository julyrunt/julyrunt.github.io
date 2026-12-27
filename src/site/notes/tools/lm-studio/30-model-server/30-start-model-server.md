---
{"dg-publish":true,"permalink":"/tools/lm-studio/30-model-server/30-start-model-server/","title":"LM Studio Model Server를 켜고 모델 목록 확인하기","created":"2026-12-27","updated":"2026-12-27","dg-note-properties":{"title":"LM Studio Model Server를 켜고 모델 목록 확인하기","created":"2026-12-27","updated":"2026-12-27","comments":true,"tags":null,"docs_checked_on":"2026-12-27","tool_version":"0.4.32","last_tested":"2026-12-27","verification_status":"tested"}}
---


Model Server를 켠 뒤 **모델 목록을 조회하는 요청**으로 연결을 확인한다.

1. 왼쪽 사이드바에서 **Model Server → Local Server**를 연다.
2. 서버가 꺼져 있으면 **Status** 옆 스위치로 시작한다. 화면에 표시된 접속 주소를 확인한다.
3. 서버 주소 뒤에 `/api/v1/models`를 붙여 `GET` 요청을 보낸다.

> [!example] 기본 주소로 목록 요청하기
> `curl http://localhost:1234/api/v1/models`
>
> `localhost`는 요청을 보내는 컴퓨터 자신을 가리킨다. 포트가 다르면 화면에 표시된 값을 사용한다.

**확인할 결과** — 응답에 `models` 목록이 나온다. 서버에 인증이 설정되어 있으면 요청에 API 토큰이 필요하다.

**검증 범위** — 이미 실행 중인 LM Studio 서버에 요청해 HTTP `200`과 `models` 배열을 확인했다.

[LM Studio API 빠른 시작](https://lmstudio.ai/docs/developer/rest/quickstart) · [모델 목록 조회](https://lmstudio.ai/docs/developer/rest/list)
