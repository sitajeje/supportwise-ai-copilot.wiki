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

