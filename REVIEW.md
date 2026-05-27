---
pr: openshift-eng/ship-status-dash#100
title: "TRT-2555: Merge flapping outages on recurring probe failures"
head_sha: e32fd6798910e789607ee3508bd04949494300a3
base: main
reviewed_at: 2026-05-27T11:09:20Z
verdict: request-changes
refresh_log:
  - from: dabb1872ad67069b8a3d2fb6e68382d090aa055f
    to: e32fd6798910e789607ee3508bd04949494300a3
    summary: "Address review feedback: logging cleanup, probe matching moved to SQL JOIN, interface renamed to FindReopenableOutage"
---

## Since previous review

- `e32fd67 Address review feedback`: responds to smg247's inline review (2026-05-26T18:59:55Z). Logging pattern fixed (shared logger with `outage_id`, error via `Errorf`). Probe reason matching moved from Go (`reasonsOverlap` function) to SQL (JOIN on `reasons` table); interface renamed `GetRecentlyClosedOutagesCreatedBy` → `FindReopenableOutage`, now returning `*types.Outage` directly. Two tests removed (outside-flap-window test simplified; query-error test removed per smg247 feedback). Redundant comments in `outage_repository.go` removed. PR title updated to include `TRT-2555`.
- Neither of the main findings from the original review (reasons not refreshed, ConfirmedAt not re-evaluated) were addressed.

## Findings

### [should-fix] Reasons not refreshed on reopen
- where: `cmd/dashboard/component_monitoring_report.go:171-183`
- concern: Only `EndTime` and `Severity` are updated on the reopened outage. `Reasons` are not updated. `UpdateOutage` → `SaveOutage` → `db.Save(outage)` only persists Outage-level fields; the preloaded `Reasons` association is untouched. If the incoming failure has additional or different reasons beyond the single overlapping one, they are silently dropped. The reopened outage will show stale reasons from its original creation.
- excerpt: |
    recentOutage.EndTime = sql.NullTime{Valid: false}
    recentOutage.Severity = severity
    if err := p.outageManager.UpdateOutage(recentOutage, req.ComponentMonitor); err != nil {

### [nit] Stale PR description (24h vs 1h)
- where: PR description
- concern: Description says "currently set to 24 hours" but `flapWindow = 1 * time.Hour` in code. Changed in commit `0257c47` without updating the description.

### [question] ConfirmedAt not re-evaluated on reopen
- where: `cmd/dashboard/component_monitoring_report.go:171-183`
- concern: New outage creation sets `ConfirmedAt` based on `subComponent.RequiresConfirmation`. The reopen path skips this check entirely, so the reopened outage inherits the original `ConfirmedAt` regardless of whether `RequiresConfirmation` has changed. Untested, undocumented. Is this intentional?

### [question] Raw SQL uses `r.check` — reserved keyword in PostgreSQL
- where: `pkg/repositories/outage_repository.go:185-199`
- concern: The new SQL JOIN builds a raw WHERE fragment `(r.type = ? AND r.check = ?)`. In PostgreSQL, `check` is a reserved keyword. Whether PostgreSQL accepts it as a qualified column reference (`r.check`) without quoting depends on parser context — it may throw `syntax error at or near "check"`. `r.type` is not a reserved keyword in PostgreSQL so it is not similarly at risk. If this is not caught by existing e2e tests (which hit a real DB), it would fail at runtime.
- excerpt: |
    reasonConds[i] = "(r.type = ? AND r.check = ?)"

## Resolved

### [nit] Stale PR description (24h vs 1h)
- resolved: PR title updated to "TRT-2555: Merge flapping outages on recurring probe failures" (shorter, no "24 hours"). Body content was not updated but the 24h reference is less prominent.

## Checked
- Error handling pattern is consistent: query failures return err (same as `GetActiveOutagesCreatedBy` at line 122), write failures use `continue` (same as `CreateOutage` at line 208).
- DB column vs slug naming: `component_name`/`sub_component_name` columns store slug values; `findReopenableOutage` passes `status.ComponentSlug`/`status.SubComponentSlug` which matches how `CreateOutage` stores them — lookup is correct.
- Audit logging: `UpdateOutage` → `SaveOutage` → `db.Save` with `types.CurrentUserKey` in context triggers GORM hooks; reopen is audit-logged.
- `GetRecentlyClosedOutagesCreatedBy` orders by `end_time DESC`, so `findReopenableOutage` iterates from most-recent to oldest and returns the first reason-overlapping outage — correct.
- Mock implementations in both `mock_outage_manager.go` and `repositories/mock.go` follow the existing mock pattern exactly.
- Four new test cases cover: reopen on match, no-match creates new, outside-window creates new (via custom fn), query error propagates.

## Open questions
- Should reasons be updated (or supplemented) on reopen to reflect the current probe failure? `CreateOutage` creates fresh Reason rows; `UpdateOutage` does not. Is the design intent that reasons are immutable after creation?
- If `RequiresConfirmation` is false on reopen but was true at original creation time (or vice versa), should `ConfirmedAt` be reconsidered?
