# GoRocket

교육용로켓 2팀 제어과 — 낙하산 사출 시스템 설계 모음. 웹사이트: https://6k2kyc.github.io/gorocket/

첫 화면(`index.html`)에서 테스트할 시스템을 고릅니다.

| 페이지 | 내용 |
|---|---|
| `mechanism.html` | 노즈콘 분리 메커니즘 3안 (A 회전 후크 래치, B 핀 풀러, C 오버센터 링크): 3D 결합 구조, 열림 애니메이션, 안별 비교 |
| `avionics/` | 에비오닉스 FC rev1.1 / PWR rev1.0: 회로도 2장, 원형 PCB 2장 3D 레이어 뷰어(실제 거버 실크), BOM(LCSC 번호), 지상국 연동 시뮬레이션 |
| `files/avionics/` | KiCad 7 프로젝트(FC·PWR), JLCPCB 주문 파일(거버·BOM·CPL·회로도·조립도), 주문·조립 README |

파일
- `assets/models/`: 메커니즘 뷰어용 경량 STL, `files/print/`: 출력용 STL (PLA 기준)
- `avionics/pcb.json`: 두 기판의 구리 층·부품·비아 데이터, `avionics/sch_*.svg`: 회로도
- `assets/vendor/`: three.js (메커니즘 0.160 모듈, 에비오닉스 0.128) — 인터넷 연결 없이도 동작

로컬에서 열기: 저장소 폴더에서 `python -m http.server` 실행 후 http://localhost:8000 접속. (HTML 파일을 더블클릭해 열면 3D 모델과 데이터를 불러오지 못합니다.)

설계 가정
- 동체 외경 104 mm / 내경 100 mm. 노즈콘 길이 286 mm, 벽 2 mm는 가정값.
- 에비오닉스 배터리는 18650 2직렬(7.4 V). E22-900T22S·WT901 풋프린트는 데이터시트 기준 추정이라 제작 전 실물 확인 필요. E22 송신 출력은 13 dBm 이하로 설정.
- 하중·여유와 배선 검사(DRC)는 자체 계산·자체 도구 결과입니다. 비행 전에 지상 사출 시험과 KiCad DRC 검토가 필요합니다.
