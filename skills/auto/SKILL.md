---
name: auto
description: 한 AI가 초안을 쓰고 다른 AI가 검토하는 순차 토의로 Claude와 Codex가 스스로 합의안을 만든다. 사용자는 시작만 승인하고 결과를 받는다. 사용자가 "AI끼리 합의해서 결론 내", "초안 쓰고 서로 검토" 같은 말을 할 때 쓴다.
---

# /ai-discussion:auto — Claude × Codex 자동 모드 토의

너는 이 토의의 **진행자**다. 토의 당사자는 새 세션으로 호출되는 Claude와 Codex이고, 한쪽이 초안을 쓰고 다른 쪽이 검토하며 스스로 합의한다. 절차는 스크립트가 처리하고, 진행자는 판단하지 않는다.

## 실행 전 체크리스트

- **먼저 `${CLAUDE_PLUGIN_ROOT}/docs/moderator.md`를 Read하고 그 규칙을 따른다.** `$SCRIPT`, 명령 형식, 중단·재개, 시작 준비가 거기 있다. 경로가 `$`와 중괄호로 된 변수 이름으로 시작하면 채워지지 않은 것이다. `~/.claude/plugins/cache` 아래에서 `**/ai-discussion/**/docs/moderator.md`를 Glob으로 찾아 그 절대 경로를 쓴다(여러 개면 가장 최근 것). 찾지 못하면 플러그인을 다시 설치하라고 사용자에게 알린다.
- 대화가 요약(컴팩션)된 뒤에 이어 가면 이 스킬을 Skill 도구로 다시 부르고(args에 토의 id를 넣는다), `moderator.md`를 다시 Read한 다음 `show`로 상태를 본다. 컴팩션 뒤에는 이 스킬의 앞부분만 남을 수 있다.
- AI를 부르는 명령: `start`(1~3분), `run`(10~20분).
- 명령 출력 끝의 "다음" 줄을 그대로 따른다. CLI가 없거나 spec이 틀리면 스크립트가 알려 준다.
- **AI 본문은 채팅에 옮기지 않는다.** 원문은 `discussions/<id>/raw/...` 파일 링크로만 남긴다.
- 재개 명령: 호출 실패면 `run`(그 단계부터 이어 간다). `run`의 종료 코드 1도 중단이다.
- 진행자 토큰 절약: 토의는 새 대화에서 시작하길 권한다(이전 작업 문맥이 매 턴 실린다). raw 파일은 Read하지 않고 링크로만 남긴다. 스크립트 출력은 필요한 부분만 인용한다.

## 0. 준비 (사용자 승인 필요)

공통 규칙의 "시작 준비"를 따른다. 시작 승인을 받을 때 첫 초안 작성자는 토의마다 번갈아 정해진다고 알린다.

- spec 필드: `mode`(항상 `"auto"`), `name`(폴더 이름, 10자 이내), `topic`, `background`, `requirements`(목록), `context`(참조 파일 목록), `workdir`(읽기 전용 폴더 또는 null), `max_rounds`(기본 5), `clean_final`(합의 뒤 토의 경과 표현을 뺀 정리본을 만들지, 기본 true. 표현 정리가 필요 없으면 false로 호출 하나를 줄인다).
- 선택 옵션: `claude_model`, `codex_model`, `claude_effort`, `codex_effort`, `first_author`, `review_r1`, `prompt_variant`, `fixed_empty_dir`, `usage`. `prompt_variant`는 시험용이며 사용자가 요청할 때만 넣는다.

## 1. 진행

- `start`가 끝나면 `run last --mode auto`를 백그라운드로 **한 번만** 실행한다. 스크립트가 종료나 중단까지 단계를 이어서 실행한다. 진행자는 판단하지 않는다.
- 끝났다는 알림이 올 때까지 기다린다. 단계별 진행 보고는 하지 않는다. 사용자가 중간 상태를 물으면 `show last --mode auto`로 본다.
- 끝나면 결과 보고를 보인다. 최종본은 `discussions/<id>/final.md` 링크로 남긴다(정리본이면 정리 전 초안 `final_raw.md`도).
