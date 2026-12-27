---
{"dg-publish":true,"permalink":"/tools/intellij-idea/10-run-configurations/","title":"IntelliJ IDEA에서 Java 앱 실행 구성 만들기","created":"2026-12-26","updated":"2026-12-27","dg-note-properties":{"title":"IntelliJ IDEA에서 Java 앱 실행 구성 만들기","created":"2026-12-26","updated":"2026-12-27","comments":true,"tags":null,"verification_status":"docs-only"}}
---


Java 프로젝트의 진입점과 실행 인자를 정해 두고 반복해서 실행할 때 사용한다.

1. Java 프로젝트를 열고 **Run → Edit Configurations**에서 **+ → Application**을 선택한다.
2. 구성 이름을 지정하고 **Main class**에 `main()`이 있는 클래스를 선택한다. 필요하면 **Program arguments**에 앱이 받는 인자를 입력한다.
3. **OK**로 저장한다. 상단 실행 목록에서 방금 만든 구성을 선택하고 **Run**을 누른다.

**확인할 결과** — Run 창에서 선택한 클래스의 출력이 나타나는지 확인한다. 앱이 인자를 출력한다면 입력한 값도 확인한다.

[JetBrains 실행 구성 문서](https://www.jetbrains.com/help/idea/run-debug-configuration.html) · [Application 구성 필드](https://www.jetbrains.com/help/idea/run-debug-configuration-java-application.html)
