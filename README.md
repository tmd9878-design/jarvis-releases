# JARVIS 데스크톱 하이브리드 — 공식 릴리스

**제작자-김승환** · 0원 무료 · Windows 데스크톱 음성 AI 비서

이 저장소는 JARVIS 데스크톱 하이브리드의 **공식 릴리스**입니다.
v2.0부터 개인용/배포용 구분 없이 **단일 통합본 하나**로 배포합니다.
설치 파일(`JARVIS_unified_vX.Y.zip`)과 자동 업데이트 정보(`latest.json`)만 올라갑니다.

## 최신 버전: v2.1.16 (Firecrawl 무료·로컬 전환 · Browser-Use 선택 MCP)

> ※ **v2.1.1 이상 → v2.1.16 자동 업데이트 정상**: 앱의 자동 업데이트(감지 → 다운로드 → SHA-256 검증 → 스테이징 → 적용 → 실패 시 롤백)로 v2.1.16까지 끝까지 진행됩니다.
> **v1.5.x(개인용·배포용)** 는 이 릴리스의 **`bridge`** 매니페스트로 **단일 통합본**으로 1회 이사합니다(`data/` · 설정 · 기억 · 음성 무손실 보존 · 원본 유지 · `data/migration_v2.json` 1회 기록).

### 설치 방법
1. 오른쪽 **Releases**에서 최신 `v2.1.16`을 엽니다.
2. `JARVIS_unified_v2.1.16.zip`을 내려받아 압축을 풉니다.
3. 압축을 푼 폴더 안의 `원클릭_통합설치.bat`을 실행합니다.
4. 화면에 나오는 안내를 그대로 따라가면 설치가 끝납니다.
   - `uv`, `Node.js`, `claude.cmd` 등 실행에 필요한 도구는 설치 과정에서 자동으로 준비됩니다.
   - 선택 API 키는 `Enter`로 건너뛸 수 있고, 꼭 필요한 키의 개수를 먼저 안내합니다.
   - 자세한 사용법은 폴더 안 `사용설명서.html`에 있습니다.

> 압축을 풀 때 경로에 한글이 섞이지 않은 곳(예: `C:\JARVIS`)을 권장합니다.

### 예전 버전(v1.5.x · v2.1.1)에서 오시는 분들
- **v2.1.1 이상 통합본**은 앱의 자동 업데이트로 v2.1.16까지 정상 적용됩니다(감지 → 다운로드 → SHA-256 검증 → 스테이징 → 적용 → 롤백).
- **v1.5.x(개인용·배포용)** 에서 업데이트하면 단일 통합본으로 **한 번만** 이사합니다.
  기존 설치 폴더의 `data` · `pc_index.db` · `learned_commands.json` · DPAPI 금고 · 설정 · 고정 음원을 **무손실로 복사**합니다(원본 유지 · `data/migration_v2.json` 1회 기록).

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

### v2.1.16 변경 사항
- **🔥 Firecrawl 무료·로컬 전환** — Firecrawl 을 유료 전용 키에서 **무료 한도 키**(`FREE_QUOTA_SEARCH_KEYS = exa·tavily·firecrawl` · 월 1,000크레딧 무료)로 이동했습니다. 설정 카드 태그는 `Firecrawl (선택 · 월 1,000크레딧 무료 / 키 없음·로컬 지원)`, 배지는 `Firecrawl (선택 · 월 1,000크레딧 무료)`입니다. 키가 없어도 ① **로컬 무료 서버**(`FIRECRAWL_API_URL` 우선 · 없으면 `127.0.0.1:3002` 자동 감지) ② **원격 키 없는 무료 MCP**(`https://mcp.firecrawl.dev/v2/mcp` · scrape/search/parse · 요청 제한 있음 · `JARVIS_FIRECRAWL_MCP_FREE=1` opt-in)로 검색하고, `FIRECRAWL_API_KEY` 가 있으면 공식 `https://api.firecrawl.dev/v2/search` 로 검색합니다
- **🔑 설정창 Firecrawl API Key 입력·삭제·무료 발급 버튼** — 키는 `data/config.json` 과 `~/.aigroup_search.env` 에 공유 저장(•••• 마스킹) · `app/core/key_auto_link.py` 가 `~/.aigroup_free.env` 의 `FIRECRAWL_API_KEY`(`fc-` 접두사)도 자동 인식
- **🤖 Browser-Use MCP 선택 연동** — `install_claude_plugins.py` 에 `browser-use` 를 `optional=True` · `default_install=False` · `requires=('uvx',)` 로 등록 · 공식 명령 `claude mcp add --scope user browser-use -- uvx --from browser-use==1.0.12 browser-use --cli-mcp` · `uv/uvx` 없는 PC 는 자동 건너뜀 · 클라우드 유료 키(`BROWSER_USE_API_KEY`) 불필요 · 로컬 Chrome 연결(`chrome://inspect/#remote-debugging`) 안내만 표시 · 플러그인 29종(기본 22 + 선택/제외 7) · 배선 감사 등록 46 · 배선 46 · 미배선 0
- **🧷 무변경 보존** — HUD · 미니 구체 · 디자인 · 유튜브 뮤직 · 목소리 4번 · 듀얼 모니터 · 속도/AGC 수리는 v2.1.15 대비 버전 문자열 외 무변경
- **버전 2.1.16 통일** — `edition.json` · `jarvis_config.py` · `app/config.py` · `hud_data.py` · `hud_overlay.py` · `hud_web/*` · `settings_web/*` · README · 사용설명서 · 설치기(UTF-8 BOM + CRLF + PowerShell 파서 0 error)
- **검증** — 소스·ZIP 압축 해제본 unittest 1,286개 OK(skipped 14) · pyflakes F821 0 · PowerShell 파서 0 error(4/4) · Playwright Chromium 캡처 2종 · v2.1.15 자동 업데이터 스테이징 E2E PASS · ZIP testzip() None · 217개 엔트리
- **Windows 11 실기기 확인 필요** — 실제 Windows WebView2 렌더링 · MCP 실등록(uv/uvx 설치 환경) · Firecrawl 라이브 통신 · PowerShell 설치기 실기 실행

### 파일 안내
| 파일 | 설명 |
|---|---|
| `JARVIS_unified_v2.1.16.zip` | v2.1.16 단일 통합본 설치 파일 (압축 해제 후 원클릭 설치) |
| `latest.json` | 자동 업데이트가 읽는 최신 버전 정보 (버전 · 파일명 · SHA-256 · 크기) |

---
제작자-김승환
