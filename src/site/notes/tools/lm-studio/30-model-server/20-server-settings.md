---
{"dg-publish":true,"permalink":"/tools/lm-studio/30-model-server/20-server-settings/","title":"LM Studio의 Server Settings 항목 이해하기","created":"2026-12-27","updated":"2026-12-27","dg-note-properties":{"title":"LM Studio의 Server Settings 항목 이해하기","created":"2026-12-27","updated":"2026-12-27","comments":true,"tags":null,"docs_checked_on":"2026-12-27","tool_version":"0.4.32","last_tested":"2026-12-27","verification_status":"tested"}}
---


**Model Server → Local Server**에서 **Server Settings**를 누르면 버튼 아래에 설정 항목이 펼쳐진다. 항목 이름과 순서는 앱에서 확인했다. 설정별 동작 설명은 공식 문서를 따랐다.

## 접속과 인증

| 화면에 표시되는 항목 | 하는 일 |
| --- | --- |
| **Server Port** | API 요청을 받는 포트 번호를 정한다. |
| **Require Authentication** | 요청에 유효한 API 토큰을 요구한다. 토큰 목록은 **Manage Tokens**에서 관리한다. |
| **로컬 네트워크에서 제공** | 같은 로컬 네트워크의 다른 기기에서 서버에 접속하도록 허용한다. |

## MCP와 브라우저 요청

| 화면에 표시되는 항목 | 하는 일 |
| --- | --- |
| **Allow per-request MCPs** | API 요청이 그 요청에서만 사용할 원격 MCP 서버를 지정하도록 허용한다. |
| **Allow calling servers from mcp.json** | API 요청에서 앱의 `mcp.json`에 등록된 MCP 서버를 쓰도록 허용한다. **Require Authentication**이 필요하다. |
| **CORS 활성화** | API와 다른 주소에서 열린 웹 페이지가 브라우저를 통해 API를 호출할 수 있도록 허용한다. |

## 모델을 메모리에 두는 방식

| 화면에 표시되는 항목 | 하는 일 |
| --- | --- |
| **실시간 모델 로딩** | 요청이 들어오면 필요한 모델을 메모리에 올린다. 이렇게 요청 시점에 불러오는 방식을 JIT 로딩이라고 한다. |
| **사용하지 않는 JIT 로드 모델 자동 언로드** | 일정 시간 요청이 없는 JIT 모델을 메모리에서 내린다. |
| **최대 유휴 TTL** | 요청이 끊긴 뒤 모델을 메모리에 둘 시간을 분 단위로 정한다. |
| **마지막 JIT 로드 모델만 유지** | 새 모델을 JIT로 올릴 때 이전에 JIT로 올린 모델을 메모리에서 내린다. |

[LM Studio 서버 설정](https://lmstudio.ai/docs/developer/core/server/settings) · [유휴 TTL과 자동 언로드](https://lmstudio.ai/docs/developer/core/ttl-and-auto-evict)
