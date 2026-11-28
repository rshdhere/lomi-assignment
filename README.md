# Lomi document review

Upload a PDF, review extracted fields beside their source quotes, and see what changed in the next version. [Live demo](https://lomi.raashed.com) · [Browser walkthrough](docs/browser-walkthrough.md)

## Run locally

With Docker Compose v2 installed, copy `.env.example` to `.env`. Set `OPENAI_API_KEY`, `OPENAI_MODEL`, and `EMBEDDING_MODEL` for a provider supporting structured output, tool calls, and 1,536-dimensional embeddings. Then run:

```sh
docker compose up
```

Open [localhost:3000](http://localhost:3000). Compose runs migrations and seeds an invoice, lease, and market report. Review all five invoice fields, then upload [the revised invoice](fixtures/documents/invoice-001.v2.pdf). Three reviews carry over. Only the due date and total need another look.

## How it works

The Next.js dashboard uploads directly to private, versioned S3. Express verifies the batch and commits queued work to Postgres. BullMQ delivers jobs through Redis. Renewable Postgres claims let workers recover after a restart, and the reconciler republishes outstanding work after Redis loss. Reviews preserve the original extraction. [Design decisions](docs/adr/0001-versioned-extraction.md) · [API contract](packages/api/openapi.yaml)

**Extraction and chunking.** The worker selects one of three system prompts: invoice, lease, or market report. Each requests type-specific fields, verbatim evidence, and section-start lines. The worker validates quotes and records a reason for each gap. It slices the original text at the proposed boundaries, caps chunks at 3,000 characters, and enriches each with its sequence, parser, and fields whose verified quotes appear in that passage. [Extraction code](packages/services/src/extract.ts)

**Ask documents.** PostgreSQL stores each passage, its document version, and its embedding. Full-text search handles exact terms. For semantic questions, pgvector ranks passages by cosine distance. The answer uses retrieved evidence, prefers reviewed corrections, and cites the source version. [Retrieval code](packages/services/src/query.ts)

<details>
<summary>V3 architecture and deployment</summary>

![V3 architecture design target](docs/v3/architecture.png)

Production runs on EC2 with self-managed PostgreSQL 16 and encrypted EBS storage. For development, Node 24 and pnpm 10.28 run the Turbo build, lint, and test tasks across the frontend, API, worker, and shared packages. [V3 design target](docs/v3/architecture.md) · [AWS deployment](infra/README.md)

</details>

<a id="grafana-evidence-from-the-313-million-read-stress-test"></a>

## Load tests and lessons

On an isolated eight-CPU EC2 host with a deterministic model, **11 completed stress cycles served 3,134,827 successful library and detail reads and verified reviews on 2,527 invoices**. Three cycles passed every check. Eight failed upload or rate-limit checks, including HTTP 503s during bursts. A partial twelfth cycle is excluded. [Run totals](docs/testing/2026-11-28/ec2-extreme/summary.json) · [Full-run dashboard](docs/testing/2026-11-28/ec2-extreme/dashboard.html) · [Jaeger trace](docs/testing/2026-11-28/ec2-extreme/peak/jaeger.png)

**What we learned.** In the earlier one-hour soak, peak arrivals averaged 44 PDFs/minute while workers finished 39.7/minute. Queue age exposed a wait that API latency alone would miss. The extreme run makes burst handling the next priority: correlate upload failures with API logs and check that throttled clients get a usable retry window. Real-provider capacity still needs a separate measurement. [One-hour measurements](docs/testing/2026-11-27/load.md)

![Grafana during the first peak of the 3.13 million-read run](docs/testing/2026-11-28/ec2-extreme/peak/grafana.png)

[Full-run chart](docs/testing/2026-11-28/ec2-extreme/full-run-metrics.svg) · [One-hour Grafana capture with logs and trace IDs](docs/testing/2026-11-28/ec2-hour/peak/grafana.png) · [Selected original user prompts by session](https://gist.github.com/rshdhere/d7c0002d9adab8484dd8e26ef0648a89) · [Codex session transcript](https://gist.github.com/rshdhere/70586499cbf5c7aaed9ba5ff70ed9c97)
