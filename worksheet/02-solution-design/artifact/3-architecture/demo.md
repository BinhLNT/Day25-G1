# Pack 3 — Architecture Demo (RAG + Data Layer)

**Tên thành viên:** Lê Nguyễn Thanh Bình  
**Ngày:** 13/05/2026  
**Mục tiêu:** Giảm hallucination bằng nguồn dữ liệu chính thức + fallback an toàn.

## System Architecture Diagram (ASCII)

┌─────────────────────────────┐
│         USER LAYER          │
│  Website Chatbot (Web/Mobile)│
└──────────────┬──────────────┘
│ HTTPS + JWT Auth
▼
┌──────────────────────────────────────────────┐
│           API GATEWAY (Cloudflare / Nginx)   │
│  • Rate limit 15 req/min/user                │
│  • Auth + DDoS protection                    │
│  • Log every request → Datadog               │
└──────────────────────┬───────────────────────┘
│
▼
┌──────────────────────────────────────────────┐
│       INTENT CLASSIFIER (Light LLM / Rule)   │
│  Latency: p50 180ms • p95 350ms              │
│  Output: in-scope / OOS / red-flag           │
└──────────────┬───────────────┬───────────────┘
│               │
┌──────────────┼───────────────┼───────────────┐
│ in-scope     │ OOS           │ red-flag      │
▼              ▼               ▼               │
┌────────────────────────────┐   ┌──────────────────────┐    │
│       RAG SERVICE          │   │   REFUSE OOS         │    │
│  ┌──────────────────────┐  │   │ "Tôi chỉ tư vấn     │    │
│  │  CACHE LAYER (Redis) │  │   │ tuyển sinh..."      │    │
│  │  TTL: 24h            │  │   └──────────────────────┘    │
│  │  Invalidation: on    │  │                               │
│  │  new admission data  │  │                               │
│  └──────────┬───────────┘  │                               │
│             │ miss         │                               │
│             ▼              │                               │
│   ┌─────────────────────┐  │                               │
│   │ PRIMARY SOURCE API  │  │                               │
│   │ admissions.edu.vn   │  │                               │
│   │ (Official DB)       │  │                               │
│   │ Timeout < 2s        │  │                               │
│   └──────────┬──────────┘  │                               │
│              │ hit         │                               │
│              ▼             │                               │
│   ┌─────────────────────┐  │                               │
│   │ VECTOR DB (Pinecone)│  │                               │
│   │ Embedding +         │  │                               │
│   │ similarity ≥ 0.78   │  │                               │
│   └──────────┬──────────┘  │                               │
└──────────────┼─────────────┘                               │
│                                             │
▼                                             │
┌──────────────────────────────────────────────────────────┐ │
│               LLM SERVICE (Claude 3.5 / GPT-4o)          │ │
│  • System prompt + few-shot + cite-source rule           │ │
│  • Confidence score (RAGAS faithfulness)                 │ │
│  • Latency p50: 950ms • p95: 2.8s                        │ │
└──────────────────────┬───────────────────────────────────┘ │
│                                     │
▼                                     │
┌──────────────────────────────────────────────────────────┐ │
│               OUTPUT FILTER & BADGE ENGINE               │ │
│  • Strip PII                                             │ │
│  • Add dynamic badge (Verified / Partial / No-source)   │ │
│  • Add citation links + escalation button               │ │
└──────────────────────┬───────────────────────────────────┘ │
│                                     │
┌─────────┴────────────┐                        │
▼                      ▼                        │
[SEND TO UI]          [LOGS + METRICS]               │
(Datadog + Prometheus)          │
• rag_hit_rate                  │
• refuse_rate                   │
• escalation_count              │
• latency_p95                   │
│
▼
[MONITORING DASHBOARD]


## Component table

| Component              | Latency (p50/p95) | Cost/req     | Failure mode                     | Fallback                              |
|------------------------|-------------------|--------------|----------------------------------|---------------------------------------|
| API Gateway            | 40ms / 90ms       | $0.00005     | Rate limit / DDoS                | Queue + Cloudflare                    |
| Intent Classifier      | 180ms / 350ms     | $0.0001      | Classifier down                  | Rule-based fallback                   |
| Redis Cache            | 8ms / 25ms        | negligible   | Cold start                       | Direct to API                         |
| admissions.edu API     | 450ms / 1.2s      | quota        | Timeout / Down                   | Refuse no-source + URL                |
| Vector DB              | 60ms / 180ms      | $0.008/1K    | Index stale                      | Cache + warning                       |
| LLM Service            | 950ms / 2.8s      | $0.0025      | Quota / outage                   | Static refusal template               |
| Output Filter          | 15ms / 40ms       | negligible   | PII leak                         | Block + alert                         |

## Data flow paths

### Primary path (happy)
1. User → API Gateway → Intent Classifier → RAG (Cache hit) → LLM → Output Filter → UI  
2. **Total latency**: ~1.6s

### Fallback paths
1. RAG cache miss → admissions.edu API → Vector DB → LLM
2. API timeout (>2s) → refuse no-source + suggest official URL
3. LLM quota exhausted → static polite template + escalation button

## Observability stack
- **Metrics** (Prometheus): `rag_hit_rate`, `llm_latency_p99`, `refuse_rate`, `escalation_rate`
- **Logs** (Datadog): structured JSON per request (100% for refuses & escalations)
- **Alerts** (PagerDuty): 4 critical alerts (rag_miss >12%, latency p95 >4s, refuse_rate >25%, escalation spike)

## SPOF mitigation

| Component            | SPOF risk | Mitigation                              |
|----------------------|-----------|-----------------------------------------|
| admissions.edu API   | HIGH      | Read replica + 24h Redis cache          |
| LLM Service          | MEDIUM    | Multi-vendor fallback (Claude → Gemini) |
| Vector DB            | LOW       | Daily backup + cache layer              |

## SLO targets
- Availability: 99.9%
- Latency p95: < 5s
- rag_hit_rate: > 80%
- refuse_rate (legitimate): < 15%

---

