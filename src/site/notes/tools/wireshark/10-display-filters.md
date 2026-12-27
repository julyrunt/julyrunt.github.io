---
{"dg-publish":true,"permalink":"/tools/wireshark/10-display-filters/","title":"Wireshark에서 특정 TCP 포트 패킷만 표시하기","created":"2026-12-26","updated":"2026-12-27","dg-note-properties":{"title":"Wireshark에서 특정 TCP 포트 패킷만 표시하기","created":"2026-12-26","updated":"2026-12-27","comments":true,"tags":null,"verification_status":"docs-only"}}
---


이미 수집한 패킷에서 특정 TCP 포트가 출발지 또는 목적지인 패킷만 보고 싶을 때 디스플레이 필터를 사용한다.

1. TCP 트래픽이 담긴 실습용 캡처를 연다.
2. 상단 디스플레이 필터 입력란에 `tcp.port == 443`을 입력하고 Enter를 누른다.
3. 표시된 패킷의 세부 정보에서 **Transmission Control Protocol**을 펼쳐 출발지 포트와 목적지 포트를 확인한다.

**확인할 결과** — 표시된 패킷은 두 포트 중 하나가 443이다. 필터를 지우면 전체 목록이 다시 나타난다. 캡처 파일에는 전체 패킷이 남는다.

[Wireshark 디스플레이 필터 문서](https://www.wireshark.org/docs/wsug_html_chunked/ChWorkDisplayFilterSection.html)
