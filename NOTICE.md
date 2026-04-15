# NOTICE — 출처 및 저작권 고지

## 원본 저작물 (Upstream)

본 프로젝트는 아래 원본의 **아키텍처와 워크플로우 설계**를 참고하여 한국 금융 시스템에
맞게 전면 재설계한 파생 저작물입니다.

- **원본명**: canadian-finance-planner-skill
- **원저작자**: Chris Patten ([@cjpatten](https://github.com/cjpatten))
- **원본 저장소**: https://github.com/cjpatten/canadian-finance-planner-skill
- **원본 라이선스**: MIT License (Copyright © 2026 Chris Patten)

원본의 MIT 라이선스 조건에 따라 이 프로젝트에도 동일한 MIT 라이선스가 적용되며,
원저작권 고지는 `LICENSE` 파일에 보존되어 있습니다.

## 한국판 개작 범위

본 한국판은 단순 번역이 아니라, 한국 금융 제도에 맞춰 **내용을 전면 재작성**했습니다.

| 캐나다 원본 요소 | 한국판 교체 |
|------------------|-------------|
| RRSP, TFSA, RESP, FHSA | 연금저축, IRP, ISA, 청약저축, 청년도약계좌 |
| CPP, OAS, GIS | 국민연금, 기초연금 |
| CRA (Canada Revenue Agency) | 국세청(NTS) / 홈택스 |
| T4, T1, NOA | 원천징수영수증, 종합소득세 신고, 연말정산 |
| 주별 세율 (Provincial tax) | 지방소득세, 지역별 부동산 규제 |
| Mortgage (OSFI Stress Test) | 주택담보대출, DSR/LTV, 스트레스 DSR 3단계 |
| Consumer Proposal, Bankruptcy | 개인회생, 신용회복위원회 워크아웃, 파산 |
| Credit Score (Equifax/TransUnion) | 신용점수 (KCB·NICE) |
| CMHC | HUG, 주택도시기금 |

**유지한 것**: 전체 대화 흐름, 7단계 인터뷰 구조, 파일 저장 방식
(`1-내-프로필.md`, `2-내-가계부.md`, `3-내-재무계획.md`, `4-내-대시보드.html`),
Chart.js 기반 단일 파일 HTML 대시보드 아이디어, 지속적 코칭 패턴, 위기 대응 프로토콜.

**전면 재작성한 것**: 모든 금융 규정, 세율표, 공제 한도, 정부 지원 프로그램,
인터뷰 질문 항목, 참조 문서 12종.

## 라이선스 요약

- **MIT License** — 상업·비상업적 사용, 수정, 재배포, 재라이선싱 모두 허용
- 조건: 저작권 고지(`LICENSE`) 및 면책 조항 유지
- 원저작자 Chris Patten과 한국판 개작자의 저작권이 공존합니다

## 면책 (Disclaimer)

본 스킬은 **교육 목적**입니다. 실제 재무 결정 (주택 구매, 은퇴, 사업 시작, 상속,
세무 신고 등) 전에는 반드시 **AFPK·CFP 자격을 가진 독립 재무설계사, 세무사,
법무사, 공인중개사**의 상담을 받으세요.

본 스킬에서 제공하는 수치(세율, 공제 한도, 4대보험 요율, DSR 규정 등)는 매년
개정되므로, 사용 전 반드시 공식 사이트(국세청, 금융감독원, 국민연금공단 등)에서
**최신 값을 검증**해야 합니다.
