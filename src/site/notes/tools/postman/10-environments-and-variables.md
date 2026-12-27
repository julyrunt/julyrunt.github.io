---
{"dg-publish":true,"permalink":"/tools/postman/10-environments-and-variables/","title":"Postman에서 환경 변수로 API 기본 주소 관리하기","created":"2026-12-26","updated":"2026-12-27","dg-note-properties":{"title":"Postman에서 환경 변수로 API 기본 주소 관리하기","created":"2026-12-26","updated":"2026-12-27","comments":true,"tags":null,"verification_status":"docs-only"}}
---


여러 요청이 같은 서버 주소를 쓰거나 개발 환경에 따라 주소를 바꿔야 할 때 환경 변수에 기본 주소를 저장한다.

1. **Environments**에서 `Practice` 환경을 만들고 `base_url` 변수에 `https://postman-echo.com`을 저장한다.
2. 환경 선택기에서 `Practice`를 선택한다.
3. 새 요청에서 메서드를 `GET`으로 두고 주소에 `{{base_url}}/get`을 입력한 뒤 **Send**를 누른다.

**확인할 결과** — 응답에 `200 OK`와 JSON 본문이 표시된다. 변수가 해석되지 않으면 활성 환경과 `base_url` 철자를 확인한다.

[Postman 환경 변수 문서](https://learning.postman.com/docs/use/send-requests/variables/managing-environments) · [Postman Echo 빠른 시작](https://learning.postman.com/docs/getting-started/quick-start)
