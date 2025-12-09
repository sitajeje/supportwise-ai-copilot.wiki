# SupportWise AI Co-Pilot  
Enterprise-grade conversational analytics platform for customer support operations.

SupportWise provides a unified analytics and AI assistant layer on top of ticketing data 
(similar to Zendesk). It combines traditional metrics, vector search, and LLM reasoning 
to help Support Managers understand trends, diagnose issues, and make decisions faster.

---

## Capabilities Overview

### 1. Semantic Search (pgvector + local embeddings)
- Local embedding generation using Xenova (MiniLM-L6-v2)
- pgvector similarity search (`match_tickets`)
- AI insights that explain patterns, clusters, and root causes

### 2. Analytics Dashboard (interactive + SSR)
- 3D interactive charts (ApexCharts)
- Daily ticket volume trends
- Distribution by status / priority / tags
- Server-side Vega-Lite SVG export for reporting

### 3. Conversational AI Co-Pilot
- Rule-based Query Router (metrics vs semantic)
- Gemini 1.5 Flash for analytic reasoning
- Multi-turn conversation interface
- Extracts insights, anomalies, and actionable recommendations

---

## Architecture Layers

- **Data Layer**: Supabase Postgres + pgvector
- **Embedding Layer**: Local embedding pipeline using Transformers.js
- **Semantic Layer**: RPC function for similarity search
- **Metrics Layer**: SQL-based RPC functions
- **AI Layer**: Gemini for reasoning + explanations
- **UI Layer**: Next.js (App Router) with Search, Dashboard, Chat modules

---

## Repository Structure

/app
/search
/chat
/dashboard
/api
/scripts
importTickets.mjs
generateTicketEmbeddingsLocal.mjs
searchLocal.mjs


---

## Why This Project Matters

SupportWise demonstrates a modern **LLM + Vector DB + Analytics** architecture, suitable for:

- SaaS analytics platforms
- Customer support optimization tools
- Enterprise conversational BI products
- AI co-pilot systems for operational teams

---

