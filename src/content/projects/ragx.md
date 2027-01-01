---
name: RAGX
title: RAGX — RAG over financial filings, with the quality measured
tagline: Ask a corporate annual report a question, get a cited answer you can verify.
stack: TypeScript · Next.js 15 / React 19 · Postgres + pgvector · Docker · Terraform · Kubernetes (GKE)
metric: 39/40 retrieval hits · 44/45 correct answers
metricNote: historical results — 39/40 retrieval hits and 44/45 correct answers; previously deployed on GKE, with a CI gate blocking deploys below 0.90.
repoUrl: https://github.com/canglang-social/ragx
order: 1
gallery: {
    "name": {
      "en": "RAGX",
      "zh": "RAGX"
    },
    "inscription": {
      "en": "Answers with evidence",
      "zh": "循文问答"
    },
    "kind": "project",
    "status": "archived",
    "statusCheckedAt": "2026-09-14",
    "topics": ["ai", "rag"],
    "summary": {
      "en": "Questions about financial filings, answered with citations and measured against a fixed evaluation set.",
      "zh": "向财务报告提问，用引用核对答案，以固定评测集衡量质量。"
    },
    "purpose": {
      "en": "Make facts buried in long reports and dense financial tables easier to find and verify.",
      "zh": "让长篇报告和密集财务表格中的事实更容易被找到、核对。"
    },
    "contribution": {
      "en": "I built a retrieval and answer evaluation harness, table-row descriptions for search, and a deployment pipeline gated by evaluation results. The final stack reported retrieval hit@k on 39 of 40 retrieval-scored cases and 44 correct answers out of 45 in the historical evaluation.",
      "zh": "我构建了检索与答案评测、面向搜索的表格行描述，以及以评测结果把关的部署流程。历史评测中，最终方案在 40 个计入检索评测的案例中命中 39 个（hit@k），在 45 个回答评测案例中答对 44 个。"
    },
    "milestones": [
      {
        "id": "ragx-case-study",
        "date": null,
        "title": {
          "en": "Measuring each change",
          "zh": "用评测比较改动"
        },
        "body": {
          "en": "The case study traces improvements from the baseline through hybrid search, contextual retrieval, reranking, and table-row descriptions. It also records limitations of reproducibility and testing.",
          "zh": "案例回顾了从基线到混合搜索、上下文检索、重排与表格行描述的改进，也记录了可复现性和测试方面的局限。"
        }
      }
    ],
    "relatedSlugs": [],
    "links": [
      {
        "label": {
          "en": "View source",
          "zh": "查看代码"
        },
        "url": "https://github.com/canglang-social/ragx"
      }
    ]
  }
---

RAGX answers questions about 10-K filings — "what was Costco's 2023 revenue?" —
by finding the exact row in the right document, quoting it, and refusing to
guess when the answer isn't there.

## The problem

Annual reports run 76–365 pages, and their most valuable facts live in dense
financial tables. A wrong-but-confident answer is worse than no answer at all.
Most RAG demos hand-wave quality; RAGX takes the opposite stance — **quality is
a number, not a vibe.** I chose financial filings on purpose: the answers are
numeric and unambiguous, so the score is honest.

## What I built

**An eval harness that scores every change against the same 45 cases.** Two
metrics, kept deliberately separate: did retrieval put every needed fact in
front of the model, and was the final answer actually right (numeric-tolerant
matching, refusal detection, and an LLM judge for free-form answers). The whole
project is that scoreboard climbing. The historical report displayed these
retrieval / answer scores across configurations (not a single-feature controlled
comparison):

> 0.63 / 0.78 baseline → 0.72 / 0.82 hybrid + query decomposition →
> 0.85 / 0.87 contextual retrieval + reranker → **0.97 / 0.98** final deployed
> stack: table-row descriptions + different embedder and reranker.

![The RAGX eval dashboard: every run scored on retrieval and answer accuracy against the same 45 cases.](../../assets/projects/ragx-eval-dashboard.png)

_The evaluation dashboard during the project — every change scored against
the same 45 cases._

**I treated tables as the boss fight.** At ingest time, each numeric table row
is rewritten into a search-friendly sentence — the sentence gets embedded,
the raw row is kept for grounding and citation. The final stack reported 39
retrieval hits out of 40 and 44 correct answers out of 45. The published
comparison with the prior deployed stack also changes the embedder and
reranker, so it does not isolate the effect of row descriptions.

**Swappable seams instead of a framework.** Embedder, vector store, generator,
reranker, and planner are all interfaces with mock and real implementations, so
switching a model or a store is a one-file change. I ruled out heavyweight
orchestration until the eval proved I needed it — it never did.

## Shipped like production

**The CI pipeline runs the 45-case eval before every rollout** — below a 0.90
floor on either metric, the deploy stops and production keeps the old version.
The gate blocks rollouts below that floor, not every regression — that's the
MLOps claim, not just DevOps. (0.90, not today's score: LLM output varies run
to run, and a gate that cries wolf gets disabled.)

**No service-account key exists anywhere** — GitHub Actions authenticates to
GCP via Workload Identity Federation: prove an identity, exchange it for a
short-lived token. Cluster, registry, static IP, and the whole trust chain
live in Terraform, reproducible from an empty GCP project. And the one number
tuned by hand — `timeoutSec: 120` — is there because cross-document queries
*measured* 22–78s against GCP's 30s default, which cut them off as fake `502`s.

## Results

- **39/40 retrieval-scored cases hit (hit@k), 44/45 answers correct** in the
  historical evaluation. All three "the answer isn't in the documents" cases
  passed: the system said *I don't know* instead of hallucinating.
- **Previously deployed** on GKE Autopilot (with a Vercel mirror): ~10k
  chunks across four real filings (Berkshire Hathaway, JPMorgan, Microsoft,
  Costco).
- **Citations are non-negotiable** — an uncited answer is a failed answer by
  definition — and the system is wrapped as an MCP tool, so any agent can call
  it directly when the service is running.
- 2,866 lines of TypeScript, 77 commits, three weeks.

## What I'd do differently

The eval harness *is* the test suite — a deliberate call, but it means the
non-quality code paths (dashboard, ingestion) have no unit tests, and "0.97"
isn't reproducible from a fresh clone without re-running paid APIs. Next time
I'd commit each eval run's JSON artifact next to the change that produced it,
and add plain unit tests around the chunker and scorer — pure functions begging
for them.

Two things the cloud layer taught me the hard way: chasing a deprecation
warning, I swapped an Ingress annotation for a field the cluster had no
resource behind — and destroyed the load balancer; the *separately reserved*
static IP is what made recovery cheap. And a credential rotation failed
silently because the pod restarted before the Secret was replaced — `envFrom`
config is a snapshot at process start, not a live subscription. The autoscaler
is also still wrong: it watches CPU, but this service saturates on network I/O
while CPU idles — the honest fix is scaling on concurrent requests.
