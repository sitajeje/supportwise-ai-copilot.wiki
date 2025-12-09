# Chat Query Router

The Query Router is the core intelligence of SupportWise’s conversational interface.

---

# Purpose

Determine whether a user question should trigger:

- SQL-based metrics analysis  
- Vector-based semantic search  

---

# Routing Logic

Rule-based classifier:

```text
If message contains:
  “how many”, “count”, “volume”, “trend”, “per day”, etc.
→ metrics mode

Else
→ semantic mode
```
---

## Metrics Flow
```sql
User → Query Router → Metrics RPC → Gemini Summary → Answer

```
Gemini summarises:

* trends

* anomalies

* suggested follow-ups

## Semantic Flow

```sql
User → Query Router → embed(message) → match_tickets → Gemini cluster analysis → Answer

```

Gemini provides:

* dominant themes

* root causes

* recommended actions

---

# Future: Multi-agent Routing
Possible extensions:

* SLA Agent

* Forecasting Agent

* Satisfaction Agent

* Outlier Detection Agent

* Auto-report Agent