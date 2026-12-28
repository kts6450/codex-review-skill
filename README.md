# Claude 가 짜고 Codex 가 리뷰하기

AI 하나로 만들고 그 AI 에게 검사까지 맡기면 같은 착각을 두 번 합니다. 이 스킬은 둘을 나눕니다.

1. Claude 가 코드를 짜고 GitHub 에 PR(변경 요청)을 올립니다.
2. Codex 가 바뀐 부분을 읽고 잘못된 곳을 적습니다. 파일은 고치지 못합니다.
3. Claude 가 지적이 맞는지 확인하고, 맞는 것만 고칩니다.
4. Codex 가 다시 봅니다. 「고칠 것 없음」이 나올 때까지 횟수 제한 없이 되풀이합니다.
5. 합치는 것은 사람이 정합니다.

## 준비물

| 무엇 | 하는 일 |
|---|---|
| [Claude Code](https://claude.com/claude-code) | 코드를 짭니다 |
| [Node.js](https://nodejs.org) 18 이상 | 리뷰 스크립트를 돌립니다 |
| [GitHub CLI](https://cli.github.com) | 설치하고 터미널에서 `gh auth login` |
| [Codex CLI](https://github.com/openai/codex) | `npm i -g @openai/codex` 를 하고 `codex login` |

Codex 는 ChatGPT 계정으로 로그인합니다. 요금제마다 사용 한도가 있고, 리뷰를 여러 번 돌리면 그만큼 씁니다.

## 설치

Claude Code 를 열고 두 줄을 차례로 입력합니다.

```text
/plugin marketplace add kts6450/codex-review-skill
/plugin install codex-pr-review@codex-review
```

## 쓰기

Claude 에게 말로 부탁합니다.

```text
로그인 화면 만들고 PR 올린 다음 코덱스로 리뷰해줘. 문제 없다고 할 때까지 고쳐줘.
```

이미 올린 PR 은 번호로 말합니다.

```text
PR 3번 코덱스 리뷰 돌려줘. 결제 실패했을 때를 특히 봐줘.
```

늘 이렇게 일하게 하려면 프로젝트의 `CLAUDE.md` 에 한 줄을 적어 둡니다.

```text
PR 을 만들면 codex-pr-review 스킬로 Codex 리뷰를 CLEAN 까지 돌린다. 합치는 것은 내가 한다.
```

## 알아둘 것

- 지적이 다 맞는 것은 아닙니다. Codex 도 틀리므로 Claude 가 먼저 확인합니다.
- 통과했다고 버그가 없는 것은 아닙니다. 화면은 직접 눌러 보세요.
- PR 의 코드는 GitHub 와 OpenAI 로 갑니다. 비밀번호와 API 키는 코드에 넣지 마세요.
