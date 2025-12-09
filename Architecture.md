# System Architecture

SupportWise is built as a multi-layer analytics and AI platform.  
Each layer can scale independently and follows enterprise architectural patterns.

---

# High-Level Architecture

         ┌──────────────────────────────────────────┐
         │                Next.js UI                 │
         │  Chat • Search • Dashboard                │
         └───────────────┬──────────────────────────┘
                         API
         ┌───────────────┴──────────────────────────┐
         │            Application Layer               │
         │  - Semantic Router                         │
         │  - Metrics Engine                          │
         │  - Embedding Pipeline                      │
         │  - Gemini Insight Generator                │
         └───────────────┬──────────────────────────┘
                      DB Access
┌────────────────────────────┴───────────────────────────────────────────┐
│ Supabase Postgres │
│ │
│ tickets ticket_embeddings metrics RPCs │
│ customers (pgvector) (daily/status/...) │
└─────────────────────────────────────────────────────────────────────────┘



---

# Architecture Layers

## 1. Data Storage Layer (Supabase Postgres)

- Source of truth for tickets  
- pgvector extension enabled  
- Analytical RPC functions for metrics  
- Optimized indexes for text + vector search  

Tables:

- `tickets`  
- `ticket_embeddings (vector 384)`  
- `customers`  
- `ticket_messages`

---

## 2. Embedding & Semantic Layer

### Embedding Pipeline
- Uses **Xenova all-MiniLM-L6-v2**  
- Runs locally (no external API cost)  
- Generates normalized 384-d vectors  
- Stored in `ticket_embeddings.embedding`

### Similarity Search (RPC)
```sql
select ...
order by embedding <=> query_embedding
limit k;
```
---

## 3. Metrics Layer

Exposes business analytics via RPC functions:

* ticket_volume_daily

* ticket_by_status

* ticket_by_priority

* ticket_by_tag

This separates analytical logic from frontend, enabling BI integrations.

---

## 4. AI Reasoning Layer (Gemini)

### Two primary use cases:

### a) Metrics Explanation

* User asks “How many...”

* Router → metrics mode

* SQL → aggregated metrics

* Gemini → reasoning summary (trends, anomalies)

### b) Semantic Insights

* User asks “Why…” or “What are complaints…”

* Router → semantic mode

* vector search → similar tickets

* Gemini → cluster insights + root causes

---

## 5. UI / Interaction Layer

### Search

Semantic retrieval + AI summary.

### Dashboard

3D ApexCharts + Vega-Lite SSR export.

### Chat

Multi-turn co-pilot with routed reasoning.

### Security Considerations

* DB access only via service-role key (server-side)

* Query Router prevents direct SQL access

* API rate limits can be added

* LLM prompts sanitized before sending

### Scalability Notes

* pgvector scales horizontally (approx index)

* Embeddings can move to background jobs

* RPC functions allow BI tools to integrate

* Chat API can be expanded to multi-agent architecture
