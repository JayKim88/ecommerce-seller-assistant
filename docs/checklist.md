# 요구사항 추적 체크리스트

> 기획서 `§5.1` 기능 번호를 `[§5.1-N]`으로 태그해서, "기획한 것과 실제로 만든 것이 일치하는지" 확인하는 용도. craft-kit(개인 개발 프레임워크)의 체크리스트 패턴을 이 프로젝트 규모에 맞게 가져옴 — 전체 DoD 게이트/커밋훅까지는 안 가져오고 추적성만 채택.

## Phase 0 — 문서 준비

- [x] `prd.md` (§1~9)
- [x] `docs/persona_research.md`
- [x] `docs/technical_design.md`
- [x] `docs/test_strategy.md`
- [x] `docs/decisions.md`
- [x] `semantic/metrics.yaml`
- [x] `docs/policies/refund_exchange_policy.md`, `docs/policies/cs_manual.md`
- [x] `docs/fixture_data_plan.md`
- [x] 이 체크리스트 (`docs/checklist.md`)

**→ Phase 0 완료. Phase 1 착수 가능 (기획서 §8 로드맵 Phase 1).**

## Phase 1 — 데이터 기반

- [ ] `technical_design.md` §2 DDL을 실제 Postgres에 적용
- [ ] `fixture_data_plan.md` 기준 데이터 생성 스크립트 작성 및 실행
- [ ] `fixture_data_plan.md` §3의 필수 엣지케이스 7개가 실제로 생성됐는지 확인
- [ ] 정책 문서(`docs/policies/*.md`) 청킹 + 임베딩 파이프라인 구현

## Phase 2~3 — 기능별 체크리스트

### [§5.1-1] 자연어 질의 (Q&A)
- [ ] `semantic/metrics.yaml` 기반 tool-calling 스키마 동적 생성
- [ ] 검증기(validator) 구현 — allowlist 밖 요청은 rejected/clarify
- [ ] 6개 metric(daily_revenue, product_sales_ranking, low_stock_products, inventory_mismatch, open_inquiries, settlement_forecast) 각각 최소 1개 질문으로 동작 확인

### [§5.1-2] RAG 정책 문서 검색
- [ ] 청킹 로직 구현 (헤딩 기반)
- [ ] 임베딩 + 벡터 유사도 검색
- [ ] 두 정책 문서(환불/CS매뉴얼) 각각에서 나올 법한 질문으로 검색 정확도 확인

### [§5.1-3] CS 문의/리뷰 답글 초안
- [ ] `docs/policies/cs_manual.md` 참조해 초안 생성 로직
- [ ] `fixture_data_plan.md` 케이스 4(경과일 긴 open 문의)로 테스트

### [§5.1-4] 판매 부진 품목 프로모션 제안
- [ ] 판매량 이상 감지 로직 (`fixture_data_plan.md` 케이스 3 활용)
- [ ] 제안 초안 생성

### [§5.1-5] 채널간 재고 불일치 감지
- [ ] `inventory_mismatch` metric 기반 감지 로직
- [ ] `fixture_data_plan.md` 케이스 2로 테스트

### [§5.1-6] 채널별 정산 예정 금액 추적 + 지연 알림
- [ ] `settlement_forecast` metric 기반 지연 감지
- [ ] `fixture_data_plan.md` 케이스 5로 테스트
- [ ] `persona_research.md`에서 확인된 채널별 정산 주기 차이가 실제로 반영되는지 확인

### [§5.1-7] 승인 기반 실행 (HITL)
- [ ] `action_proposals` 상태 전이 구현 (proposed→approved/rejected→executed)
- [ ] **핵심 안전 테스트**: 승인(`approved`) 상태가 아니면 실행 함수가 반드시 예외를 던지는지 확인(`test_strategy.md` §3)

### [§5.1-8] Slack 승인 연동
- [ ] Slack 앱 등록, Bot Token 발급
- [ ] Block Kit 승인/거부 버튼 메시지 발송
- [ ] 콜백 수신 및 `action_proposals` 상태 갱신 연결

## MVP 완료 기준 (기획서 §5.2와 동일)

- [ ] [§5.1-1], [§5.1-3], [§5.1-7], [§5.1-8] 완료 → MVP 최소 기준 충족
- [ ] [§5.1-2], [§5.1-4], [§5.1-5], [§5.1-6]은 확장 범위 — MVP 완료를 막지 않음
- [ ] 케이스 스터디 문서 작성 (기획서 §5.2 항목 3)

## 사용 규칙

- 새 기능을 시작하기 전에 이 문서에서 해당 `[§5.1-N]` 항목을 먼저 확인
- 구현 중 계획에 없던 작업이 필요해지면, 이 문서에 새 체크박스를 추가하고 `prd.md`나 `technical_design.md`에도 반영 여부를 판단(누락 방지)
- 구현이 기획과 달라지면 이 문서가 아니라 원본 문서(기획서/기술설계)를 먼저 고치고, 이 체크리스트는 그 결과를 따라간다
