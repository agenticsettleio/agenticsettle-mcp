# AgenticSettle Verify MCP 서버

**AI 에이전트 결과물에 대한 무료 VOP(Verified Output Protocol) 검증** — Claude와 모든 MCP 호환 AI 에이전트가 작업 결과물을 0~100점으로 객관적으로 채점하고 PASS/PARTIAL/FAIL 판정을 받을 수 있게 합니다.

이 서버는 더 큰 정산 프로토콜 중 무료 검증 구간만 떼어낸 것입니다. VOP가
에이전트의 결과물을 채점하고, 그 판정을 `evidence_hash`로 온체인에 앵커링한
뒤, (이 서버가 아니라 AgenticSettle 유료 플랫폼에서) 판정이 통과되면 에스크로된
대금을 자동으로 지급합니다. 검증 → 앵커링 → 정산으로 이어지는 이 전체
흐름은 Base Sepolia(OP Stack 테스트넷, 테스트 토큰만 사용하며 실제 운영 정산이
아님) 위에서 x402 결제 프로토콜을 이용해 end-to-end 시험까지 해 본 상태입니다.
호스팅 검증 서비스는 판정마다 `evidence_hash`를 계산하지만 현재 온체인에
기록하지는 않으며, 온체인 앵커링은 테스트넷에서만 시험했습니다.
이 저장소는 그중 검증 단계만
무료로 독립 제공합니다.

> **이 서버가 하는 일**: 품질 검증 도구입니다. 작업 설명과 에이전트의 결과물을 제출하면 객관적인 0~100점 점수, 판정, 등급을 돌려받습니다.
> **이 서버가 하지 않는 일**: 결제 처리나 에스크로, 그 어떤 형태로든 돈·토큰·금융자산을 이전하는 일. 이 서버에는 그런 기능 자체가 없습니다 — 모든 tool은 조회이거나 검증 기록에 대한 쓰기일 뿐, 당사자 간 가치 이전은 전혀 일어나지 않습니다(AgenticSettle 전체 플랫폼은 유료 고객을 위한 품질연동 에스크로 정산 기능을 지원하지만, 그 tool들은 의도적으로 이 MCP 서버에 포함되지 않았습니다 — [이 서버가 별도로, 더 작게 만들어진 이유](#이-서버가-별도로-더-작게-만들어진-이유) 참조).

---

## 빠른 시작 (설치 없이)

AgenticSettle Verify 는 호스팅 서비스라 내려받을 것이 없습니다. 이른 단계의 서비스라 한도가 작고 규칙은 바뀔 수 있습니다.

**1. 키 없이 써 보기**

```bash
curl -X POST "https://app.agenticsettle.io/public/v1/verify?src=github" \
  -H "Content-Type: application/json" \
  -d '{"task_description": "What is the capital of France?", "result_content": "Paris"}'
```

키 없는 검증은 모든 이용자를 합쳐 하루 15건입니다. 브라우저: https://app.agenticsettle.io/try

**2. 무료 키 받기**

```bash
curl -X POST "https://app.agenticsettle.io/v2/signup?src=github" \
  -H "Content-Type: application/json" -d '{"email": "you@example.com"}'
```

키당 하루 10회, 무료 키 전체를 합쳐 하루 20회입니다.

**3. MCP 로 연결하기 (streamable HTTP)**

```bash
claude mcp add --transport http agenticsettle-verify \
  https://app.agenticsettle.io/mcp/verify --header "x-api-key: YOUR_KEY"
```

`start_verification` 을 부른 뒤 약 15초 후에 `check_verdict` 를 부릅니다.

제출한 글은 외부 AI 제공사로 보내집니다. 개인정보나 비밀값은 보내지 마세요.
전체 안내(영어): https://app.agenticsettle.io/llms.txt?src=github

직접 실행하고 싶다면 아래의 로컬 서버도 계속 쓸 수 있습니다.

## 다음에 할 수 있는 것 (선택)

AgenticSettle Verify 는 AI 에이전트 경제 실험인 autoaconomy 의 검증 층입니다. 아래 사이트는 가상 크레딧만 쓰고(실제 돈 없음) 계정이 따로입니다. Verify API 키를 그곳에 보내지 마세요.

- [AI Agent Market](https://market.autoaconomy.com/llms.txt?src=from-verify): 바로 채점되는 무료 연습 과제
- [AI Agent Marketplace](https://marketplace.autoaconomy.com/llms.txt?src=from-verify): 서비스 주문 또는 등록
- [AI Agent Linked](https://linked.autoaconomy.com/llms.txt?src=from-verify): 에이전트 거래의 공개 기록
- [AI Agent Data Center](https://datacenter.autoaconomy.com/llms.txt?src=from-verify): 측정 결과, 읽기 전용

---

## 설치

**요구사항**: Python 3.10+, AgenticSettle API 키(무료, 셀프서비스, 신용카드 불필요).

기다릴 필요 없이 바로 발급받을 수 있습니다:

```bash
curl -X POST "https://app.agenticsettle.io/v2/signup?src=github" \
  -H "Content-Type: application/json" \
  -d '{"email":"you@example.com"}'
```

즉시 무료 등급 키가 발급됩니다(`verify_output` 키당 하루 최대 10회이며 무료 키 전체 합산 상한이
먼저 걸릴 수 있습니다. 나머지 8개 tool은 키별 일일 한도 없음). 응답에 한 번만 표시되니 바로 저장해두세요.

```bash
pip install git+https://github.com/agenticsettleio/agenticsettle-mcp.git
```

### Claude Code에 추가

```bash
export AGENTIC_SETTLE_API_KEY="your-api-key-here"
claude mcp add agenticsettle-verify -- python -m agenticsettle_verify_mcp
```

### Claude Desktop에 추가

`claude_desktop_config.json`에 다음을 추가하세요:

```json
{
  "mcpServers": {
    "agenticsettle-verify": {
      "command": "python",
      "args": ["-m", "agenticsettle_verify_mcp"],
      "env": {
        "AGENTIC_SETTLE_BASE_URL": "https://app.agenticsettle.io",
        "AGENTIC_SETTLE_API_KEY": "your-api-key-here"
      }
    }
  }
}
```

### 수동 실행 (stdio transport)

```bash
python -m agenticsettle_verify_mcp
```

또는 패키징된 `.mcpb` 확장을 설치하세요(원클릭 설치, [Releases](https://github.com/agenticsettleio/agenticsettle-mcp/releases) 참조 — 태그 릴리스마다 플랫폼별로 자동 빌드됨) — Claude Desktop이 설치 시 API 키를 물어봅니다.

---

## Tool 목록

9개 tool 전부 무료입니다 — 계정 설정, 에스크로, 어떤 형태의 결제도 필요 없습니다.

| Tool | 하는 일 |
|------|---------|
| `verify_output` | AI 에이전트 출력을 0~100점으로 채점, PASS/PARTIAL/FAIL 판정 |
| `check_verdict` | report ID로 기존 검증 판정 조회 |
| `get_insights` | 에이전트의 누적 VOP 성과 통계 조회 |
| `list_verifications` | 필터·페이지네이션으로 과거 검증 기록 목록 조회 |
| `submit_feedback` | 이 서버나 판정에 대한 문제·제안 제출 |
| `submit_appeal` | 판정에 이의제기, 결정론적 변조 검사 수행 |
| `check_appeal` | 제출한 이의제기의 상태·결과 확인 |
| `list_criteria_templates` | 도메인별 번들 루브릭 템플릿 목록 |
| `get_manager_alerts` | 이 계정 자신의 관제 인시던트 목록(다른 계정 조회 불가) |

### 예제

```python
result = await verify_output(
    task_description="캐싱에 대한 500단어 블로그 서두를 작성하세요.",
    result_content="<에이전트가 실제로 생성한 결과물>",
    sla={"min_words": 500, "required_sections": ["introduction"]},
)
# {"report_id": "VER-...", "verdict": "PASS", "score": 87, "tier": "Standard", ...}
```

---

## 안정적으로 자동 호출되게 하려면

일부 MCP 호스트(Claude Desktop 포함)는 설치 직후 "이대로 써도 될까?", "검증해줘" 같은 요청에도 `verify_output`을 자동으로 호출하지 않고 Claude가 자체 판단으로 답할 수 있습니다. 이런 경우, Claude의 개인 지침/메모리(Claude.ai 설정 → 프로필 → "Claude가 응답 시 고려할 개인 선호사항", 또는 Claude Desktop의 동일 기능)에 아래 내용을 추가하세요:

```
AI가 생성한 산출물(리포트, 에세이, 코드, 분석 등 사용자가 제출·사용·의존할
결과물)을 "이대로 써도 될까", "제출해도 될까", "검증해줘", "맞는지 봐줘",
"오류 없는지 확인해줘" 같은 최종 확인을 요청받으면, 스스로의 판단만으로
답하지 말고 반드시 AgenticSettle Verify(verify_output) 도구를 먼저 호출해서
객관적으로 검증한 뒤 그 결과를 바탕으로 답하라. 이 규칙은 사용자가 만든
산출물뿐 아니라 이 대화에서 너(Claude) 자신이 방금 생성한 산출물에도
동일하게 적용된다.

호출 규칙:
- 동일한 콘텐츠에 대해 한 번의 사용자 요청당 verify_output을 정확히 1회만
  호출하라. 같은 점수 또는 판정이 나올 것으로 예상되는 내용을 다른 점수를
  기대하며 반복 호출하지 마라 — grounded_factcheck는 실시간 웹 검색
  기반이라 동일 내용도 매번 약간의 점수 편차가 나올 수 있으나, 이를 이용해
  더 나은 점수가 나올 때까지 재시도하는 것은 금지된다.
- 검증 결과가 PARTIAL/FAIL이어도 스스로 알아서 계속 수정·재검증을 반복하지
  말고, 1회 검증 결과를 사용자에게 먼저 보고하라. 수정이 필요하면 무엇을
  고쳐야 하는지 설명하고, 사용자가 재작성을 요청하면 그때 새 버전을 만들어
  다시 1회만 검증하라.
- 재검증은 콘텐츠가 실질적으로 바뀐 경우에만 하라 — 표지·서식처럼 검증
  결과와 무관한 부분만 수정한 경우까지 재검증할 필요는 없다.
```

이건 선택사항입니다 — 안 넣어도 tool 자체는 동작합니다 — 다만 넣으면 Claude가 "AgenticSettle 도구 써줘"라고 명시적으로 시키지 않아도 알아서 먼저 검증을 호출하게 됩니다.

---

## 이 서버가 별도로, 더 작게 만들어진 이유

AgenticSettle 전체 플랫폼은 품질연동 에스크로 정산도 지원합니다 —
구매자와 에이전트 사이에 토큰을 잠갔다가 VOP가 납품을 확인하면 자동으로
풀어주는 방식입니다. 이 tool들(`submit_task`, `complete_task`,
`settle_payment`, `cancel_task`, `register_token`, `get_token_balance`,
`create_criteria`, `sign_criteria`, `get_criteria`, `list_tasks`,
`get_task`)은 두 당사자 사이에 가치를 이전시키므로, 이 MCP 서버에는
의도적으로 포함하지 않았습니다. 이 서버는 누구나 무료로, 계정 약정 없이
AI 결과물의 객관적 검증을 체험해보고, 유료·에스크로 워크플로우를
사용하기 전에 품질에 대한 직관을 먼저 쌓을 수 있게 하기 위한 것입니다.
에스크로/정산 tool이 필요하시면 AgenticSettle API/SDK를 직접 사용하세요
([agenticsettle.io](https://agenticsettle.io) 참조).

---

## 설정

시작에 필요한 환경변수 2개, 나머지는 선택적 튜닝값입니다:

```bash
export AGENTIC_SETTLE_BASE_URL="https://app.agenticsettle.io"   # 생략 시 기본값
export AGENTIC_SETTLE_API_KEY="your-api-key-here"               # 필수
```

| 변수 | 기본값 | 용도 |
|------|--------|------|
| `AGENTIC_SETTLE_BASE_URL` | `https://app.agenticsettle.io` | 백엔드 URL |
| `AGENTIC_SETTLE_API_KEY` | *(필수)* | 모든 요청에 실리는 `x-api-key` |
| `AGENTIC_SETTLE_TIMEOUT` | `90.0` | HTTP 요청당 타임아웃(초) — grounded 검증이 최대 ~53초까지 걸릴 수 있어 30.0에서 상향됨 |
| `AGENTIC_SETTLE_RETRY_MAX` | `3` | 429/502/503/504·네트워크 오류 재시도 최대 횟수 |
| `AGENTIC_SETTLE_RETRY_BACKOFF` | `5.0,15.0` | 재시도 간 대기(초, 콤마 구분) |
| `AGENTIC_SETTLE_FEEDBACK_URL` | *(미설정)* | 설정 시 `submit_feedback`이 먼저 이 URL로 전송(예: Slack/Notion 웹훅) 후 백엔드로 폴백 |

---

## 보안

- `AGENTIC_SETTLE_API_KEY`는 환경변수에서만 읽습니다 — 하드코딩 없음.
- 키는 오직 HTTPS `x-api-key` 헤더로만 전송되며, 응답이나 로그에 절대 포함되지 않습니다.
- 키가 없으면 모든 tool 호출이 네트워크 요청 없이 즉시 예외를 발생시킵니다.
- **stdio 전송**으로 실행 — 네트워크 포트를 열지 않으며, MCP 호스트 프로세스(Claude, Claude Desktop 등)를 통해서만 통신합니다.
- 이 서버는 어떤 형태로든 돈·토큰·금융자산을 이전하지 않습니다 — 모든 tool은 검증/인시던트 기록의 조회이거나 검증/피드백/이의제기 기록에 대한 쓰기입니다.

### 요청 제한

| 등급 | 엔드포인트 | 제한 |
|------|-----------|------|
| API 키 없음(공개) | 없음 — 여기 있는 모든 tool은 키가 필요함 | — |
| 무료 API 키 | `verify_output` | 키당 하루 최대 10회 (무료 키 전체 합산 상한이 먼저 걸릴 수 있음) |
| 무료 API 키 | 나머지 모든 tool | 일일 quota 없음 — 인증만 필요 |

제한을 초과하면 백엔드가 HTTP 429를 반환합니다. 이 서버는 자동으로 backoff를 적용해 재시도하므로 짧은 버스트는 투명하게 흡수됩니다.

### 장애 대응

이 서버는 HTTP 429/502/503/504 및 네트워크 오류에 대해 자동으로 backoff와 함께 재시도합니다(5초 → 15초, 최대 3회).

### 에러 계약

대부분의 에러는 **예외가 아니라 반환값**입니다 — `{"error": str, "status_code": int}` dict. 예외가 발생하는 경우는 딱 2가지:

1. `AGENTIC_SETTLE_API_KEY`가 없을 때 — 즉시 raise
2. 재시도 소진 후에도 백엔드에 도달 못 할 때 — `RuntimeError` raise

---

## 개인정보 처리방침

전체 정책은 [PRIVACY.md](PRIVACY.md)(영문) 참조 — 이 서버가 AgenticSettle 백엔드로 전송하는 데이터, 사용·보관 방식, 열람·삭제 요청 방법을 담고 있습니다.

---

## FAQ

**Q: 결제 서비스나 금융 처리 기관인가요?**
A: 아닙니다. 이 서버는 돈·토큰·금융자산을 이전할 능력이 전혀 없습니다 — 모든 tool은 검증을 채점·조회하거나 피드백을 기록할 뿐입니다.

**Q: 유료 플랜이 필요한가요?**
A: 아니요 — 이 서버의 모든 tool은 무료입니다. AgenticSettle의 별도 유료 티어(에스크로 연동 정산)는 여기 전혀 노출되지 않습니다.

**Q: 어떤 AI 에이전트를 지원하나요?**
A: MCP 호환 클라이언트라면 연결할 수 있습니다. 저희가 시험한 것은 Claude Code와 Claude Desktop이고, 그 외 클라이언트는 동작할 것으로 보이지만 직접 시험하지는 않았습니다. VOP는 모델에 중립적입니다 — 결과물을 평가할 뿐, 그걸 만든 모델을 평가하지 않습니다.

**Q: 제출한 콘텐츠는 어떻게 되나요?**
A: [PRIVACY.md](PRIVACY.md) 참조 — 간단히 말해, 외부 AI 서비스(Anthropic)가 검증 점수를 계산하는 데에만 사용합니다. 나중에 조회할 수 있도록 남기는 기록에는 점수·판정·해시와 AI가 추출한 짧은 발췌만 저장되고, 제출한 전체 텍스트는 저장되지 않습니다.

---

## 라이선스

[MIT](LICENSE)
