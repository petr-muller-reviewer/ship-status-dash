---
pr: openshift-eng/ship-status-dash#104
title: "TRT-2435: Add threaded triage notes and outage links"
head_sha: e241ba364c94b0b5a540e696ef40a6851c06b212
base: main
reviewed_at: 2026-06-02T19:39:23Z
verdict: approve
---

## Summary

Replaces scalar `triage_notes *string` on `Outage` with two new tables (`TriageNote`, `OutageLink`). Three new protected API endpoints (POST note, POST link, DELETE link) with component-scoped auth. Slack thread replies for notes. Frontend threaded note display with compose, inline link management for admins. Migration drops old column and has cleanup logic for incomplete prior schemas.

## Findings

### [should-fix] Migration drop-and-recreate logic is a time bomb
- where: `cmd/migrate/main.go:328-347`
- concern: The migration drops and recreates `triage_notes`/`outage_links` tables if columns don't match a hardcoded allowlist. After data accumulates, a future schema change or GORM-internal column could trigger an unexpected `DROP TABLE`. Guard behind a one-time migration flag or remove after initial rollout.
- excerpt: |
    if db.Migrator().HasTable("outage_links") {
        var staleColCount int64
        if err = db.Raw("SELECT COUNT(*) FROM information_schema.columns WHERE table_schema = CURRENT_SCHEMA() AND table_name = 'outage_links' AND column_name NOT IN ('id','created_at','updated_at','deleted_at','outage_id','url','description','added_by')").Scan(&staleColCount).Error; err != nil {

### [should-fix] Fire-and-forget initial triage note silently loses user input
- where: `frontend/src/components/outage/actions/UpsertOutageModal.tsx:229-236`
- concern: Initial triage note posted fire-and-forget with `.catch(() => {})`. If it fails, user's note is silently discarded with no indication. Show a toast/snackbar on failure.
- excerpt: |
    fetch(addTriageNoteEndpoint(componentName, subComponentName, createdOutage.ID), {
      ...
    }).catch(() => {
      // Swallow: the outage was created successfully; a failed note is non-critical
    })

### [should-fix] No audit logging for triage notes and links
- where: `pkg/outage/outage_manager.go:194-222`, `pkg/repositories/outage_repository.go:252-275`
- concern: Project rules require outage modifications go through audit logging. Adding/deleting notes and links bypass `outage_audit_logs`. If intentional for sub-resources, document the decision.

### [nit] Triage notes and links not preloaded on list endpoints
- where: `pkg/repositories/outage_repository.go:104-140, 230`
- concern: `TriageNotes` and `Links` preloaded only in `GetOutageByID`, not in list queries. Likely intentional to avoid N+1 on lists. Worth a doc comment noting this is by design.

### [nit] Mock implementations don't support error injection
- where: `pkg/outage/mock_outage_manager.go:164-176`, `pkg/repositories/mock.go:198-210`
- concern: New mock methods always return nil. Existing pattern uses configurable error fields (e.g. `DeleteOutageError`). Should follow the same pattern.

### [nit] Handler boilerplate duplication
- where: `cmd/dashboard/handlers.go:488-734`
- concern: All three new handlers repeat ~30 lines of preamble (parse vars, auth check, component lookup, subcomponent lookup, authorization, scoped outage lookup). Same copy-paste as existing handlers. Tech debt worth extracting to a helper.

### [nit] Link error state not cleared on successful delete
- where: `frontend/src/components/outage/OutageDetailsPage.tsx:365-389`
- concern: `linkError` set on failed delete persists until next add attempt. Should clear on any successful operation.

### [nit] No delete confirmation for links
- where: `frontend/src/components/outage/OutageDetailsPage.tsx:611-619`
- concern: `handleDeleteLink` fires immediately on click with no confirmation.

## Checked

- Authorization checks consistent with existing handlers (component-scoped, `IsUserAuthorizedForComponent`).
- Outage lookups scoped by component/subcomponent slugs, preventing cross-component access.
- URL validation enforces http/https scheme backend; frontend has fallback regex.
- Removal of old `TriageNotes *string` from model, request types, Slack formatting, e2e tests is clean.
- Slack thread replies for notes log but don't fail API if Slack unavailable.
- Ctrl/Cmd+Enter keyboard shortcut for posting notes.
- GORM models have proper `outage_id` indexes.
- E2e tests updated correctly.
- Unused `getStringValue` helper removed from `slack_report.go`.

## Open questions

- Is lack of audit logging for notes and links intentional? If so, document it.
- What's the plan for migration cleanup logic after initial rollout? Remove in follow-up?
- Should initial triage note failure surface to the user?
