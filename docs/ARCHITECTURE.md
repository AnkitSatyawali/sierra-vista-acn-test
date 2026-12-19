# Scaling to 5M source records per tenant (≤300 words)

**Shape:** 5M is *source versions*, roughly 64 feeds × history over about 48k people, so the
golden set stays small. Ingest is the hard part. Reads are not.

**Pipeline:** a per-feed fetcher (Fargate scheduled task) pulls pages and writes each raw page
to S3 (encrypted, under a BAA). It then enqueues `{tenant, feed, page, s3_key, page_hash}` on SQS.
Workers consume the messages, upsert raw rows (`ON CONFLICT DO NOTHING` on the content hash), and
enqueue the affected member IDs onto a second "rebuild" queue. A rebuild recomputes one member's
golden record from all of its raw rows. It is a pure function, so duplicate messages are harmless.

**Pagination:** a checkpoint `(feed, run_id, last_page)` is committed only after its page is
persisted, and resume starts from the checkpoint. Each run is staged under a `run_id`. The
worklist reads the last *completed* run, and the admin view shows how stale it is.

**Backpressure:** a token bucket per feed enforces 10 rps and honours 429 `Retry-After`. Worker
concurrency is capped by the DB connection pool (RDS Proxy). Queue depth and age drive autoscaling
and alerts. The fetcher pauses when the backlog grows past a threshold.

**Retries:** exponential backoff with jitter on 5xx and timeouts. After 5 attempts a message goes
to a DLQ, and poison rows go to `rejected_row`. Neither blocks the run. Replays are always safe
because of content-hash idempotency.

**Store:** a single RDS Postgres instance with RLS on `tenant_id`, partitioned by tenant (raw
tables also by month). Golden records live in JSONB with B-tree indexes on `(tenant, golden_id)`
and `(tenant, care_manager, suppressed)`. p95 under 200 ms is comfortable. If search grows, add a
precomputed worklist table per manager.

**What the store gives up:**
- write scale beyond one primary, which is fine for nightly batch
- full-text and fuzzy search, which would need pg_trgm or OpenSearch later
- multi-region writes

**Cost:** about $150–250 a month (db.t4g.medium, Multi-AZ, small Fargate, SQS/S3 in pennies).
