---
status: draft
last_reviewed: 2026-07-12
---

# Wanderer documentation

Wanderer is a passive sovereignty-posture scanner: it observes what a
public-facing deployment exposes — TLS chains, egress destinations,
host configuration — and turns that into findings and DICTU scores you
can act on. This is the documentation set; the project-level
[`README`](../README.md) covers what Wanderer is and why it exists, and
spec-driven change proposals live in [`openspec/`](../openspec/).

Status: **draft**. These pages were reorganised into the handbook docs
contract and carry `status: draft` until each is reviewed on its own
merits.

## Start here

- [**Tutorial**](how-to/tutorial.md) — hands-on walkthrough. Run your
  first scan, read the output, understand what each finding means.

## How-to

- [**Operator guide**](how-to/operator.md) — install, flags, env vars,
  troubleshooting. The full configuration surface.
- [**Scheduling**](how-to/scheduling.md) — cron-driven scans inside
  `wanderer serve`, schedules file format, SIGHUP semantics.
- [**Releasing**](how-to/releasing.md) — cut a release and keep the
  downstream ExApp in sync.
- [**Wanderer in your pipeline**](how-to/action.md) — the GitHub Action
  (`action.yml`): inputs, outputs, and what it deliberately doesn't do.
- [**Feed Internet.nl results from CI**](how-to/internetnl-ci.md) —
  `internetnl submit` / `internetnl results --format findings` /
  `wanderer import internetnl`, and the exit code a CI step must check.

## Reference

- [**Roadmap**](reference/roadmap.yml) — the phases, the current one
  and what done means for it, as data.
- [**Findings reference**](reference/findings.md) — every ProbeID,
  severity, and attribute shape. Use this when interpreting output or
  when writing code that consumes findings.
- [**Assessor**](reference/assessor.md) — how DICTU scores are produced
  from findings, how to read an Assessment, and how to extend the rule
  set.
- [**Exporters**](reference/exporters.md) — CSV and JSONL export from
  the local store, with composable selectors.
- [**MCP server**](reference/mcp.md) — drive scans and read findings
  from Claude Code or Claude Desktop via the Model Context Protocol.
- [**Drift**](reference/drift.md) — what counts as posture drift between
  two scans, the rule set, the `wanderer diff` CLI.
- [**Egress**](reference/egress.md) — what the egress probe catches and
  misses, the redaction guarantee, classifier rules.
- [**Observability**](reference/observability.md) — logs, Prometheus
  metrics, OpenTelemetry (deferred).
- [**Accessibility gate**](reference/accessibility.md) — what the
  axe-core check in the Playwright suite proves, and what it doesn't.

## Explanation

- [**Status, December 2026**](explanation/status-2026-12.md) — what
  works, what is half-built and what is rotting, measured on 2026-12-04.
- [**Vision for the January 2027 demo**](explanation/vision-2027-01-demo.md)
  — the organisation as a map: a proposal, with milestones and open
  questions.
- [**Architecture**](explanation/architecture.md) — how the components
  fit together, key design decisions, how to add a probe.
- [**Agent**](explanation/agent.md) — `wanderer agent` host-side
  inspectors, config, least-privilege user setup, HMAC remote transport.
- [**Accountability: the passive ceiling**](explanation/accountability-boundaries.md)
  — RDAP fields we wish existed, and why the `.nl` registrant/expiry
  questions are structurally n.v.t. rather than a scanner gap.
- [**Permanent non-goals: what Wanderer will never probe itself**](explanation/internetnl-non-goals.md)
  — why DNSSEC, SPF/DKIM/DMARC, STARTTLS/DANE, IPv6, RPKI and TLS
  grading are delegated to Internet.nl for good, not deferred.
- [**Maintainability**](explanation/maintainability.md) — single entry
  point for contributors: CHANGELOG, ADRs, API stability, testing
  baseline, dependency policy, commit style.
- [**Architecture Decision Records**](explanation/adr/README.md) — the
  decisions that shape the project, append-only.
