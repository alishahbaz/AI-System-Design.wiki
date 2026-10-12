# 07 — RAG, Document Ingestion and Freshness

Retrieval-augmented generation (RAG) grounds policy answers in controlled documents rather than model memory. A **return-window change from 30 to 7 days** illustrates why freshness is critical.

```mermaid
flowchart LR
    D[Policy PDFs / support docs] --> P[Parse + clean + chunk]
    P --> E[Embeddings + metadata]
    E --> V[(Versioned vector index)]
    Q[Policy question] --> RET[Filter + retrieve]
    V --> RET
    RET --> GEN[Generate cited answer]
    GEN --> OUT[Evidence / freshness checks]
    D --> CHANGE[Document update event]
    CHANGE --> JOB[Reprocess affected docs]
    JOB --> V
    CHANGE --> INV[Invalidate affected cache entries]
```

## Ingestion workflow

1. Identify canonical, approved document and owner.
2. Parse and preserve section hierarchy; split into coherent chunks.
3. Tag document ID, version, effective date, locale, access scope and update timestamp.
4. Generate embeddings and write searchable index entries.
5. Evaluate retrieval quality and ensure stale versions are excluded.
6. Publish update event and invalidate relevant semantic-cache entries.

The transcript calls this a **CDC event**. Strictly, change data capture usually describes database change streams; for PDFs and document repositories, a change notification/webhook/event-driven ingestion job may be more precise.

## Design questions

- What is the **freshness SLO** after a policy update?
- How are superseded policy versions excluded?
- Which documents are user- or tenant-restricted?
- What should the assistant do when no trustworthy evidence is retrieved?
- How do deletion and access revocation propagate to index and cache?

Vector databases such as Qdrant, Chroma and Pinecone are examples discussed, not requirements.

**Related:** [[06-Semantic-Caching]] · [[12-Low-Level-Design]]
