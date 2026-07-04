# RESEARCH_NOTES

**Domain:** Database & Storage
**Upstream:** https://github.com/redis/redis
**Fork:** https://github.com/sureshsolanki-labs/redis
**Priority:** High
**Baseline date:** 2026-07-04

## Use case fit

In-memory KV/cache — reference for embeddings cache, rate limiting, session store patterns.

## Planned adaptation notes

Reference only. **NB: Redis 8+ is triple-licensed under RSALv2 + SSPLv1 + AGPLv3 — GitHub reports NOASSERTION. None of these are permissive licences. Any production adoption should evaluate `valkey-io/valkey` (the BSD-3-Clause community fork) instead. This is a deliberate deviation from the collection-wide permissive-only filter, admitted by explicit user decision.**

## Boundaries

- Advisory tier only unless explicitly upgraded via an approved gate.
- Do not conflate model output with sensor evidence — respect T3/T4/T5 evidence discipline.
- Do not enable Aadhaar/registry/beneficiary/payout paths from this repo.
- No server secrets or forbidden identity fields persisted from adaptation work here.

_This file is a research baseline. It is not a design decision, roadmap commitment, or claim of registry approval._
