# AI 보안 학습 포트폴리오

> 6개월(2026-11-23 ~ 2027-05 하순) 동안 주 15시간씩 AI 보안을 혼자 공부하며 배운 내용을 남기는 기록입니다.

## 이 저장소는

- **두 축으로 공부합니다.** AI를 지키기(프롬프트 인젝션, LLM 앱 취약점) + AI로 지키기(AI 도구로 보안 업무 돕기)
- **배운 내용을 기록합니다.** 직접 풀어 본 실습과 공부한 내용을 Claude Code와 함께 정리해 쌓습니다. 공부의 중심은 함께 쓰고 있는 대중용 AI 보안 책입니다.
- **기준은 OWASP Top 10 for LLM Applications (2025판)** 입니다.

## 폴더 안내

| 폴더 | 들어가는 것 |
|---|---|
| [weekly-log/](weekly-log/) | 주간 실습 기록과 회고 (매주 일요일) |
| [writeups/](writeups/) | 실습 사이트별 풀이 (PortSwigger, TryHackMe, Lakera) |
| [reports/](reports/) | AI 보안 점검 보고서 |
| [notes/](notes/) | 개념 정리 노트 |

## 진행 현황

| 달 | 주제 | 대표 결과물 |
|---|---|---|
| 1달차 | AI 보안 큰 그림, 프롬프트 인젝션 첫 실습 | 1주차 기록, 첫 write-up |
| 2달차 | 웹사이트는 어떻게 뚫리는가 (OWASP 웹 위험 10가지 중 5가지) | PortSwigger 실습 기록 10개 (진행 예정) |
| 3달차 | | |
| 4달차 | 에이전트·MCP 보안, promptfoo·garak 실습 | |
| 5달차 | | |
| 6달차 | | |

## 공개 원칙

1. 정답 플래그, 비밀번호, 최종 페이로드는 그대로 적지 않고 일부를 가립니다.
2. 무엇을 시도했고 왜 실패·성공했는지, 막으려면 무엇이 필요한지에 집중합니다.
3. 자격증·시험 문제, 진행 중인 대회 문제는 공개하지 않습니다.
4. 허락받은 실습 환경에서만 시험하며, 실제 서비스를 허락 없이 시험하지 않습니다.
5. API 키, 개인정보, 회사 정보는 이 저장소에 올리지 않습니다.

## 쓰는 실습 환경

- [PortSwigger Web Security Academy](https://portswigger.net/web-security) — Burp Suite Community
- [TryHackMe](https://tryhackme.com/)
- [Lakera Gandalf / Agent Breaker](https://gandalf.lakera.ai/)
