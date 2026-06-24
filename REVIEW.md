---
pr: openshift-eng/ship-status-dash#112
title: "TRT-2413: Add non-admin outage reporting"
head_sha: d2bf5543ed9edf7301adbb2d0e4018661e904eb1
base: main
reviewed_at: 2026-06-24T12:56:18Z
verdict: approve
refresh_log:
  - previous_sha: 24a52576e93045a572152722c71208fec2597d6a
    new_sha: d2bb7fee68725a61b8401103948250199e69fa12
    summary: "Address PR review feedback: auto-resolve moved inside CreateOutage tx, filtering reverted to repository layer with separate GetActiveSuspectedOutage* queries, pre-flight checks moved to handler, mock overridability added, endpoint renamed to /report-suspected, ConfirmedAt no longer set on community upgrade."
  - previous_sha: d2bb7fee68725a61b8401103948250199e69fa12
    new_sha: b7bf48bb99c9b28fbbd38af86de70f74d509e739
    summary: "Address additional PR review feedback: extracted inline request body struct to types.ReportSuspectedOutageRequest, removed leftover comment in handlers.go, removed already-applied added_by migration block from cmd/migrate/main.go, added API_ENDPOINTS.md entry. No active findings resolved."
  - previous_sha: b7bf48bb99c9b28fbbd38af86de70f74d509e739
    new_sha: d2bf5543ed9edf7301adbb2d0e4018661e904eb1
    summary: "Removed confirmed_at checks from all suspected outage queries (scope renamed excludeSuspected, simple severity != filter). StatusFromOutages updated: unconfirmed Degraded outages now treated as Degraded not Suspected. E2e test fixed. All CI green."
---

## Summary

Adds a community "down-detector" reporting system. Authenticated non-admin users can submit suspected outage reports. Reports accumulate per-user (unique DB index); when count reaches a configurable threshold, the suspected outage upgrades to Degraded and fires Slack. A background checker auto-resolves suspected outages with no new reports in 24h. Suspected outages are hidden from outage-list APIs via `excludeSuspected` scope (simple `severity != 'Suspected'` filter), and reflected in status endpoints via separate `GetActiveSuspectedOutage*` queries and a `SuspectedOutageInfo` field on `ComponentStatus`.

Since previous review (24a5257 → d2bb7fe):
- Auto-resolve of suspected outages on admin-create moved from handler layer into the `CreateOutage` DB transaction (`pkg/outage/outage_manager.go:719-735`); handler-level `resolveActiveSuspectedOutage` removed.
- Filtering reverted to repository layer: `excludeUnconfirmedSuspected` scope restored on `GetActiveOutagesForSubComponent`/`GetActiveOutagesForComponent`; replaced by dedicated `GetActiveSuspectedOutages` / `GetActiveSuspectedOutagesForComponent` queries for status endpoints.
- Pre-flight active-outage and duplicate-report checks moved from transaction to handler in `ReportSuspectedOutageJSON`, with mock overridability added to `MockOutageManager`.
- Endpoint renamed `/outages/report` → `/outages/report-suspected`; handler renamed `ReportOutageJSON` → `ReportSuspectedOutageJSON`.
- `ConfirmedAt` no longer set when community reports upgrade suspected → Degraded.
- CI e2e test failed on this commit (`ci/prow/e2e`, linked in openshift-ci bot comment 2026-06-23T21:35).

Since previous review (d2bb7fe → b7bf48bb):
- Inline request body struct extracted to `types.ReportSuspectedOutageRequest` in `pkg/types/api.go` (cleaner, testable, documented).
- Leftover dangling comment removed from `handlers.go:CreateOutageJSON`.
- Already-applied `added_by` column drop migration removed from `cmd/migrate/main.go`.
- `API_ENDPOINTS.md` entry added for the new `report-suspected` endpoint.
- No active findings addressed; CodeRabbit confirmed race-window → 500 finding is still present (re-flagged as duplicate).

Since previous review (b7bf48bb → d2bf554):
- `confirmed_at IS NULL` checks removed from all suspected outage queries in `outage_repository.go` and `outage_manager.go`. Scope renamed `excludeUnconfirmedSuspected` → `excludeSuspected` with simpler `severity != 'Suspected'` filter.
- `StatusFromOutages` updated in `pkg/types/status.go`: unconfirmed Degraded outages (community-reported that hit threshold) now treated as Degraded, not Suspected. Only unconfirmed non-Degraded outages show Suspected status.
- New unit test added for unconfirmed Degraded → Degraded status; existing test updated to remove `SeveritySuspected` from confirmed outages (since suspected outages are now filtered upstream). Loop micro-optimization: `confirmedOutages[1:]`.
- All CI green on `d2bf554` (unit, lint, images, e2e all passed).

## Findings

### [should-fix] Auto-resolve inside CreateOutage transaction swallows errors
- where: `pkg/outage/outage_manager.go:719-735`
- concern: On `GetActiveSuspectedOutages` failure the function returns `nil`, which commits the new confirmed outage while leaving suspected outages unresolved — a silent state inconsistency. On `SaveOutage` failure it logs and continues rather than rolling back. CodeRabbit flagged this. The entire point of moving auto-resolve inside the transaction was atomicity; swallowing errors defeats that.
- excerpt: |
    suspected, err := outageRepo.GetActiveSuspectedOutages(outage.ComponentName, outage.SubComponentName)
    if err != nil {
        m.logger.WithField("error", err).Warn("Failed to check for active suspected outages to resolve")
        return nil  // commits new outage without resolving suspected ones
    }
    ...
    if err := outageRepo.SaveOutage(&suspected[i], user); err != nil {
        m.logger.WithFields(...).Warn("Failed to auto-resolve suspected outage")
        // continues — does not roll back
    }

### [should-fix] Duplicate-report unique violation in race window returns HTTP 500
- where: `cmd/dashboard/handlers.go:1515-1556`, `pkg/outage/outage_manager.go:321-325`
- concern: Pre-flight check (`GetActiveSuspectedOutages` + iterate `Reports`) returns 409 for duplicate reports. But between the pre-flight and the `tx.Create(&report)` call, a concurrent identical request can slip through — the unique index on `(outage_id, user)` fires, the error is wrapped as "failed to create outage report", and the handler maps all `ReportSuspectedOutage` errors to 500. The previous code used `isUniqueViolation` + `ErrAlreadyReported` to handle this; both were removed. CodeRabbit flagged this.
- excerpt: |
    // handler pre-flight — not transactional:
    for _, r := range suspected[0].Reports {
        if r.User == activeUser {
            respondWithError(w, http.StatusConflict, "You have already reported this outage")
            return
        }
    }
    // transaction — unique violation returns 500:
    if err := tx.Create(&report).Error; err != nil {
        return fmt.Errorf("failed to create outage report: %w", err)  // was: check isUniqueViolation
    }

### [should-fix] Direct sentinel comparison instead of errors.Is()
- where: `pkg/outage/outage_manager.go:290,294`
- concern: `err != gorm.ErrRecordNotFound` / `err == gorm.ErrRecordNotFound` direct comparisons remain in `reportSuspectedOutageTx`. The PR adds `TranslateError: true` (now with an explanatory comment in main.go) specifically so sentinel errors are reliable — yet this code still uses `==`/`!=` instead of `errors.Is()`.
- excerpt: |
    if err != nil && err != gorm.ErrRecordNotFound {
        return fmt.Errorf("failed to query active suspected outages: %w", err)
    }
    if err == gorm.ErrRecordNotFound {

### [should-fix] OutageReport FK has no cascade, orphaned rows will accumulate
- where: `pkg/types/models.go:286-290`
- concern: No `gorm:"constraint:OnDelete:CASCADE"` on `OutageID`. GORM AutoMigrate creates `ON DELETE RESTRICT`. Outage uses soft-delete so hard FK violations won't fire, but OutageReport rows referencing soft-deleted outages accumulate with no cleanup path.
- excerpt: |
    type OutageReport struct {
        gorm.Model
        OutageID uint   `gorm:"column:outage_id;not null;uniqueIndex:idx_outage_report_user"`
        User     string `gorm:"column:user;not null;uniqueIndex:idx_outage_report_user"`
    }

### [nit] SuspectedOutageInfo duplicates Outage fields
- where: `pkg/types/status.go:32-38`
- concern: `SuspectedOutageInfo` is a manual projection of four fields already on `Outage` (`ID`, `Description`, `StartTime`) plus `ReportCount` (derivable from `len(Outage.Reports)`). `ComponentStatus.SuspectedOutage *Outage` would avoid a parallel type to maintain. Tradeoff: wider API surface vs. one less type.
- excerpt: |
    type SuspectedOutageInfo struct {
        OutageID    uint      `json:"outage_id"`
        ReportCount int64     `json:"report_count"`
        Description string    `json:"description,omitempty"`
        StartTime   time.Time `json:"start_time"`
    }

### [nit] No description length limit
- where: `cmd/dashboard/handlers.go:1501-1504`
- concern: Description is trimmed but not length-capped. An authenticated user can submit an arbitrarily large string stored in the DB description column.

### [nit] fetchData removal of useCallback is correct but fragile
- where: `frontend/src/components/sub-component/SubComponentDetails.tsx:247-317`
- concern: `fetchData` is a plain function with `outagesEndpoint` in the dep array. Works because URL params are stable, but fragile if any captured value becomes unstable.

### [should-fix] Full *types.Outage returned to non-admin callers on report-suspected response
- where: `cmd/dashboard/handlers.go:1550-1554`
- concern: The response to `POST /report-suspected` serializes the full `*types.Outage` object, which includes fields like `CreatedBy` (the username of whoever initiated the suspected outage — another user if reporting into an existing suspected outage) and potentially other internal fields. Relationships (`Reports`, `AuditLogs`, `SlackThreads`) are not preloaded in `reportSuspectedOutageTx` so they're empty in practice today, but the type contract invites future regressions. A narrow projection struct (similar to `SuspectedOutageInfo`) with `ID`, `ComponentName`, `SubComponentName`, `Severity`, `StartTime` is the safe choice. CodeRabbit flagged this.

### [nit] Loop variable r shadows *http.Request parameter
- where: `cmd/dashboard/handlers.go:1533`
- concern: `for _, r := range suspected[0].Reports` rebinds `r`, which is the handler's `*http.Request` parameter. Harmless today since `r` is unused inside the loop, but a footgun for future edits. Rename to `report`.
- excerpt: |
    for _, r := range suspected[0].Reports {  // r shadows *http.Request parameter
        if r.User == activeUser {

## Resolved

### [question] Auto-resolve fires only when ConfirmedAt.Valid
- resolution: Resolved in d2bb7fe. The handler-level `resolveActiveSuspectedOutage` (which was guarded by `if outage.ConfirmedAt.Valid`) was removed. Auto-resolve is now done unconditionally inside the `CreateOutage` DB transaction for every new outage creation.

### [question] MockOutageManager.GetActiveSuspectedOutages is not overridable
- resolution: Resolved in d2bb7fe. `GetActiveSuspectedOutagesFn` and `GetActiveSuspectedOutagesForComponentFn` fields added to `MockOutageManager`; used in the updated handler tests.

### [should-fix] GetActiveOutagesForComponent does not Preload("Reports")
- resolution: Resolved in d2bb7fe. Architecture reverted: `GetActiveOutagesForComponent` restores `excludeUnconfirmedSuspected` scope and no longer needs to preload `Reports`. Suspected outages are fetched separately via `GetActiveSuspectedOutagesForComponent` which does preload `Reports`.

### [question] ConfirmedAt no longer set when suspected upgrades to Degraded
- resolution: Answered by af1188d + d2bf554. The approach is intentional: `ConfirmedAt` is reserved for admin confirmation. All `confirmed_at IS NULL` checks were removed from suspected outage queries — the scope is now a simple `severity != 'Suspected'` filter. `StatusFromOutages` was updated to treat unconfirmed Degraded outages as Degraded (not Suspected), so community-upgraded outages display correctly. Unconfirmed non-Degraded outages (admin-created on `requires_confirmation` sub-components) still show as Suspected.

## Checked
- Transaction structure correct: Slack notification fires after commit, not inside it
- Unique partial index for one-active-suspected-per-subcomponent via raw SQL in migrate
- `excludeSuspected` scope (formerly `excludeUnconfirmedSuspected`) applied to `GetOutagesForSubComponent`, `GetOutagesForComponent`, `GetActiveOutagesForSubComponent`, `GetActiveOutagesForComponent`, and `GetOutagesDuring`
- Auth: endpoint is `protected: true`, no admin check needed by design
- `GetReportThreshold` method removed; threshold normalization moved to config load time in `loadAndValidateConfig` — simpler and ensures it's always in a valid state
- `SuspectedOutageExpiryChecker` interval changed 5min → 30min — sensible operational tweak
- Expiry checker unit tests still pass (interval is parameterized, not hardcoded)
- `SuspectedReportsBanner` switched from custom styled `Paper` to MUI `Alert` — visually cleaner, consistent with other alerts
- `hasUserReported` client-side state added to hide "Experiencing this?" button after submission within same page load — good UX
- `GetActiveSuspectedOutages` and `GetActiveSuspectedOutagesForComponent` both preload `Reports` — consistent
- E2e test updated for renamed endpoint and removed `ConfirmedAt.Valid` assertion; all existing subtests preserved
- `TranslateError: true` comment added in main.go explaining why it's required for `errors.Is` checks
- `confirmed_at IS NULL` removed from all suspected outage queries — consistent simplification; severity alone is the discriminator
- `StatusFromOutages` correctly distinguishes unconfirmed Degraded (community-upgraded, shows Degraded) from unconfirmed non-Degraded (admin-created on requires_confirmation sub-component, shows Suspected)
- New unit test `unconfirmed degraded outage shows degraded not suspected` covers the key semantic change
- All CI green on `d2bf554`: unit, lint, images, e2e

## Open questions
- Should `OutageReport` FK have `ON DELETE CASCADE` to prevent orphaned records when outages are soft-deleted?
- Is the `SuspectedOutageInfo` projection struct preferred for API surface control, or would reusing `*Outage` reduce type maintenance?
- Should the response to `POST /report-suspected` return a narrow projection rather than the full `*types.Outage`?
