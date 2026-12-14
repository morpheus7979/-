# -
코인투자를 잘 할수 있는 환경조성

## Coin Journal (Windows)

원화 매매일지, 포지션 계산기, OKX Read 전용 잔고·포지션 조회를 한 화면에서 쓰는 로컬 앱입니다.

| 파일 | 용도 |
| --- | --- |
| `downloads/Coin-Journal-Windows-Portable-x64-v3.zip` | **최신판.** Node.js 런타임 포함, 설치 없이 `START.cmd` 실행 |
| `downloads/Coin-Journal-Desktop-Shortcut.zip` | 바탕화면 아이콘 설치기. 풀고 `CREATE-DESKTOP-SHORTCUT.cmd` 실행 후 `START.cmd` 선택 |
| `downloads/Coin-Journal-Windows-Portable-x64-v2.zip` | 이전판 (v3로 교체 권장) |
| `downloads/Coin-Journal-Windows-Portable-x64.zip` | 초기 휴대판 (START.cmd·진단 도구 없음) |
| `downloads/Coin-Journal-Windows.zip` | 초기 소스판 (Node.js 24.5 이상 별도 설치 필요) |

v3 변경 사항 (2026-12-14)
- OKX 오류 코드 50012를 '계정 상태 오류'로 바르게 안내하고, 50013(시스템 혼잡) 안내를 추가했습니다.
- 앱 화면과 README의 OKX 연결 방법이 클라우드 서버용 문구로 남아 있던 것을 `SETUP-OKX.cmd` 기준으로 고쳤습니다.
- README의 없는 파일(`scripts/build-windows.mjs`) 언급과 바로가기 안내를 바로잡았습니다.

기존 기록은 브라우저 localStorage에 있으므로, 같은 주소(`http://127.0.0.1:3000`)로 열면 v3에서도 그대로 보입니다. 저장된 OKX 키(`%LOCALAPPDATA%\CoinJournal`)도 그대로 씁니다.
