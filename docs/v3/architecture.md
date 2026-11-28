# Document review architecture · v3

This is the proposed production design, reviewed against checkout `73c072e`. Follow arrows 01–14 from the reviewer’s upload to the saved review. Q1–Q3 share the same API, database and model provider. [Running architecture](../../README.md) · [Assignment](../../assignment.md) · [RAG extension](../../SPEC.md)

![V3 flows for upload, batch acceptance, dispatch, extraction, indexing, review and telemetry](architecture.png)

[Edit the v3 Excalidraw scene](architecture.excalidraw)

## AWS deployment

Staging and production each run Docker Compose on a Mumbai EC2 `t3.medium`. DNS points to an Elastic IP on the host’s public subnet. The VPC security group admits web traffic, and Caddy terminates HTTPS. The Terraform module can manage Route 53 records when a hosted zone is supplied.

| Component                  | Where it runs or stores data                                                                                                                                               |
| -------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| PostgreSQL 16 + pgvector   | A private container on EC2 stores versions, reviews, work, chunks and embeddings on a separate encrypted 40 GiB gp3 EBS volume.                                            |
| Redis + BullMQ             | Redis coordinates jobs on the same host. Its append-only file uses the data volume. DLM schedules daily EBS snapshots, retaining three in staging and seven in production. |
| PDF originals              | Private, versioned S3. The EC2 instance profile assumes separate API and worker roles through STS. The worker reads the exact accepted object version.                     |
| Releases and operations    | GitHub Actions uses IAM to publish immutable images to ECR. EC2 pulls by digest. Systems Manager Session Manager provides operator access.                                 |
| Secrets and infrastructure | Secrets Manager holds model credentials. KMS permissions apply according to the configured encryption keys. Terraform stores state and lockfiles in a separate S3 bucket.  |

[AWS infrastructure](../../infra/README.md) · [Runtime and storage](../../infra/modules/aws/runtime/README.md) · [Deployed container configuration](../../infra/modules/aws/runtime/compose.yaml)

## What survives a failure

- **Upload** — Next.js → private, versioned S3. Express pins and verifies every object → commits the entire batch to Postgres → returns HTTP 202. A revision against a busy version returns 409.
- **Recovery** — unfinished work or expired claim in Postgres → reconciler → BullMQ → worker. The worker renews its claim. Only the current generation can commit results. A Redis flush replays outstanding work.
- **Evidence** — pinned PDF → immutable version text → exact quote or a gap with a reason. Compare the same field across adjacent versions. Identical evidence carries the review. Changed evidence returns to pending with its prior review visible.
- **Retrieval** — tenant-scoped question → authorized chunks and reviewed fields → model → versioned citation. Corrections remain alongside the original extraction.
- **Telemetry** — API and worker → OpenTelemetry → metrics, logs and traces. Follow a request across acceptance, queue wait and extraction. [Dashboard evidence](../../README.md#grafana-evidence-from-the-313-million-read-stress-test)

## Production rollout

| Priority               | Change                                                                                                                                    | Release check                                                                                              |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| Before customer access | Add reviewer identity, tenant ownership and database row policies. Isolate PDF parsing. Restore Postgres and pinned PDFs on a fresh host. | Cross-tenant reads and writes fail. Parser limits hold. Historical reviews survive restore.                |
| Write safety           | Add idempotency keys, expected base versions, review audit and bounded retries. Reconcile abandoned uploads after a grace period.         | Retry a lost response and race two editors. Verify one accepted revision and an actionable failure.        |
| Durable stages         | Commit extraction and indexing work separately. Publish leased batches with stable job IDs. Keep the reconciler in the existing worker.   | Flush Redis, kill a worker and replay duplicate jobs. Verify one result per version, stage and generation. |
| Retrieval and scale    | Measure pagination, lexical/vector retrieval and index rebuilds before switching reads. Keep old clients compatible during rollout.       | Compare citation quality, queue age and tail latency under load. Rehearse rollback.                        |
| Availability           | Add independent replicas, database failover or reranking when measured recovery or quality objectives justify them.                       | Exercise failover and compare observed recovery time, data loss and cost with the agreed targets.          |

## Capacity evidence

The November 27 one-hour run accepted **1,118 PDFs** on an eight-CPU EC2 host with two extraction slots and a deterministic model. At peak, arrivals averaged **44 PDFs/minute** and completions **39.7/minute**. The next sizing test should use the deployed one-slot host, representative PDF sizes and provider latency. [Soak measurements](../testing/2026-11-27/load.md) · [Recovery drill](../testing/2026-11-27/recovery.md)

Keep the three v1 seeds, `market_report` wire type, configurable upload limits and historical review access through each rollout. [API contract](../../packages/api/openapi.yaml) · [Versioning design](../adr/0001-versioned-extraction.md) · [Package ownership](../../.agents/rules/architecture.md)

### Chunking and querying

The worker uses section boundaries to slice the immutable parsed text. Each chunk keeps its document version, field references and embedding in Postgres. Full-text search handles exact terms such as invoice numbers. Semantic search compares the question embedding with chunk vectors using pgvector. The API retrieves authorized evidence before calling the answer model, prefers reviewed corrections, and returns citations to the source version.

### What the load tests showed

| Run                        | Measurements                                                                                                                                                            | Finding                                                                                                                                                                                                                                                                                                        |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Eight-invoice EC2 baseline | Upload-to-202 p95 **53.1 ms**. Claim-to-extracted p95 **3.03 s**.                                                                                                       | Upload acknowledgement and extraction completion have different latency budgets. [Baseline data](../testing/2026-11-27/baseline.json)                                                                                                                                                                          |
| Hosted telemetry baseline  | Eight invoices, two extraction slots. The observed queue rose to eight and drained.                                                                                     | Grafana displayed queue state and route latency. API and worker logs correlated with a Jaeger trace. [Telemetry evidence](../testing/2026-11-28/ci-acceptance.md#live-telemetry)                                                                                                                               |
| First EC2 hour             | **99,598** library/detail reads and **1,118** reviewed invoices. Peak arrivals **44/min**, completions **39.7/min**, observed completion p95 **134.25 s**.              | A queue formed while uploads continued to be accepted. It drained during cooldown. [Phase results](../testing/2026-11-27/load.md)                                                                                                                                                                              |
| Second EC2 hour            | **99,598** successful library/detail reads. All **1,116** accepted invoices were extracted, evidence-checked and reviewed. Final backlog **0**.                         | Two burst uploads returned HTTP 503, failing the run despite the successful drain. [Peak dashboard](../testing/2026-11-28/ec2-hour/peak/grafana.png)                                                                                                                                                           |
| Extreme EC2 ramps          | **3,134,827** successful library/detail reads and **2,527** verified invoice reviews across **11** completed cycles. **3** passed, **8** failed, **35** harness errors. | Failures included upload 503s and bursts without a validated Retry-After. The peak target was **1,920 reads/s**. The cutoff interrupted cycle 12, excluded from totals. [Run summary](../testing/2026-11-28/ec2-extreme/summary.json) · [Full-run dashboard](../testing/2026-11-28/ec2-extreme/dashboard.html) |

Prioritize burst admission and rate-limit behavior, then measure queue age under sustained arrivals. These pipeline tests used a deterministic provider. Production model quotas and latency need a separate measurement.
