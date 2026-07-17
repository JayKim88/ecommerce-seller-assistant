# 이커머스 셀러 운영 AI 어시스턴트

비기술적 이커머스 셀러(스마트스토어/쿠팡 등)를 위한 AI 어시스턴트. 매출·재고·정산을 자연어로 물어보면 답하고, CS 답글·재입고 요청 같은 반복 업무는 초안을 만들어 승인만 받으면 처리한다.

**상태**: 기획 단계. Phase 1(구현) 착수 전 문서 정합성 검증까지 완료.

## 시작점

전체를 처음 본다면 **[docs/prd.md](docs/prd.md)**부터 읽는다 — 문제 정의, 솔루션, 시장 검증, 비즈니스 모델, 리스크, 로드맵을 다룬다.

## 문서 목록

| 문서 | 내용 |
|---|---|
| [docs/prd.md](docs/prd.md) | 기획서 — 이 프로젝트의 본체 문서 |
| [docs/persona_research.md](docs/persona_research.md) | 타겟 페르소나 페인포인트 리서치 (인터뷰 대체) |
| [docs/technical_design.md](docs/technical_design.md) | 기술 설계 — DB 스키마, API 명세, 아키텍처 |
| [docs/test_strategy.md](docs/test_strategy.md) | 테스트 전략 |
| [docs/fixture_data_plan.md](docs/fixture_data_plan.md) | 시뮬레이션 데이터 생성 계획 |
| [docs/decisions.md](docs/decisions.md) | 의사결정 기록 (ADR) |
| [docs/checklist.md](docs/checklist.md) | 요구사항 추적 체크리스트 |
| [docs/policies/](docs/policies/) | RAG 검색 원천 문서 샘플(환불/교환 정책, CS 매뉴얼) |
| [semantic/metrics.yaml](semantic/metrics.yaml) | Q&A 검증기 허용목록(allowlist) 정의 |

## 다음 단계

`docs/checklist.md`의 Phase 1(DB 스키마 적용, fixture 데이터 생성, RAG 파이프라인 구현)부터 진행.
