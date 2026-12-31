# hyeseongkit

여러 AI 서비스(Claude / Claude Code / Codex / Antigravity / 로컬 모델)를 오가며 **하나의 작업을 이어서** 하기 위한 개인용 CLI 허브. 첫 번째 기능은 **세션 영속화**다.

- **무엇을**: 작업 상태를 저장해 두고, 다른 기기나 다른 AI 도구에서 이어받는다
- **왜**: 도구를 바꿀 때마다 결정과 그 근거를 다시 논의하게 된다
- **어떻게**: `hk push`로 저장하고 `hk resume`으로 불러온다. Claude Code에서는 세션을 시작할 때 자동으로 불러온다

> **상태: 허브·CLI·Claude Code 어댑터 구현 완료, NAS에 배포해 개인 용도로 사용 중.**
> 2026-08-14에 재부팅 후 자동 복구까지 확인했다 ([런북 §8-4](docs/nas_deploy_runbook.md)).
> 볼트 렌더용 livesync-bridge는 이후 단계(P4)이고, 요약·의미 검색은 아직 없다.

## 문제

모델의 내부 상태는 원리적으로 이전할 수 없고, 대화 전사를 통째로 옮기는 것도 컨텍스트·비용 한계로 실패한다. 옮길 수 있는 것은 **증류된 상태**뿐이다. 다만 증류를 요약과 동일시하면 결정의 근거가 사라져 다른 툴에서 같은 논의를 반복하게 된다.

→ 결정·제약·식별자·할 일은 **원문 그대로** 남기고, 서사와 탐색 과정만 버린다.

## 설치와 사용

Python 3.11 이상과 pipx, 그리고 실행 중인 허브가 필요하다. 허브 배포는 [NAS 배포 런북](docs/nas_deploy_runbook.md)을 따른다.

```sh
pipx install git+https://github.com/Hyeseong-Myeong/hyeseongkit.git
```

`~/.hyeseongkit/config.env`에 `HK_HUB_URL`, `HK_API_TOKEN`, `HK_DEVICE_ID`를 설정한 뒤 실행한다.

```sh
hk doctor                  # 연결·설정·인증 진단
hk setup                   # Claude Code 명령·훅·MCP 등록 (기기당 1회)
cd <프로젝트> && hk init   # 프로젝트 등록
```

저장할 내용은 마크다운으로 쓴다. `할 일`과 `알아야 할 것`은 필수다.

```markdown
# 로그인 오류 수정

## 할 일
- 재발급 실패 테스트 추가

## 알아야 할 것
- 쿠키가 둘 이상이면 401을 반환하기로 결정
```

```sh
hk push --file session.md  # 저장
hk resume --last           # 이 프로젝트의 최신 작업 불러오기
hk status                  # 진행 중인 작업 목록
```

## 구조

```
각 기기의 CLI / MCP / 슬래시 커맨드
        │  HTTP (사설망)
        ▼
   NAS 허브 ──▶ CouchDB (SSOT, append-only 이벤트 로그)
                    │
                    └─▶ 마크다운 렌더 ──▶ 세션 전용 Obsidian 볼트 (열람 전용)
```

- **SSOT는 DB 하나**다. 볼트는 사람이 읽기 위한 파생 뷰이며 되돌아 흐르지 않는다
- 모든 저장은 **append-only** — 요약이 원문을 덮어쓸 수 없는 구조
- 저장 전 **시크릿 마스킹은 fail-closed** — 실패하면 전송하지 않는다
- 세션 본문은 **저장 시 암호화**된다. 열람용 마크다운은 허브가 복호화해 내보내므로 Obsidian에서는 평소대로 읽힌다

## 데이터 흐름

**쓰기는 즉시 전송된다.** 모아 뒀다 보내지 않는다 — `hk push` 한 번이 HTTP 요청 한 번이다.

```
hk push  ·  hk_push (MCP)  ·  /hk:push
   │
   ├─ ① 본문 확보 → ② 마스킹 (클라이언트, fail-closed)
   │                       ↓ 실패하면 여기서 멈춘다. 전송도 적재도 없다
   └─ ③ POST (Tailscale, 평문 — 사설망 전제)
              │
              ▼  허브
         ④ 본문 암호화 → CouchDB hyeseongkit_sessions
              │            evt:<thread>:<ts>:<device>:<type>  (append-only)
              │            본문은 enc 필드. thread·ts·device·type은 인덱싱용 평문
              ├─ ⑤ view:<thread> 재생성 (조회용 파생 문서, 역시 암호화)
              └─ ⑥ 마크다운 렌더 → /vault-out → livesync-bridge → 볼트
```

**읽기는 허브가 조립해 돌려준다.**

```
SessionStart 훅 → hk resume → GET /v1/session/resume
   → 허브가 복호화 → 토큰 예산(기본 2000) 안에서 packet 조립 → 대화에 주입
```

### 오프라인 큐 — 배치가 아니라 실패 보관함

허브에 **닿지 못한 쓰기**만 로컬에 남겨 두는 장치다. 정상 상황에서는 파일이 생기지 않는다.

| | |
|---|---|
| 대상 | 쓰기만 — `push` · `decide` · `close` · `checkpoint` |
| 적재 조건 | 연결 오류 · 타임아웃 · 5xx |
| **적재 안 함** | **4xx** — 재시도해도 실패한다. 넣으면 큐가 영영 막힌다 |
| 조회 | `resume` · `status` · `search`는 대상 아님 (재시도가 무의미) |
| 위치 | `~/.hyeseongkit/queue/<UTC-ts>-<4hex>.json` — **마스킹을 마친** 요청 바디 |
| 비우기 | 다음 `hk` 명령 시작 시, 또는 MCP 브리지의 쓰기·`hk_status` |
| 재시도 | 최대 8회. 간격은 1분에서 시작해 24시간까지 늘어난다 |
| 8회 실패 | `queue/failed/`로 이동 |

훅(`--hook`)은 예산이 3초라 flush를 건너뛰고 자기 요청만 넣고 끝낸다. 큐 파일은
**마스킹은 됐지만 암호화되지 않은** 평문 JSON이다 — 저장 시 암호화는 허브 쪽 장치이고,
로컬 큐는 그 대상이 아니다.

## 문서

| 문서 | 내용 |
|---|---|
| [기획서](docs/session_persistence_design.md) | 왜 만드는가, 무엇을 만드는가, 어떤 선택을 왜 했는가, 결정·위험 이력 |
| [설계서](docs/session_persistence_impl_spec.md) | API·MCP·DB 스키마·인증·마스킹·렌더러·배포·CI/CD |
| [NAS 배포 런북](docs/nas_deploy_runbook.md) | 배포 트리거(Jenkins) 설치부터 검증까지의 실행 절차 |

## 설계 원칙

- **필요한 기능만 만든다** — 범용 프레임워크를 목표하지 않는다. 실제로 겪은 불편만 구현한다
- **벤더 의존성 최소화** — 툴별 차이는 어댑터로 격리한다
- **하나의 코어, 세 개의 표면** — CLI / MCP / HTTP가 같은 로직을 호출한다
- **오프라인 열화 동작** — 허브가 죽어도 작업을 막지 않는다

## 기여

개인 용도로 만드는 도구라 **외부 PR은 받지 않습니다.** 다만 설계에 대한 의견이나 오류 지적은 Issue로 환영합니다.

## 라이선스

미정 — 별도 라이선스 파일이 추가되기 전까지 모든 권리는 저작자에게 있습니다.
