SupportWise uses Supabase Postgres with pgvector enabled.

---

## Tables

### tickets

| Column            | Type           | Description                         |
|------------------|---------------|-------------------------------------|
| id               | uuid (pk)     | Internal ID                         |
| ticket_id        | text          | External ticket identifier          |
| customer_name    | text          | Customer name                       |
| customer_email   | text          | Contact email                       |
| subject          | text          | Ticket subject                      |
| description      | text          | Ticket body                         |
| status           | text          | open / pending / solved / closed    |
| priority         | text          | low / normal / high / urgent        |
| tags             | text[]        | List of tags                        |
| created_at       | timestamptz   | Creation timestamp                  |

---

### ticket_embeddings

| Column            | Type                 | Description                       |
|------------------|----------------------|-----------------------------------|
| ticket_id        | uuid (fk)            | references tickets.id             |
| embedding        | vector(384)          | Normalized MiniLM embedding       |

---

### customers
Standard CRM-like fields.

---

## RPC Functions

### Semantic Search

```sql
match_tickets(query_embedding vector(384), match_count int)
```

### Metrics

ticket_volume_daily()

ticket_by_status()

ticket_by_priority()

ticket_by_tag()

