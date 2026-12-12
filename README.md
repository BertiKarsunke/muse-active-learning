# Muse 능동 학습 스킬

Muse는 작업이 막히면 먼저 메모리를 확인하고, 적용할 방법이 없을 때 필요한 정보를 검색합니다. 추천 이유와 제약을 설명한 뒤, 사용자 확인을 받고 새 방법을 시도합니다. 사용자가 만족한 방법은 `memory/방법.md`에 기록합니다. 같은 방법을 5회 이상 사용하고 검증된 개선을 2회 이상 거치면, Muse가 별도 스킬로 만드는 것을 제안하고 사용자 승인을 기다립니다.

## 설치

1. `skills/muse-active-learning/` 폴더 전체를 Muse의 스킬 디렉터리에 복사합니다.
2. `skills/muse-active-learning/templates/AGENTS-snippet.md`의 내용을 전역 `AGENTS.md`에 추가합니다.
3. (선택) `memory/방법.md`가 아직 없으면 `skills/muse-active-learning/templates/방법.md`를 해당 경로에 복사해 방법 목록의 템플릿으로 사용합니다.

저장소 링크를 Muse에 보내고 설치를 요청할 수도 있습니다.

> 이 스킬을 설치해 줘: https://github.com/BertiKarsunke/muse-active-learning
> 그리고 AGENTS-snippet.md의 규칙을 전역 AGENTS.md에 추가해 줘.

이미 `memory/`에 예전 중국어 파일명으로 저장한 방법 목록이 있다면, 새 템플릿으로 덮어쓰지 말고 기존 파일의 내용을 유지한 채 `memory/방법.md`로 이름만 바꾸세요.

## 디렉터리 구조

```
skills/muse-active-learning/
├── SKILL.md                 # 스킬 본문
└── templates/
    ├── AGENTS-snippet.md    # AGENTS.md에 추가할 필수 호출 규칙
    └── 방법.md               # 메모리에 저장할 방법 목록 템플릿
```

## Muse AI QQ 그룹 (2,000명 규모)

「Muse | AI黑科技分享」 QQ 그룹 번호는 **`603224798`**입니다. QQ에서 아래 QR 코드를 스캔하거나 그룹 번호를 검색해 가입할 수 있습니다.

가입 신청 시 비고란에 **GitHub**라고 적어 주세요.

<a href="assets/muse-ai-qq-group.jpg"><img src="assets/muse-ai-qq-group.jpg" alt="QQ 그룹 603224798 가입용 QR 코드" width="280"></a>

## 감사의 말

[@HoneyBiu](https://x.com/HoneyBiu)의 글 [Muse가 능동적으로 학습하게 하기](https://x.com/HoneyBiu/status/2129199357215793307)에서 아이디어를 얻었습니다. [원본 저장소](https://github.com/shuo4476-ship-it/muse-active-learning)는 이 아이디어를 바로 설치할 수 있는 스킬로 정리했습니다.

## 라이선스

MIT
