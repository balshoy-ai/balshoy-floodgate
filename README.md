# balshoy-floodgate

**Balshoy Floodgate** is the single controlled intake point for raw data in the
Balshoy ecosystem. It pulls data from heterogeneous sources — web sites,
databases, OLAP warehouses, local and cloud documents, SaaS APIs — normalizes
it, and delivers it to `balshoy-knowledge` as versioned ingestion events.

The name is the point: Floodgate does not collect everything it can. It opens,
throttles, and closes the flow per source, carries access controls, and keeps
track of what has already been delivered.

> **Status:** Draft architecture. Contracts and stack are subject to change.

## Ecosystem Role

Floodgate acquires and delivers data; it does not index or retrieve it.

- **Sources** — web, relational databases, OLAP, files, external APIs.
- **Floodgate** — connectors, normalization, sync state, ACL carry-over,
  rate limits, event emission.
- **`balshoy-knowledge`** — indexing (vector, full-text, graph) and hybrid
  retrieval; consumes `ingest.document` / `ingest.tombstone`.
- **`balshoy-mesh`** — queries knowledge through its retrieval capability.

Floodgate owns no index and no retrieval logic. Knowledge owns no connectors.

## Core Concepts

### Connector contract

A connector is a plugin that moves data from one source into normalized
records. Every connector implements the same pipeline:

```text
discover → read → normalize → emit
```

- **discover** — list what exists or changed in the source (pages, tables,
  folders, records) and produce source locators.
- **read** — fetch the raw payload for a locator, respecting source limits.
- **normalize** — convert the payload into canonical documents or structured
  records with metadata.
- **emit** — publish versioned ingestion events, never write to knowledge
  indexes directly.

Connector examples: web crawler, SQL database (incremental sync or CDC),
OLAP export, file share / S3, wiki and SaaS APIs. A web crawler is one
connector among many, not the product.

### Event model

All delivery uses one event contract:

```text
ingest.document   { doc_id, source, content_hash, version, ... }
ingest.tombstone  { doc_id, source, version, reason }
```

| Field | Meaning |
|---|---|
| `doc_id` | Stable canonical identifier in the ecosystem |
| `source` | Connector and source locator that produced the record |
| `content_hash` | Hash of normalized content; idempotency and change key |
| `version` | Monotonic version per `doc_id` |

Events are idempotent by `content_hash`: redelivery does not duplicate work.
A changed hash produces a new version; a removed source record produces a
tombstone. Large payloads travel by reference (`uri`), not in the message.

### Sync state

Each connector keeps per-source sync state to support both backfill and
incremental runs:

- **Cursor / watermark** — last processed position (page token, modified
  timestamp, sequence number, table offset).
- **Backfill** — bounded initial or repair run over a date range or locator
  set, resumable and rate-limited.
- **Incremental** — ongoing changes only (polling with watermark, or CDC
  where the source provides it).

Sync state is persisted per source and per locator set, so a restart resumes
instead of rescanning.

### Access control and metadata

Floodgate carries **ACL and access metadata from source systems** into every
record: owner, groups, tenant, sensitivity label, and source-specific
permissions. Without it, `balshoy-knowledge` has nothing to filter on.

- ACLs are captured at read time and emitted with the document.
- ACL changes on the source trigger a re-emit even if content did not change.
- ACLs are treated as data, not credentials: secrets stay in Floodgate's
  connector configuration.

### Flow control

Floodgate is the gate for data flow:

- **Per-source rate limits and quotas** — requests per second, bytes per day,
  records per run.
- **Open / close per source** — pause, resume, and priority per connector.
- **Backpressure** — when a consumer or queue is saturated, connectors slow
  down or pause instead of dropping events.
- **Retry and dead-letter** — failed deliveries are retried with backoff and
  then parked with diagnostics.

### Structured data

Not every source is documents. For databases and OLAP, Floodgate emits one
or more of:

- **Record documents** — rows or aggregates rendered to text for retrieval.
- **Schema catalog** — table and column descriptions with lineage, so
  retrieval knows what the data means before answering questions about it.
- **References** — a pointer to the source table when querying it directly is
  the right access path.

The choice of representation is per source and recorded in the event metadata.

## API (Draft)

| Endpoint | Purpose |
|---|---|
| `POST /v1/sources` | Register a source and connector configuration |
| `POST /v1/sources/{id}/sync` | Start backfill or incremental sync (async) |
| `POST /v1/sources/{id}/pause` | Pause a source |
| `GET /v1/jobs/{id}` | Sync job status and diagnostics |
| `GET /v1/sources/{id}/state` | Cursor, watermark, last runs |
| `GET /healthz`, `GET /metrics` | Observability |

## Stack (Draft)

| Layer | MVP choice | Alternative (v1) |
|---|---|---|
| Source config and sync state | Postgres / SQLite | — |
| Event transport | NATS + FastStream | Kafka |
| Crawling and parsing | Python connectors (httpx, BeautifulSoup, Playwright) | — |
| Database sync | Watermark polling / logical CDC | Debezium |
| Object storage for raw payloads | S3 / MinIO | — |
| Scheduling | Local scheduler with cursor persistence | Orchestrator (Airflow/Prefect) |
| Observability | structlog + OpenTelemetry + Prometheus | — |

## Roadmap

1. **MVP:** connector contract and event model, one web connector, one file
   connector, sync state, emitters for `ingest.document` / `ingest.tombstone`.
2. **v1:** database connector with incremental sync, ACL propagation, per-source
   quotas and backpressure, schema catalog for structured sources.
3. **v2:** OLAP and SaaS connectors, CDC, multi-tenant isolation, scheduling
   and repair tooling.

## Risks

- **ACL drift** — permissions change on the source between reads; emit ACL
  events independently of content changes.
- **Watermark gaps** — source time is not always ordered; keep resumable
  locator sets and reconciliation runs.
- **Source etiquette** — crawling must respect robots, rate limits, and terms;
  throttling is a first-class feature, not an afterthought.
- **Scope creep** — Floodgate must not grow retrieval, ranking, or storage of
  indexed data; that belongs to `balshoy-knowledge`.

## Documentation

- `ARCHITECTURE.md` — full architecture (to be added).

## License

MIT
