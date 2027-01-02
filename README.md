# JARVIS 데스크톱 하이브리드 — 공식 릴리스

**제작자-김승환** · 0원 무료 · Windows 데스크톱 음성 AI 비서

이 저장소는 JARVIS 데스크톱 하이브리드의 **공식 릴리스**입니다.
v2.0부터 개인용/배포용 구분 없이 **단일 통합본 하나**로 배포합니다.
설치 파일(`JARVIS_unified_vX.Y.zip`)과 자동 업데이트 정보(`latest.json`)만 올라갑니다.

## 최신 버전: v2.1.19 (미니 뮤직 바 4버튼 A안 · 유튜브 뮤직 올인원 수리)

> ※ **v2.1.1 이상 → v2.1.19 자동 업데이트 정상**: 앱의 자동 업데이트(감지 → 다운로드 → SHA-256 검증 → 스테이징 → 적용 → 실패 시 롤백)로 v2.1.19까지 끝까지 진행됩니다.
> **v1.5.x(개인용·배포용)** 는 이 릴리스의 **`bridge`** 매니페스트로 **단일 통합본**으로 1회 이사합니다(`data/` · 설정 · 기억 · 음성 무손실 보존 · 원본 유지 · `data/migration_v2.json` 1회 기록).

### 설치 방법
1. 오른쪽 **Releases**에서 최신 `v2.1.19`을 엽니다.
2. `JARVIS_unified_v2.1.19.zip`을 내려받아 압축을 풉니다.
3. 압축을 푼 폴더 안의 `원클릭_통합설치.bat`을 실행합니다.
4. 화면에 나오는 안내를 그대로 따라가면 설치가 끝납니다.
   - `uv`, `Node.js`, `claude.cmd` 등 실행에 필요한 도구는 설치 과정에서 자동으로 준비됩니다.
   - 선택 API 키는 `Enter`로 건너뛸 수 있고, 꼭 필요한 키의 개수를 먼저 안내합니다.
   - 자세한 사용법은 폴더 안 `사용설명서.html`에 있습니다.

> 압축을 풀 때 경로에 한글이 섞이지 않은 곳(예: `C:\JARVIS`)을 권장합니다.

### 예전 버전(v1.5.x · v2.1.1)에서 오시는 분들
- **v2.1.1 이상 통합본**은 앱의 자동 업데이트로 v2.1.19까지 정상 적용됩니다(감지 → 다운로드 → SHA-256 검증 → 스테이징 → 적용 → 롤백).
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

### v2.1.19 변경 사항
- **🎵 미니 뮤직 바 2번째 줄 4버튼(A안 · 236×32)** — 기존 1줄(236×42) 바로 아래 4px 간격으로 **음소거** · **볼륨 슬라이더**(드래그·클릭 0~100% 즉시 반영 · 이동 중 250ms 디바운스 `set_volume{live:true}` · 놓을 때 확정 `set_volume{final:true}` · 폴링 덮어쓰기 방지 2.5초 홀드) · **현재 % 표시** · **반복**(`NONE`/`ALL`/`ONE` · `ONE`은 `1` 배지) · **셔플**(`ON`/`OFF`)을 추가했습니다. 클릭·드래그 영역은 `bar`+`ctl` 합집합(**78px**, `SetWindowRgn`)으로 반영하고 미니 구체(`108×108`) 디자인은 1px도 변경하지 않았습니다(렌더 코드 바이트 동일)
- **🔗 Pear Desktop 제어 실제 연결** — HUD 동작 라우트 `set_volume` · `toggle_mute` · `repeat_cycle` · `shuffle_toggle` 을 `PearClient` 에 연결하고 `_ytmusic_loop` 가 2.5초마다 볼륨·음소거·반복·셔플을 조용히 폴링해 `now_playing` 에 저장합니다(응답 변형 파싱 · 실패 시 기존 값 유지 · 오프라인 4초 백오프 유지)
- **📋 브라우저 헤더 자동 파싱** — `normalize_browser_headers_raw()` 로 `Copy as fetch` / `Copy as fetch (Node.js)` / `Copy as cURL (bash)` / DevTools 2열 복사 / `key: value` 를 모두 통째로 자동 인식하고 의사 헤더(`:authority` · `:method` · `:path` · `:scheme`) · `content-length` · `host` 를 제거한 뒤 `ytmusicapi.setup(headers_raw=...)` 에 넘깁니다
- **🇰🇷 일반 `Copy as fetch` cookie 누락 한국어 안내** — `cookie` 또는 `x-goog-authuser` 가 빠지면 쉬운 한국어로 `browse` 우클릭 → Copy → `Copy as fetch (Node.js)` 또는 `Copy as cURL (bash)` 로 다시 복사하라고 안내하고 영어 `YTMusicUserError` 도 한국어로 번역합니다. 쿠키·토큰 원문은 오류·응답·로그에 출력하지 않습니다
- **⬇️ ytmusicapi 원클릭 자동 설치(무료)** — 설정 → 🎵 유튜브 뮤직의 `내 재생목록` 카드에 **[ytmusicapi 자동 설치 (무료)]** 강조 버튼(미설치일 때 표시·설치되면 숨김). `settings_webview.py` 의 `ytmusic_install_package` · `ytmusic_install_status` 가 현재 실행 중인 `sys.executable -m pip install ytmusicapi` 를 백그라운드 스레드(타임아웃 120초 · Windows `CREATE_NO_WINDOW` · venv 우선, 시스템이면 `--user` → 실패 시 `--user` 없이 1회 재시도)로 실행하고 완료 후 `auth_status()` 를 즉시 다시 확인합니다. `tools/유튜브뮤직_ytmusicapi_설치.bat`(.venv→venv→시스템 python · 무BOM·CRLF·ASCII) + `setup_all_in_one.ps1` 선택 단계(best-effort · 실패해도 설치 계속 · UTF-8 BOM + CRLF + PowerShell 파서 0 error)
- **🔄 설정 → 유튜브 뮤직 탭 3초 실시간 자동 갱신** — `YT_POLL_MS=3000`, 탭이 열려 있을 때만 폴링 · 다른 탭 전환·창 닫힘 시 `clearInterval` · 입력 포커스(`INPUT/TEXTAREA/SELECT`) 중에는 틱을 건너뛰어 입력값을 덮어쓰지 않습니다. 상태 줄에 `✅ Pear Desktop 연결됨 · 현재 곡` 표시
- **🧷 무변경 보존** — 미니 구체·중앙 구체 렌더 코드(JarvisOrb IIFE · 구체 CSS · 마크업)는 v2.1.18과 바이트 동일 · 목소리 4번(`07_bright_soft`) · `"제비스"` 호출어 · 자기인식 · Firecrawl · browser-use · v2.1.18 수리 6건 그대로 · `제작자-김승환` 표기 유지
- **📌 버전 2.1.19 통일** — `edition.json` · `jarvis_config.py` · `app/config.py` · `hud_data.py` · `hud_overlay.py` · `hud_web/*` · `settings_web/*` · README · 사용설명서 · 설치기
- **검증** — 신규 `tests/test_v2119_ytmusic_allinone.py` 47건 PASS · 소스·ZIP 압축 해제본 전체 unittest 1,409건 OK(skipped 14) · py_compile OK · pyflakes F821 0 · PowerShell 파서 0 error(소스·ZIP 6/6) · .bat BOM 없음 + CRLF · v2.1.18 자동 업데이터 스테이징 E2E PASS · ZIP testzip() None · 220개 엔트리
- **⚠️ Windows 11 실기기 미검증 한계** — 실제 Windows WebView2 마우스 hit-test · `SetWindowRgn` 두 줄(78px) 클릭/슬라이더 드래그 · 실제 Pear Desktop(v3.12.1) 볼륨/음소거/반복/셔플 라이브 API 응답 · 실제 `pip install ytmusicapi` 네트워크 설치 · 실제 Google 쿠키로 `ytmusicapi.get_library_playlists()` 호출은 Linux 모의 HTTP·DOM 검증 기준이므로 실기기 1회 확인을 권장합니다

### 파일 안내
| 파일 | 설명 |
|---|---|
| `JARVIS_unified_v2.1.19.zip` | v2.1.19 단일 통합본 설치 파일 (압축 해제 후 원클릭 설치) |
| `latest.json` | 자동 업데이트가 읽는 최신 버전 정보 (버전 · 파일명 · SHA-256 · 크기 · bridge) |

---
제작자-김승환
