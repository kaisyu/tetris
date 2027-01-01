# 클래식 테트리스 (Classic Tetris 1989) PWA

고전 배경음악(Korobeiniki)과 효과음이 내장된 레트로 아케이드 스타일의 테트리스 Progressive Web App(PWA)입니다.

- **플레이 (GitHub Pages)**: https://kaisyu.com/tetris/

## 주요 기능

- **레트로 아케이드 UI**: CRT 스캔라인 효과와 고스트 블록, 홀드(Hold), 다음 블록 미리보기 지원
- **사운드**: Web Audio API 기반 다성부 아케이드 신스(듀얼 스퀘어 리드, 3화음 코드 패드, 서브 베이스, 드럼 퍼커션)로 연주되는 클래식 테트리스 7곡(Korobeiniki, Bradinsky, Kalinka, Troika, Katyusha, 별사탕 요정의 춤, 카르멘 투우사의 노래 — 곡 종료 시 랜덤 전환) 및 효과음(ON/OFF 토글)
- **모바일 및 데스크톱 지원**: 키보드 조작과 터치 아케이드 버튼 모두 지원
- **PWA 오프라인 지원**: `manifest.json`과 Service Worker(`sw.js`)를 통한 앱 설치 및 오프라인 캐싱
- **다국어 지원 (한국어 / English)**: 브라우저·시스템 언어 설정에 따라 자동 선택되며 헤더 버튼으로 수동 전환 가능
- **최고 점수 저장**: `localStorage`를 이용해 최고 기록, 오디오 설정, 언어 설정 저장

## 조작법

| 키보드 | 동작 |
| --- | --- |
| `←` `→` | 좌우 이동 |
| `↑` / `X` | 시계 방향 회전 |
| `Z` / `Ctrl` | 반시계 방향 회전 |
| `↓` | 소프트 드롭 |
| `Space` | 하드 드롭 |
| `C` / `Shift` | 블록 홀드 |
| `M` | 다음 배경음악(BGM) 전환 |
| `P` / `Esc` | 일시정지 / 재개 |

## 파일 구성

- `index.html` — 게임 로직, UI, 사운드 엔진 및 PWA 등록 스크립트
- `manifest.json` — 웹 앱 매니페스트 및 SVG 앱 아이콘 정의
- `sw.js` — 오프라인 캐싱을 위한 Service Worker
- `.nojekyll` — GitHub Pages 정적 파일 서빙 설정

## 라이선스

[MIT License](LICENSE)
