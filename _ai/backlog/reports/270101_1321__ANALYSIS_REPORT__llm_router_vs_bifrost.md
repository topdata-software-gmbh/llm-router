---
filename: "_ai/backlog/reports/270101_1321__ANALYSIS_REPORT__llm_router_vs_bifrost.md"
title: "Analysis: llm-router vs Bifrost AI Gateway"
createdAt: 2027-01-01 13:21
updatedAt: 2027-01-01 13:21
project: "llm-router"
status: complete
tags: [analysis, research, llm-router, bifrost, gateway, architecture]
documentType: ANALYSIS_REPORT
---

# Analysis Report: llm-router vs Bifrost AI Gateway

## Executive Summary

`llm-router` is a purpose-resolution directory, not an inference proxy: it maps
`project:job` purposes to provider/model chains and returns connection specs,
including provider API keys, to clients. Bifrost is a full AI gateway that
already covers that directory role in its Apache-2.0 OSS edition, plus retries,
fallbacks, observability, budgets, virtual keys, an MCP gateway, and a web UI.
Bifrost Enterprise adds SSO/OIDC, audit, guardrails, HA/clustering, adaptive
routing, and VPC features that `llm-router` does not provide either.

Recommendation: use Bifrost OSS as the inference gateway and keep `llm-router`
only as a thin purpose/IAM facade while the `topdata-iam` integration remains
valuable. Make Bifrost own upstream provider credentials, models, retries,
fallbacks, observability, and budgets. Do not buy Bifrost Enterprise yet, and do
not run two independent control planes that both own provider credentials and
routing chains.

## Scope

- `/topdata/llm-router` source, README, and local SQLite data.
- `/home/marc/Syncthing/git-digester-repos/maximhq-bifrost` README and key docs
  for OSS/Enterprise features, aliases, routers, fallbacks, virtual keys, and
  authentication.
- Fleet consumers and references under `/topdata` and `/home/marc/devel`.
- Enterprise-tier decision question raised in the session.
- Not included: live deployment validation, Bifrost Enterprise pricing, or
  implementation of a migration.

## Methodology

- Read `llm-router` server/client source and README.
- Inspected local `llm_router.db` schema and active rows read-only.
- Reviewed Bifrost docs for aliases, routers, fallbacks, virtual keys, auth, and
  Enterprise features.
- Searched local repositories for `llm_router`/`llm-router` consumers and read
  the relevant integration points.
- Compared current/future requirements against OSS vs Enterprise capability
  boundaries. No code was changed and no tests were run for this analysis.

## Findings

### Current State

- `llm-router` explicitly describes itself as a directory, **not** a proxy;
  inference stays external (`README.md:3-5`).
- Core data model: `Provider`, `Model`, and `Assignment`; assignments store an
  ordered chain as JSON text (`src/llm_router/models.py:11-15`,
  `src/llm_router/models.py:54`).
- Resolution returns `{provider, model, base_url, api_key}` so raw provider
  credentials are delivered to consumers (`src/llm_router/core/resolve.py:30`,
  `src/llm_router/core/resolve.py:50`). Client `ModelConfig` includes `api_key`
  (`src/llm_router_client/client.py:26-34`).
- It has IAM-backed Bearer JWT authentication for reads/writes
  (`README.md:105-119`, `src/llm_router/iam_deps.py`), MCP resolution tools
  (`README.md:75-81`), and a client-side fallback walker
  (`src/llm_router_client/fallback.py:3-30`).
- Local `src/llm_router.db` contains 14 active assignments across `digester:*`,
  `super-bin:*`, `acp:*`, `git-digest:digest`, and `ai-portfolio:*`. All are
  single-model chains; no active assignment currently has fallbacks.
- Confirmed real consumers/links:
  - `digester`: direct `llm-router`/`llm_router_client` dependency
    (`/home/marc/devel/digester/pyproject.toml:20,70`,
    `src/config.py:92-155`).
  - `sb`/super-bin: optional `--router` path through
    `llm_router_client.resolve_chain` (`/home/marc/devel/sb/src/sb/core/llm_client.py:157-195`).
  - `topfeed-generator`: purpose routing through `llm-router`, recorded in ADR
    `_ai/technical_decisions/ADR__261102-7__llm-access-via-purpose-routing.md`
    and `src/topfeed_generator/adapters/llm/router.py`.
  - `topdata-tools`: shared lazy bridge in
    `/topdata/topdata-tools/src/topdata_plumbing/llm/router.py`, plus service
    registry, mproc, docs, and tests.
  - Service/ops integration: topdata-iam seed/grant configuration, service
    start page, port map, and `topdata-mailout` references.
  - `llm-router-web` is a separate management UI for the config plane; the
    `llm-router-client` sibling repo is currently only a stub scaffold.
- Bifrost OSS already provides the core overlap: model catalog, model routers /
  aliases, virtual keys, provider fallback, retries, budgeting, observability,
  MCP gateway, web UI, and OpenAI-compatible drop-in API
  (`maximhq-bifrost/README.md:111-140`).
- Bifrost model aliasing is static per provider key or dynamic through
  conditional model routers (`docs/providers/aliasing-models.mdx:2-24`,
  `docs/providers/aliasing-models.mdx:240-260`).
- Bifrost gateway retries/fallbacks are server-side, including key rotation and
  per-provider retry budgets (`docs/features/retries-and-fallbacks.mdx:2-3`,
  `docs/features/retries-and-fallbacks.mdx:279-307`,
  `docs/features/retries-and-fallbacks.mdx:407-449`).
- Bifrost OSS inference auth uses virtual keys; IdP token authentication is an
  Enterprise capability (`docs/features/governance/virtual-keys.mdx:21`,
  `docs/features/governance/virtual-keys.mdx:1059-1060`).
- Bifrost Enterprise is a strict superset of OSS and adds HA clustering,
  adaptive routing, identity federation, RBAC, audit-grade logging, guardrails,
  VPC deployment, etc. (`docs/enterprise/overview.mdx:7-24`).

### Identified Issues and Architectural Limitations

1. **Overlapping roles.** Once Bifrost is in use, running `llm-router` as a
   second provider/model/routing authority duplicates credentials and routing
   policy, increasing drift and operational risk.
2. **Credential exposure.** `llm-router` hands upstream provider API keys to
   clients; Bifrost keeps upstream keys behind the gateway and issues scoped
   virtual keys.
3. **Missing gateway features.** `llm-router` has client-side retry/fallback
   only; it does not provide centralized retries, key rotation, observability,
   budgets/rate limits, protocol normalization, or an inference proxy.
4. **Not a drop-in for purpose semantics and IAM.** Bifrost has no first-class
   `purpose → chain` table/`resolve_purpose` RPC; purposes must be represented
   as model names/aliases/routers. OSS also lacks native `topdata-iam` JWT auth.
5. **Fleet coupling.** Removing `llm-router` touches multiple applications,
   shared `topdata-tools`, IAM service registration, and operational inventory.
6. **Enterprise open-core boundary.** Bifrost Enterprise is not required for
   current core features, but SSO/OIDC, HA, audit, and guardrails are paid-tier
   capabilities. Self-building a full gateway to avoid that boundary would
   trade licensing cost for substantially higher maintenance and security cost.

## Options & Alternatives

### Option A: Keep `llm-router` standalone

Keep the current small home-LAN directory and client-side fallback model; do not
use Bifrost for fleet inference.

- **Pros:** Already works, native topdata-iam auth, tiny footprint, full code
  ownership, no gateway in the inference path.
- **Cons:** Raw provider keys at clients; no proxy-level retries/observability/
  budgets; ongoing ownership of provider changes; no Enterprise capabilities.

### Option B: Replace `llm-router` wholesale with Bifrost

Move all purposes, providers, and consumers directly to Bifrost; retire
`llm-router`, `llm-router-web`, and client library.

- **Pros:** One gateway/control plane; central credentials; built-in routing,
  fallback, observability, budgets, UI, and MCP tooling.
- **Cons:** Biggest cutover; topdata-iam auth and purpose semantics need glue;
  changes across digester, sb, topfeed-generator, topdata-tools, and ops;
  Bifrost becomes a hard runtime dependency.

### Option C: Bifrost OSS gateway + thin `llm-router` facade (recommended)

Bifrost owns upstream credentials and inference routing. `llm-router` keeps
only purpose/IAM semantics and resolves purposes to Bifrost base URL + model +
virtual key.

- **Pros:** Preserves existing consumers and fail-closed IAM enforcement; removes
  raw upstream-key exposure; gets Bifrost OSS gateway features incrementally;
  avoids premature Enterprise purchase; later removable once IAM/purpose
  mapping is solved elsewhere; flexibility to map purposes via llm-router or
  Bifrost routers.
- **Cons:** Additional hop/service remains until fully consolidated; need to
  migrate credentials and update llm-router provider/assignment rows; still
  need a plan for eventual IAM/purpose integration or Enterprise evaluation.

### Option D: Buy Bifrost Enterprise immediately

Use Enterprise SSO/OIDC, audit, guardrails, clustering, etc.

- **Pros:** Native IdP auth and enterprise operations; no thin IAM shim needed.
- **Cons:** Unnecessary cost/complexity if those features are not needed now;
  pricing and lock-in need evaluation first.

## Recommendations

Recommend **Option C**:

1. Make Bifrost OSS the owner of provider credentials, model definitions,
   retries/fallbacks, logging/observability, budgets, and inference routing.
2. Reduce `llm-router` to a thin purpose/IAM facade:
   - provider points at Bifrost with a virtual key;
   - assignment resolves purpose to Bifrost model name/alias;
   - upstream provider keys are removed from `llm-router`.
3. Keep consumer integrations stable initially; migrate purpose mapping into
   Bifrost routers later if/when topdata-iam auth is handled by a proxy or
   Enterprise OIDC.
4. Defer the Bifrost Enterprise decision until a concrete need appears for
   SSO/OIDC, audit, guardrails, HA/clustering, or VPC. Do not self-build those
   features merely to avoid an Enterprise tier.
5. Retire `llm-router-web` and the stub `llm-router-client` once the facade is
   reduced and the management UI moves to Bifrost.

Justification: Bifrost OSS already supersedes the parts of `llm-router` that are
generic infrastructure, while the remaining `topdata-iam`/purpose layer is
small, differentiated, and already integrated. This path gives the gateway
benefits and removes credential leakage without forcing a risky big-bang
migration or an Enterprise purchase before requirements justify it.

Estimated complexity: **Medium** for Option C (credential/provider migration,
consumer cutover, thin facade changes, ops/IAM cleanup); **High** for full
Option B across the fleet.

## Risks & Trade-offs

- **Single point of failure:** Bifrost becomes the inference path; OSS is
  effectively single-node and HA/clustering is Enterprise. Home-LAN downtime
  affects all inference through the gateway.
- **Auth gap:** OSS virtual keys are not native `topdata-iam` JWTs. Keeping the
  facade preserves IAM verification only at resolution time; virtual keys must
  be scoped and rotated properly.
- **Purpose mapping drift:** Purpose names and Bifrost aliases/routers can drift
  unless ownership is explicit; document whether `llm-router` or Bifrost is the
  source of truth for each mapping.
- **Open-core boundary:** Future needs for OIDC/audit/HA/guardrails may require
  Enterprise licensing or forking/maintaining features. Bifrost is Apache-2.0
  and config.json/OpenAI-compatible, which limits lock-in, but does not remove
  maintenance cost if forked.
- **Migration scope:** `topdata-tools`, digester, sb, topfeed-generator, IAM
  seed/registry, mproc, start page, and port map all need coordinated updates if
  `llm-router` is eventually removed.
- **No live validation yet:** This analysis did not test Bifrost routing of
  colon-namespaced purposes or a full cutover.

## Next Steps

1. Prototype Option C on one consumer (prefer `digester` or `sb`): configure
   Bifrost OSS provider(s), create a virtual key, point one llm-router purpose
   at Bifrost, and verify inference + IAM resolution.
2. Decide virtual-key granularity and model/purpose naming scheme; validate
   Bifrost router/alias behavior with existing purpose names.
3. Inventory all active provider credentials and consumers before moving keys;
   remove upstream keys from `llm-router` only after parity is verified.
4. Document the target state and retirement criteria for `llm-router`,
   `llm-router-web`, `llm-router-client`, and `topdata_plumbing.llm.router`.
5. Re-evaluate Bifrost Enterprise only when a concrete requirement (OIDC/SSO,
   audit, guardrails, HA/clustering, or VPC) is scheduled.
