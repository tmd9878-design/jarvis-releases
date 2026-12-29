# JARVIS 데스크톱 하이브리드 — 배포 릴리스

**제작자-김승환** · 0원 무료 · Windows 데스크톱 음성 AI 비서

이 저장소는 JARVIS 데스크톱 하이브리드의 **배포용 공식 릴리스**입니다.
설치 파일(`JARVIS_dist_vX.Y.Z.zip`)과 자동 업데이트 정보(`latest.json`)만 올라갑니다.

## 최신 버전: v1.5.10

### 설치 방법
1. 오른쪽 **Releases**에서 최신 `v1.5.10`을 엽니다.
2. `JARVIS_dist_v1.5.10.zip`을 내려받아 압축을 풉니다.
3. 압축을 푼 폴더 안의 `원클릭_통합설치.bat`을 실행합니다.
4. 화면에 나오는 안내를 그대로 따라가면 설치가 끝납니다.
   - `uv`, `Node.js`, `claude.cmd` 등 실행에 필요한 도구는 설치 과정에서 자동으로 준비됩니다.
   - 자세한 사용법은 폴더 안 `사용설명서.html`에 있습니다.

> 압축을 풀 때 경로에 한글이 섞이지 않은 곳(예: `C:\JARVIS`)을 권장합니다.

### 자동 업데이트
- 프로그램을 실행하면 새 버전이 있을 때 알림 배너가 나타납니다.
- 새 버전이 있으면 음성과 화면으로 **"새로운 버전이 나왔습니다 업데이트 하시겠습니까?"** 라고 묻습니다.
  - `업데이트 시작` · `진행해줘` · `해줘` · `응` · `업데이트` · `시작` 같은 긍정 답변일 때만 업데이트를 진행합니다.
  - `아니` · `하지마` · `나중에` 같은 거부 답변, 무응답, 인식 불가, 긴급 정지(`Ctrl+Shift+X`) 시에는 절대 실행하지 않습니다.
  - 화면의 `[업데이트 시작]` / `[나중에]` 버튼으로도 선택할 수 있습니다.
- `[다운로드]`를 누르면 내려받은 뒤 SHA-256 · ZIP 무결성을 검사하고,
  `[업데이트 적용·재시작]`을 누르면 프로그램이 스스로 업데이트됩니다.
- 업데이트해도 `data` · `outputs` · `logs` · 설정 · 기억 · 음성 파일은 그대로 보존됩니다.
- 업데이트 확인은 이 저장소의 공개된 `latest.json`만 읽으며, 로그인 없이 동작합니다.

### v1.5.10 변경 사항
- 무료 AI 5단 자동 폴백 — FreeLLMAPI(로컬 127.0.0.1:31415) → NVIDIA NIM → Groq → Google Gemini → OpenRouter(:free 전용 · 유료 차단) → Cloudflare Workers AI 순서로 자동 폴백 · 제공자별 독립 30초 쿨다운 · 키가 없는 제공자는 0ms 즉시 스킵 · Cloudflare 는 API 토큰+계정 ID 모두 필요(계정 ID가 비면 0회 호출 후 안내)
- 살아 있는 모델로 갱신 — NVIDIA `z-ai/glm-5.3-flash` → `qwen/qwen4-35b-a3b` → `nvidia/nemotron-3.5-lightning-30b-a3b` · Groq `/models` 동적 발견 + 안전 폴백 3종(`openai/gpt-oss-120b` · `qwen/qwen3.8-27b` · `openai/gpt-oss-20b`) · Gemini `gemini-flash-lite-latest` → `gemini-flash-latest` · OpenRouter `:free` 모델만 최대 3개 · Cloudflare `@cf/meta/llama-3.3-70b-instruct-fp8-fast` → `@cf/qwen/qwen2.5-coder-32b-instruct` (죽은 404 모델 제외 · 옛 기본 체인 자동 이관)
- 정직한 한도/실패 안내 — "지금 무료 AI 한도(429)에 걸렸어요 (FreeLLMAPI · NVIDIA NIM). 잠시 뒤 다시 말 걸어 주세요~" 처럼 실제로 실패한 제공자 이름을 표시 · 백업 키가 하나도 없으면 "설정 → 무료 AI 백업 키를 넣으면 끊김이 훨씬 줄어요." 안내 · 모든 외부 요청에 브라우저형 User-Agent 고정(Groq Cloudflare Error 1010 해결)
- 설정 창 '🛰 무료 AI 백업 키 (자동 5단 폴백)' 카드 — NVIDIA · Groq · Google Gemini · OpenRouter · Cloudflare(토큰 + Account ID) 마스킹 입력 · `[연결 확인]`(ok/401/404/429/timeout/missing_account_id + 동작 모델명) · 무료 발급 링크 버튼 · reasoning_content 는 content 가 빈 경우만 결론 한 줄 안전 추출
- v1.5.9 수리 전부 유지

### 파일 안내
| 파일 | 설명 |
|---|---|
| `JARVIS_dist_v1.5.10.zip` | 배포용 설치 파일 (압축 해제 후 원클릭 설치) |
| `latest.json` | 자동 업데이트가 읽는 최신 버전 정보 (버전 · 파일명 · SHA-256 · 크기) |

---
제작자-김승환
