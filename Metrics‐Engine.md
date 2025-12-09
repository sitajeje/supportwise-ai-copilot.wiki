The metrics engine exposes analytical data via stable RPC functions.

---

## Available Metrics

### 1. Daily ticket volume
```sql
select date(created_at), count(*)
```

### 2. By status
```sql
select status, count(*)
```

### 3. By priority
```sql
select priority, count(*)
```

### 4. Top tags
```sql
select tag, count(*) 
from tickets, unnest(tags)
```
---

## RPC Interface

RPCs allow:

* strict separation of concerns

* frontend simplicity

* BI tool integration

* cached results in future

---

## Extensions (Roadmap)

* SLA compliance

* Avg handling time

* First response distribution

* Weekly & monthly aggregates

* Anomaly detection