# JARVIS 데스크톱 하이브리드 — 배포 릴리스

**제작자-김승환** · 0원 무료 · Windows 데스크톱 음성 AI 비서

이 저장소는 JARVIS 데스크톱 하이브리드의 **배포용 공식 릴리스**입니다.
설치 파일(`JARVIS_dist_vX.Y.Z.zip`)과 자동 업데이트 정보(`latest.json`)만 올라갑니다.

## 최신 버전: v1.5.7

### 설치 방법
1. 오른쪽 **Releases**에서 최신 `v1.5.7`를 엽니다.
2. `JARVIS_dist_v1.5.7.zip`을 내려받아 압축을 풉니다.
3. 압축을 푼 폴더 안의 `원클릭_통합설치.bat`을 실행합니다.
4. 화면에 나오는 안내를 그대로 따라가면 설치가 끝납니다.
   - `uv`, `Node.js`, `claude.cmd` 등 실행에 필요한 도구는 설치 과정에서 자동으로 준비됩니다.
   - 자세한 사용법은 폴더 안 `사용설명서.html`에 있습니다.

> 압축을 풀 때 경로에 한글이 섞이지 않은 곳(예: `C:\JARVIS`)을 권장합니다.

### 자동 업데이트
- 프로그램을 실행하면 새 버전이 있을 때 알림 배너가 나타납니다.
- `[다운로드]`를 누르면 내려받은 뒤 SHA-256 · ZIP 무결성을 검사하고,
  `[업데이트 적용·재시작]`을 누르면 프로그램이 스스로 업데이트됩니다.
- 업데이트해도 `data` · `outputs` · `logs` · 설정 · 기억 · 음성 파일은 그대로 보존됩니다.
- 업데이트 확인은 이 저장소의 공개된 `latest.json`만 읽으며, 로그인 없이 동작합니다.

### v1.5.7 변경 사항
- 보안 강화 — 상태 API 루프백 Host 검사: StateServer GET `/state` · `/pinned-apps` · `/notifications`에도 루프백 Host 검사 추가, 비루프백 Host(외부 도메인 DNS 리바인딩 등) 요청은 `403 forbidden` + CORS 헤더 미노출, 정상 `127.0.0.1` · `localhost`는 그대로 200 동작
- 설치 완료 화면 개선: `setup_all_in_one.ps1` 성공 시 3초 카운트다운 후 안내 창 자동 닫기(실패·오류 종료코드일 때만 Enter 대기, `-NoPause` 호환)
- `winget Python 3.11` 자동 설치에 `try/catch` + `ErrorActionPreference=Continue` 보강(외부 명령 stderr로 전체 설치 중단 방지)
- 보조 `.bat` 3종(`MCP_연동설치.bat` · `tools/install_voice.bat` · `tools/Obscura_원클릭설치.bat`) 성공 시 자동 종료, 실패 시에만 대기
- WebView 설정 창 맨 아랫줄 고정 푸터 추가: `제작자-김승환 · JARVIS 데스크톱 하이브리드 v1.5.7`(6개 탭 공통 · 상태 API meta 동적)
- 긴급 정지 안내 문구를 구 단축키 `F12` → `Ctrl+Shift+X`로 통일
- `test_dist_smoke.py`: 같은 실행이 만든 `__pycache__`로 자가 실패하던 문제 수정(배포 ZIP 오염은 계속 검출)

### 파일 안내
| 파일 | 설명 |
|---|---|
| `JARVIS_dist_v1.5.7.zip` | 배포용 설치 파일 (압축 해제 후 원클릭 설치) |
| `latest.json` | 자동 업데이트가 읽는 최신 버전 정보 (버전 · 파일명 · SHA-256 · 크기) |

---
제작자-김승환
