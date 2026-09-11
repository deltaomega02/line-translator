# LINE 채팅 기반 한·일 언어학습 봇

일본인 지인과의 LINE 대화에서 메시지를 서로의 언어로 번역하고, 상대가 쓴 한국어를 교정해 주는 웹훅 봇입니다.

| 항목 | 내용 |
| --- | --- |
| 구분 | 개인 프로젝트 |
| 기간 | 2026.03 ~ 2026.07 사용 |
| 담당 | 구현, 배포, 실제 대화에서 사용 |

## 구현 환경

| 분류 | 사용 기술 | 선택 이유 |
| --- | --- | --- |
| 언어 · 서버 | Python 3.12 · Functions Framework | 상시 서버를 두지 않고 가볍게 운영하려고 함수 하나로 구성 |
| 클라우드 플랫폼 | GCP Cloud Functions | HTTP 트리거, 키와 사용자 ID는 환경변수로 주입 |
| 데이터베이스 | 사용하지 않음 | 대화 내용을 저장하지 않고 메시지 한 건씩 처리 |
| 라이브러리 | `line-bot-sdk` · `google-genai` | LINE Messaging API · Gemini 호출 |

구현 코드는 [main.py](main.py), 의존성은 [requirements.txt](requirements.txt)에 있습니다.

## 시스템 아키텍처

![LINE 언어학습 봇 시스템 아키텍처](docs/architecture.png)

| 구간 | 구성 |
| --- | --- |
| LINE → 함수 | LINE 플랫폼이 웹훅 URL로 이벤트 JSON을 HTTP POST. 헤더의 `X-Line-Signature`를 채널 시크릿으로 검증하고 실패 시 400 응답 |
| 함수 → Gemini | `google-genai` SDK로 `gemini-3.5-flash` 호출. 프롬프트는 system instruction, 메시지는 contents로 전달. 클라이언트 타임아웃 15초 |
| 함수 → LINE | 결과를 reply token으로 reply API에 전달 (웹훅 요청 안에서 동기 처리) |

## 구현 기능

- 웹훅 서명 검증, 등록된 두 사용자 ID의 메시지에만 응답
- 글자의 유니코드 범위로 언어 판별 (가나 → 일본어, 한글 → 한국어, 한자만 있으면 일본어)
- 발신자와 언어에 따라 프롬프트 선택: 본인 메시지 → 일본어 번역 / 상대의 일본어 → 한국어 번역 / 상대의 한국어 → 교정
- 한국어 채점과 교정: 상대가 쓴 한국어가 얼마나 자연스러운지 모델이 100점 만점으로 채점. 자연스러우면 점수와 👍만, 어색하면 한국인이 실제로 쓰는 표현으로 바꿔 함께 답장
- 메신저 말투 번역: 반말, ㅋㅋㅋ ↔ w · 笑, ㅜㅜ ↔ 泣 변환 규칙을 프롬프트에 명시
- `!질문` 명령: Gemini의 Google Search 도구로 검색해 발신자의 언어로 답변, 오류 시에도 발신자의 언어로 안내
- `!내아이디` 명령: 사용자 검증 전에 처리해, 등록 전에도 본인 LINE ID 확인 가능

## 문제 해결

### 1. 한자만 있는 메시지의 언어 판별: 대화 상대를 반영한 규칙

- **해결**: 가나 검사로 구분되지 않는 한자 단독 메시지는, 상대가 일본어 사용자라는 점을 반영해 일본어로 분류. 규칙으로 판별해 모델 호출 없이 처리

### 2. 답장 토큰이 만료되는 문제: 타임아웃과 추론 설정

- **문제**: Gemini 응답이 늦어지면 LINE reply 토큰이 만료되어 답장 불가
- **해결**: Gemini 클라이언트에 15초 타임아웃 설정. 번역 · 교정은 짧은 메시지라 추론(`thinking_budget=0`)을 끄고, 검색 답변만 기본값 사용

## 배포

저장소 루트에서 환경 변수를 채워 배포합니다. 진입점 함수는 `line_webhook`입니다.

| 환경 변수 | 설명 |
| --- | --- |
| `LINE_CHANNEL_ACCESS_TOKEN` | LINE 채널 액세스 토큰 |
| `LINE_CHANNEL_SECRET` | LINE 채널 시크릿 |
| `GEMINI_API_KEY` | Gemini API 키 |
| `USER_ID_SELF` | 본인의 LINE 사용자 ID |
| `USER_ID_PARTNER` | 지인의 LINE 사용자 ID |

```bash
gcloud functions deploy line-translator \
  --runtime python312 --trigger-http --entry-point line_webhook \
  --set-env-vars 'LINE_CHANNEL_ACCESS_TOKEN=값,LINE_CHANNEL_SECRET=값,GEMINI_API_KEY=값,USER_ID_SELF=값,USER_ID_PARTNER=값'
```

배포 후 생성된 URL을 LINE Developers 콘솔의 Webhook URL로 등록하면 동작합니다.
텍스트 메시지만 처리하며, 번역 · 교정과 검색 기능은 지정된 두 계정에서만 호출할 수 있습니다.
