# Incident Retrieval Schema Repair

## Retrieval-Model Decisions

### Decision 1: Chunk-Level Vector Embedding Storage

**Spec said:** Incident descriptions must be stored as chunks, with each chunk having its own 1,536-dimensional embedding.

**Schema decided:** Store embeddings in `incident_chunks` using `embedding vector(1536) NOT NULL`.

**Reason:** Each chunk can be searched independently using vector similarity. This helps retrieve the most relevant sections of an incident instead of treating the entire incident as one unit.

### Decision 2: ON DELETE CASCADE

**Spec said:** Every incident chunk must reference an existing incident and must not remain after its parent incident is deleted.

**Schema decided:** Use `incident_id BIGINT NOT NULL REFERENCES incidents(id) ON DELETE CASCADE`.

**Reason:** Chunks depend on their parent incident. CASCADE automatically deletes related chunks and prevents orphaned records.

### Decision 3: Filter Metadata and Denormalisation

**Spec said:** Retrieval must support filtering by team and severity alongside vector similarity ranking.

**Schema decided:** Store `team_id BIGINT NOT NULL` and `severity TEXT NOT NULL` in `incident_chunks`.

**Reason:** Keeping these metadata fields in the chunk table allows retrieval queries to filter by team and severity efficiently without needing to join the incidents table for these filters.

## Rejected Shape

### Shape: Single Embedding Column on Incidents

**What it was:** Adding a single `embedding TEXT` column directly to the `incidents` table.

**Why rejected:** An incident description can contain multiple paragraphs and needs to be divided into smaller chunks, each with its own vector embedding.

**What would break:** A single embedding for the entire incident would lose chunk-level retrieval granularity. The system would not be able to identify and retrieve the most relevant sections independently.