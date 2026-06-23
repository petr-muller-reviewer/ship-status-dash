---
pr: openshift-eng/ship-status-dash#118
title: "TRT-2666: chai-bot outage creation"
head_sha: ed90d96e229fd3444591086ffbd68e7492e931bd
base: main
reviewed_at: 2026-06-23T23:18:38Z
verdict: needs-discussion
---

## Summary

Design doc for enabling chai-bot to create and manage outages in the SHIP Status Dashboard via MCP tools. Covers dual-ingress auth model, three design problems (SA authentication, user authorization, SA CRUD access), chosen solutions, phased implementation plan, and test plan.

## Findings

### [blocking] Chosen solution is functionally identical to the explicitly discarded Option D
- where: `docs/plans/trt-2666-chaibot-creates-outages.md:265-318`
- concern: The design rejects "Trust chai-bot entirely" (Option D, Problem 2) as violating "the principle that the system of record should enforce its own access control." The chosen approach — SA as owner on all components + client-side maintainer-list check — achieves exactly that: the dashboard trusts chai-bot's SA unconditionally on every component, and the only human-user authorization check lives in chai-bot's client-side logic. If chai-bot is compromised, misconfigured, or the MCP endpoint is called directly (it remains unauthenticated), any write succeeds with no server-side user-authorization gate.
- excerpt: |
    the dashboard trusts chai-bot to have performed the maintainer check before creating the outage.

### [blocking] Bot-initiated severity constraint has no server-side enforcement path
- where: `docs/plans/trt-2666-chaibot-creates-outages.md:411-416`
- concern: The design requires bot-initiated outages to be forced to `Suspected` with `ConfirmedAt = null`, and the test table says "Rejected or forced to Suspected" when the SA sends `severity=Down`. But the implementation extends the existing `CreateOutageJSON` handler, which accepts any caller-supplied severity. The design doesn't specify where this constraint is enforced (MCP tool = client-side bypassable; handler = needs caller identity check; separate endpoint = rejected in Problem 3). The design noted the tradeoff when discarding dedicated-endpoint option: "removes the ability to enforce different constraints on bot actions" — then chose the option that has exactly this problem.
- excerpt: |
    force severity to `Suspected` and `ConfirmedAt` to null

### [should-fix] MCP endpoint remains unauthenticated for write tools with no documented network controls
- where: `docs/plans/trt-2666-chaibot-creates-outages.md:139-187`
- concern: All three outer-auth options were struck through. The design relies solely on the inner SA token but the MCP endpoint at `mcp.ship-status.ci.openshift.org` is still publicly reachable. Any party who discovers the URL can invoke `create_outage`/`resolve_outage` and the SA token will be used. The design dismisses this without documenting what network policy restricts access, leaving the security assumption undocumented and unverifiable.
- excerpt: |
    The current MCP endpoint is unauthenticated. For write operations, the MCP server authenticates to the dashboard API via oauth-proxy using a service account Bearer token

### [should-fix] Bot-initiated outage resolution lifecycle is unspecified
- where: `docs/plans/trt-2666-chaibot-creates-outages.md:339-346`
- concern: The design describes detection and `Suspected` outage creation, and lists `resolve_outage` as an MCP tool, but never specifies the recovery signal: no re-probe threshold, polling interval, TTL/expiry, or watchdog mechanism. A transient blip creates a `Suspected` outage that remains open indefinitely because chai-bot has no described path to detect recovery.
- excerpt: |
    Chai-bot detects an issue on its own
    ...
    Outage is created as unconfirmed with severity `Suspected`

### [should-fix] Duplicate detection is check-then-act with no database-level uniqueness guard
- where: `docs/plans/trt-2666-chaibot-creates-outages.md:417-421`
- concern: "Check for existing active outages on the same sub-component before creating" is a TOCTOU pattern. Two concurrent bot-triggered `create_outage` calls can both read "no active outage" before either commits, creating duplicates. The test table implies server-side enforcement ("Returns existing outage, no duplicate created") but no server-side implementation point is described in the plan. No database-level uniqueness constraint is mentioned.
- excerpt: |
    Check for existing active outages on the same sub-component before creating.

### [should-fix] MCP auth plumbing described as existing; README marks it as future work
- where: `docs/plans/trt-2666-chaibot-creates-outages.md:396-399`
- concern: The design says "The MCP server already has plumbing for authenticated writes: `SHIP_STATUS_AUTH_TOKEN_FILE` for the SA Bearer token and `SHIP_STATUS_PROTECTED_API_URL`". `cmd/dashboard/README.md` describes these as "(future)" work. Implementers who take the design doc at face value may skip wiring these up.
- excerpt: |
    The MCP server already has plumbing for authenticated writes: `SHIP_STATUS_AUTH_TOKEN_FILE` for the SA Bearer token and `SHIP_STATUS_PROTECTED_API_URL` pointing at the oauth-proxy on `127.0.0.1:8443`.

### [nit] Pod described as three containers; README says two (MCP is optional sidecar)
- where: `docs/plans/trt-2666-chaibot-creates-outages.md:26`
- concern: Design says "The pod runs three containers: the dashboard (port 8080) and two sidecar containers -- an oauth-proxy (port 8443) and the MCP server." `cmd/dashboard/README.md` says the base pod has two containers; MCP is an optional sidecar.
- excerpt: |
    The pod runs three containers: the dashboard (port 8080) and two sidecar containers -- an oauth-proxy (port 8443) and the MCP server.

### [question] Maintainer-list endpoint behavior for service_account and user owner entries is unspecified
- where: `docs/plans/trt-2666-chaibot-creates-outages.md:388-392`
- concern: The design says expand `rover_group` owners via `GetGroupMembers`. The `Owner` struct has three fields: `rover_group`, `user`, `service_account`. If non-`rover_group` entries (including chai-bot's SA, present on every component) are not explicitly filtered, they appear in every maintainer list — and OrgData Kerberos-uid lookup will never match an SA string, silently breaking the authorization check.
- excerpt: |
    Expand each component's `rover_group` owners via `GroupMembershipCache.GetGroupMembers` and return the list of individual users authorized to manage the component

## Checked
- `IsUserAuthorizedForComponent` in `handlers.go` confirmed to not check `ServiceAccount` — design description is accurate
- `ValidateRequest` SA check in `component_monitoring_report.go` is a method, not standalone function — design description is accurate in substance
- `GroupMembershipCache.GetGroupMembers` exists in `pkg/auth/groups.go:89` — design claim is correct
- Group cache reload triggered by config file changes, re-querying OpenShift API — design description is accurate
- Options analysis for all three problems is internally consistent and covers the realistic design space
- Test plan tables cover the expected happy path and error cases

## Open questions
- The on-behalf-of delegation pattern (Option A, Problem 2, struck through) was discarded before the inner-layer auth problem was resolved. Now that the SA Bearer token via oauth-proxy is the chosen inner-layer auth, is there a reason not to reconsider it? It would keep user authorization in the system of record.
- Where exactly does the server enforce `Suspected`-only for bot-initiated outages? MCP tool, handler, or new endpoint?
- What network policy (if any) restricts access to the public MCP endpoint? Is this documented somewhere?
- For bot-initiated outages: what signal triggers `resolve_outage`? Is re-probe based recovery in scope for this design?
- Should chai-bot's SA be a global/wildcard owner rather than enumerated per component, to avoid per-component toil for all future components?
