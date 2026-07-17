# 기술 설계 문서 (v0.1)

> `prd.md` §9(기술 아키텍처 부록)의 개념 수준 설명을 실제 구현 가능한 수준으로 구체화한 문서. 기획서가 "무엇을, 왜"를 다룬다면 이 문서는 "어떻게"를 다룬다.

## 1. 시스템 아키텍처

```
                         ┌─────────────────┐
                         │   판매 채널 데이터  │  (스마트스토어/쿠팡 API 또는
                         │  (주문/재고/정산)  │   시뮬레이션 fixture — 기획서 §7.1)
                         └────────┬─────────┘
                                  │ 주기적 동기화
                                  ▼
┌──────────────┐         ┌──────────────────┐         ┌──────────────┐
│  정책 문서     │──청킹/임베딩─▶│   Postgres        │◀──질의/기록────│   FastAPI     │
│ (환불/CS규정) │         │  (관계형 + pgvector) │         │   백엔드       │
└──────────────┘         └──────────────────┘         └──────┬───────┘
                                                               │
                    ┌──────────────────────────────────────────┼──────────────────────┐
                    ▼                                          ▼                       ▼
            ┌───────────────┐                       ┌──────────────────┐    ┌──────────────────┐
            │  Q&A 파이프라인 │                       │  액션 제안 파이프라인 │    │   Slack Bot        │
            │ (tool-calling  │                       │  (LangGraph 상태   │    │ (승인 요청/콜백)    │
            │  + 검증기 게이트)│                       │   그래프, §3 참고) │    │                    │
            └───────────────┘                       └──────────────────┘    └──────────────────┘
```

## 2. 데이터베이스 스키마 (DDL 초안)

```sql
-- 채널
CREATE TABLE channels (
    id BIGSERIAL PRIMARY KEY,
    name TEXT NOT NULL,              -- '스마트스토어', '쿠팡' 등
    settlement_cycle_days INT,        -- 정산 주기(대략치, 채널마다 다름 — persona_research.md 참고)
    settlement_basis TEXT             -- 'purchase_confirmed' | 'delivery_completed'
);

-- 상품
CREATE TABLE products (
    id BIGSERIAL PRIMARY KEY,
    sku TEXT NOT NULL UNIQUE,
    name TEXT NOT NULL
);

-- 채널별 재고 (같은 상품도 채널마다 배분이 다를 수 있음)
CREATE TABLE inventory (
    id BIGSERIAL PRIMARY KEY,
    product_id BIGINT NOT NULL REFERENCES products(id),
    channel_id BIGINT NOT NULL REFERENCES channels(id),
    quantity INT NOT NULL DEFAULT 0,
    low_stock_threshold INT NOT NULL DEFAULT 5,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (product_id, channel_id)
);

-- 주문
CREATE TABLE orders (
    id BIGSERIAL PRIMARY KEY,
    channel_id BIGINT NOT NULL REFERENCES channels(id),
    product_id BIGINT NOT NULL REFERENCES products(id),
    quantity INT NOT NULL,
    amount NUMERIC(12, 2) NOT NULL,
    ordered_at TIMESTAMPTZ NOT NULL,
    status TEXT NOT NULL              -- 'ordered' | 'shipped' | 'delivered' | 'confirmed' | 'canceled'
);

-- CS 문의/리뷰
CREATE TABLE inquiries (
    id BIGSERIAL PRIMARY KEY,
    channel_id BIGINT NOT NULL REFERENCES channels(id),
    order_id BIGINT REFERENCES orders(id),
    content TEXT NOT NULL,
    status TEXT NOT NULL DEFAULT 'open',  -- 'open' | 'answered'
    received_at TIMESTAMPTZ NOT NULL,
    answered_at TIMESTAMPTZ
    -- 주의: content에 고객 개인정보 포함 가능 — 기획서 §7.2 참고.
    -- 실서비스 전환 시 이 컬럼은 마스킹/암호화 검토 대상.
);

-- 정산 (채널별 주기/기준이 다르다는 게 persona_research.md의 핵심 발견)
CREATE TABLE settlements (
    id BIGSERIAL PRIMARY KEY,
    channel_id BIGINT NOT NULL REFERENCES channels(id),
    period_start DATE NOT NULL,
    period_end DATE NOT NULL,
    expected_amount NUMERIC(12, 2),
    expected_date DATE,
    actual_amount NUMERIC(12, 2),
    actual_date DATE,
    status TEXT NOT NULL DEFAULT 'pending'  -- 'pending' | 'settled' | 'delayed'
);

-- 정책 문서 청크 (RAG)
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE policy_chunks (
    id BIGSERIAL PRIMARY KEY,
    source TEXT NOT NULL,
    heading_path TEXT NOT NULL,
    chunk_index INT NOT NULL,
    chunk_text TEXT NOT NULL,
    embedding VECTOR(1024) NOT NULL,   -- 차원은 실제 채택 임베딩 모델에 맞춰 조정
    UNIQUE (source, chunk_index)
);

-- 액션 제안 (제안→승인→실행 상태 관리의 저장소)
CREATE TABLE action_proposals (
    id BIGSERIAL PRIMARY KEY,
    action_type TEXT NOT NULL,         -- 'cs_reply' | 'promotion' | 'restock_request' | 'settlement_alert'
    target_ref TEXT,                   -- 관련 inquiry_id/product_id 등 (자유 참조)
    draft_content TEXT NOT NULL,
    status TEXT NOT NULL DEFAULT 'proposed',  -- 'proposed' | 'approved' | 'rejected' | 'executed'
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    decided_at TIMESTAMPTZ,
    executed_at TIMESTAMPTZ
    -- 승인/실행 이력 자체가 감사 로그 역할 — 기획서 §7.2, §7.3 참고.
);
```

## 3. 액션 제안 상태 그래프 (LangGraph, 개념)

```
   [이상 신호 감지]
         │
         ▼
   ┌───────────┐
   │ proposed  │  ← LLM이 초안 생성
   └─────┬─────┘
         │  Slack 승인 요청 발송
         ▼
   ┌───────────┐     거부      ┌───────────┐
   │  pending  │ ────────────▶ │ rejected  │  (종료 상태)
   └─────┬─────┘                └───────────┘
         │ 승인
         ▼
   ┌───────────┐
   │ approved  │  ← 고위험 액션은 2단계 확인(기획서 §7.3)
   └─────┬─────┘
         │
         ▼
   ┌───────────┐
   │ executed  │  (종료 상태, 감사 로그 기록)
   └───────────┘
```

## 4. API 엔드포인트 명세 (초안)

| 메서드 | 경로 | 설명 |
|---|---|---|
| POST | `/api/qa/ask` | 자연어 질의 → plan 생성 → 검증 → 실행 → 응답 (기획서 §9.1) |
| GET | `/api/dashboard/summary` | 온보딩 첫 화면용 최근 요약(기획서 §3.2 온보딩 시나리오) |
| GET | `/api/actions/pending` | 승인 대기 중인 액션 제안 목록 |
| POST | `/api/actions/{id}/approve` | 액션 승인 → 실행 트리거 |
| POST | `/api/actions/{id}/reject` | 액션 거부 |
| POST | `/webhooks/slack/interactive` | Slack Block Kit 버튼 클릭 콜백 수신 |
| POST | `/api/documents/ingest` | 정책 문서 등록(청킹+임베딩, RAG용) |

**주의**: `/webhooks/slack/interactive`는 Slack이 외부에서 호출해야 하므로 공개 HTTPS 엔드포인트 필요 — 기획서 §8 로드맵상 AWS 배포(Phase 5) 이전에는 로컬 개발 중 ngrok 등 임시 터널로 대체.

## 5. 미해결 설계 질문 (구현 착수 전 결정 필요)

- `settlement_cycle_days`를 채널마다 고정값으로 둘지, 실제 API 응답에서 매번 계산할지 — 초기엔 고정값(리서치로 확인된 대략치)으로 시작 권장
- `action_proposals.target_ref`를 자유 텍스트 참조로 둘지, 액션 타입별로 정규화된 FK 테이블을 따로 둘지 — 액션 타입이 늘어나면 후자가 안전하나, MVP 단계에선 전자로 단순화
- 개인정보 마스킹(§7.2)을 DB 저장 시점에 할지, LLM 호출 직전에만 할지 — 기획서 원칙(초기 단계는 시뮬레이션 데이터)상 지금은 결정 불필요, 실서비스 전환 시 결정
