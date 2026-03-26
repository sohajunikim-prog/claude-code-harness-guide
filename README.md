# Claude Code Harness Engineering Guide

Claude Code를 10배 더 똑똑하게 쓰는 법 - 초보자를 위한 완벽 가이드

## Live Demo

**[>> 슬라이드 보기](https://sohajunikim-prog.github.io/claude-code-harness-guide/)**

키보드 좌/우 화살표 또는 하단 버튼으로 슬라이드를 넘길 수 있습니다.

## 내용

14장 슬라이드로 구성된 하네스 엔지니어링 가이드:

| # | 주제 | 난이도 |
|---|------|--------|
| 1-2 | 하네스 엔지니어링이란? | - |
| 3 | 8가지 구성 요소 총정리 | - |
| 4 | CLAUDE.md - 프로젝트 매뉴얼 | 초급 |
| 5 | Memory - 장기 기억 시스템 | 초급 |
| 6 | Settings - 권한 관리 (allow/deny) | 초급 |
| 7 | Skills - 슬래시 명령어 | 중급 |
| 8 | Agents - 전문가 분신 | 중급 |
| 9 | Hooks - 자동 감시 | 고급 |
| 10 | Rules - 조건부 규칙 | 고급 |
| 11 | 실제 적용 점수 (78 -> 89) | - |
| 12 | 초보자 꿀팁 7가지 | - |
| 13-14 | 오늘 당장 시작하기 | - |

## 기반 사례

트립스토어(Tripstore) 마케팅팀의 실제 Claude Code 운영 환경을 기반으로 합니다.

- 5개 커스텀 에이전트 (Opus/Sonnet 모델 분리)
- 6개 커스텀 스킬 (context:fork, allowed-tools)
- 4개 Hooks (Notification, 보호파일 차단, 위험명령 차단, dual-update)
- 3개 Rules (Python, Notion, 데이터 분석)
- 35개 Memory 파일
- 883개 테스트
- 8개 MCP 서버 (Sheets, Notion, Amplitude, Slack, Gmail, Calendar, Figma)

## License

MIT
