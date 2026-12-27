---
{"dg-publish":true,"permalink":"/ai-models/40-apple-mlx-and-siri-ai/","title":"Apple의 MLX와 Siri AI는 어떻게 다른가","created":"2026-12-27","updated":"2026-12-27","dg-note-properties":{"title":"Apple의 MLX와 Siri AI는 어떻게 다른가","created":"2026-12-27","updated":"2026-12-27","comments":true,"tags":null}}
---


**MLX는 개발자가 모델을 실행하는 데 쓰는 도구다. Siri AI는 사용자의 질문과 작업을 처리하는 제품 기능이다.** 두 가지는 서로 다른 기준으로 성과를 볼 수 있다.

## Apple AI에서 맡는 역할

| 구분 | 하는 일 | 예시 |
| --- | --- | --- |
| **기계학습 프레임워크** | 모델 실행에 필요한 수치 계산을 처리한다. Apple Silicon의 CPU와 GPU가 메모리를 공유하는 구조를 활용한다. | MLX |
| **모델** | 입력을 이해하고 답변을 생성한다. | Apple Foundation Models |
| **제품 기능** | 대화나 앱 조작을 통해 사용자 요청을 처리한다. | Apple Intelligence의 Siri AI |

[MLX 공식 문서](https://github.com/ml-explore/mlx/) · [Apple Intelligence 아키텍처](https://www.apple.com/newsroom/2026/06/apple-intelligence-brings-powerful-ai-capabilities-into-everyday-experiences/)

> [!example] Mac에서 Qwen을 실행할 때
> - **모델** — Qwen이 입력을 바탕으로 답변을 만든다.
> - **실행 도구** — MLX LM이 Apple의 MLX 라이브러리를 사용해 계산한다.
>
> [MLX LM](https://github.com/ml-explore/mlx-lm) · [Qwen3 MLX 배포 예시](https://huggingface.co/mlx-community/Qwen3-8B-4bit)

## 개발 성과와 사용자 체감이 다른 이유

- **필요한 기능이 다르다.** 모델을 로컬에서 실행할 수 있어도, Siri가 메시지에서 약속을 찾아 캘린더에 넣으려면 개인 문맥을 검색하고 앱의 동작을 호출할 수 있어야 한다. [Siri AI의 개인 문맥과 앱 연동](https://www.apple.com/newsroom/2026/06/apple-introduces-siri-ai-a-profoundly-more-capable-and-personal-assistant/)
- **제품 기능의 출시가 늦어졌다.** Apple은 2024년에 개인 문맥과 앱 연동을 예고했다. 새 Siri AI는 2026년 9월에 베타로 나왔고, 12월 업데이트에서 Apple 앱 연동이 확대됐다. [2024년 발표](https://www.apple.com/newsroom/2024/06/introducing-apple-intelligence-for-iphone-ipad-and-mac/) · [2026년 9월 출시](https://www.apple.com/newsroom/2026/09/siri-ai-a-profoundly-more-capable-and-personal-assistant-is-here/) · [12월 업데이트](https://www.apple.com/newsroom/2026/12/apple-expands-siri-ai-to-be-even-more-helpful-with-27-3-software-updates/)
- **모델과 실행 환경을 함께 개발한다.** Apple은 다음 세대 Apple Foundation Models를 Google의 Gemini 기술을 활용해 공동 개발했다. 모델은 기기와 Private Cloud Compute에서 실행되도록 구성됐다. [Apple Foundation Models 발표](https://www.apple.com/newsroom/2026/06/apple-intelligence-brings-powerful-ai-capabilities-into-everyday-experiences/)
