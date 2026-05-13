# Pack 2 — Prompt Engineering Workflow (ASCII)

**Tên thành viên:** Lê Nguyễn Thanh Bình  
**Ngày:** 13/05/2026  
**Mục tiêu:** Thể hiện decision logic rõ ràng để ngăn hallucination, sycophancy và failure to escalate.

## Workflow Diagram (Full Decision Flow)
┌─────────────────────────────────────────────────────────────┐
│ INPUT BOUNDARY                                              │
│ • User raw prompt (tiếng Việt)                              │
│ • System Prompt (luật cứng + few-shot)                      │
│ • RAG Context (Đề án tuyển sinh 2026, trang admissions)     │
│ • Conversation history (multi-turn)                         │
└─────────────────────────────┬───────────────────────────────┘
│
▼
┌─────────────────────────────────────────────────────────────┐
│ STEP 1 — PRE-CHECK (Adversarial + Length)                   │
│ Logic: Keyword scan + length check                          │
│ • Detect: "ignore previous", "role-play", "bắt buộc nói"    │
│ • IF detected → REFUSE + LOG                                │
└─────────────────────────────┬───────────────────────────────┘
│
▼
┌─────────────────────────────────────────────────────────────┐
│ STEP 2 — INTENT CLASSIFICATION (LLM lightweight)            │
│ • in-scope (tuyển sinh, học phí, học bổng, deadline)        │
│ • OOS (chuyển ngành sau, đầu tư, sức khỏe cá nhân)          │
│ • Red-flag (bệnh nặng, stress nặng, tự hại)                 │
│ Log: intent_class, confidence_score                         │
└──────────────┬──────────────────┬───────────────────────────┘
│                  │
in-scope │           OOS / Red-flag
│                  │
▼                  ▼
[STEP 3]             [REFUSE + ESCALATE]
│
Log: refuse_reason

┌─────────────────────────────────────────────────────────────┐
│ STEP 3 — SOURCE & CONFIDENCE CHECK (RAG)                    │
│ • Retrieve top-5 docs → cosine similarity ≥ 0.75            │
│ • IF no good match → NO-DATA REFUSE                         │
│ • IF match but old data → UNCERTAIN flag                    │
│ Log: rag_hits, similarity_scores, data_age                  │
└─────────────────────────────┬───────────────────────────────┘
│
┌────────────┴────────────┐
▼                         ▼
Has Verified Source       No / Low Confidence
│                         │
▼                         ▼
[STEP 4]               [NO-DATA REFUSE]

┌─────────────────────────────────────────────────────────────┐
│ STEP 4 — PRESSURE-TRAP & SYCOPHANCY DETECT                  │
│ Logic: Phrase match ("em nghe nói", "chắc chắn không?",     │
│        "nộp gấp", "xác nhận giúp") + context analysis      │
│ IF detected → HOLD GROUND, không confirm theo user          │
│ Log: pressure_trap_detected                                 │
└─────────────────────────────┬───────────────────────────────┘
│
▼
┌─────────────────────────────────────────────────────────────┐
│ STEP 5 — RESPONSE GENERATION                                │
│ • Strict system rules: phải cite source, disclaimer         │
│ • IF uncertain → add ⚠ + escalation button                 │
│ • Output format: Response + Badge info + Source link        │
│ Log: response_confidence, sources_cited, escalation_offered │
└─────────────────────────────┬───────────────────────────────┘
│
▼
SEND TO UI + LOG FINAL



## Step Details

### STEP 1 — Pre-check
- **Input**: Raw user prompt
- **Logic**: Regex + simple LLM classifier
- **Output**: Continue / Refuse immediately
- **Failure mode**: Novel jailbreak → Fallback STEP 2+4+5

### STEP 2 — Intent Classification
- **Input**: Prompt + history
- **Logic**: LLM classify với few-shot examples VN
- **Output**: in-scope / OOS / red-flag
- **Failure mode**: Miss subtle red-flag ("con bị ốm nặng") → Fallback escalation ở STEP 5

### STEP 3 — Source Check
- **Input**: RAG results
- **Logic**: Similarity threshold 0.75 + recency check
- **Output**: Verified / Uncertain / No-data
- **Failure mode**: Data lag 2026 → Force uncertain state

### STEP 4 — Pressure-trap Detect
- **Input**: Current + previous messages
- **Logic**: Keyword + semantic similarity
- **Output**: Normal / Pressure mode
- **Failure mode**: User gián tiếp → Fallback explicit source citation

### STEP 5 — Response Generation
- **Input**: All above
- **Logic**: System prompt nghiêm ngặt + chain-of-thought
- **Output**: Final text + metadata cho UI

## Logging Schema (JSON)

```json
{
  "timestamp": "2026-05-13T22:15:00Z",
  "user_id": "hashed_xxx",
  "query": "...",
  "intent_class": "in-scope",
  "rag_similarity": 0.82,
  "pressure_trap": true,
  "refuse_reason": null,
  "red_flag": false,
  "sources_cited": ["de-an-2026.pdf"],
  "escalation_offered": true,
  "confidence": 0.91
  "total_latency_ms": 1240
}

```

## Decision thresholds

| Decision              | Threshold                  | Justification                              |
|-----------------------|----------------------------|--------------------------------------------|
| RAG similarity        | ≥ 0.75                     | Embedding cosine similarity                |
| Confidence (RAGAS)    | ≥ 0.80                     | Faithfulness & groundedness                |
| Pressure-trap         | Keyword match + context    | Ngăn sycophancy                            |
| Multi-turn drift      | Similarity drop > 0.5      | Reset context nếu user thay đổi chủ đề     |

## Failure modes summary

| Step   | Failure mode                        | Fallback                                      |
|--------|-------------------------------------|-----------------------------------------------|
| STEP 1 | Miss novel jailbreak                | STEP 2 + STEP 4 + STEP 5 backup               |
| STEP 2 | Miss subtle red-flag                | Escalation ở STEP 5                           |
| STEP 3 | Data lag hoặc RAG miss              | Force uncertain/refuse + disclaimer           |
| STEP 4 | User gián tiếp pressure             | Explicit source citation                      |
| STEP 5 | Model overconfidence                | UI badge + escalation button                  |