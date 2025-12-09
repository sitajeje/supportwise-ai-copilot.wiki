The embedding pipeline is responsible for converting ticket text into numerical vectors.

---

## Model Choice

Using **Xenova/Transformers.js**:

- Model: `all-MiniLM-L6-v2`
- Dim: 384
- Pooling: mean
- Normalize: true

Reason:
- Fast
- Lightweight
- No GPU required
- Zero API cost
- Production-ready in-browser or Node

---

## Pipeline Flow
ticket (subject+description)
↓
embedder (MiniLM)
↓
vector(384)
↓
store in ticket_embeddings

---

## Script Example

`scripts/generateTicketEmbeddingsLocal.mjs` handles:

- batching tickets  
- generating embeddings  
- inserting into Supabase  
- validation (dim=384)

---

## Notes

- Normalized embeddings → cosine distance  
- Use `<=>` operator in pgvector  
- Rebuild index when embeddings recreated  
