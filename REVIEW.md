---
pr: openshift-eng/ship-status-dash#169
title: "TRT-2955: Add a Jira Probe to allow for `trt-incident` cards to have matching outages"
head_sha: 5760f92289d73f81cff7e604216c2130e8ea72ca
base: main
reviewed_at: 2026-09-23T14:25:09Z
verdict: request-changes
---

# Review

## Verdict

Request changes: the new Jira severity setting accepts invalid values, which lets a configuration typo silently prevent Jira matches from producing outages. The behavior and coverage are otherwise solid, but configuration validation must reject values that cannot be translated into a report status.

## What this PR does

- Adds an anonymous, paginated Jira JQL prober that reports matching issues as Jira reasons and links.
- Schedules individual component-monitor entries at an optional slower cadence rather than probing every entry on every tick.
- Adds per-reason outage handling, so individual Jira issues create, update, and resolve their own outages.
- Adds reported-link normalization and reconciliation, plus a dashboard option to keep selected sub-component outages out of the main outage well.

## Findings

### [should-fix] Reject unsupported Jira severities during configuration load
- where: `cmd/component-monitor/main.go:170-180`
- excerpt: |
    if component.JiraMonitor != nil {
        if strings.TrimSpace(component.JiraMonitor.URL) == "" {
            return nil, fmt.Errorf("url is required for jira_monitor on component %s/%s", component.ComponentSlug, component.SubComponentSlug)
        }
        if _, ok := utils.ParseHTTPURL(component.JiraMonitor.URL); !ok {
            return nil, fmt.Errorf("url must be a valid URL for jira_monitor on component %s/%s, got: %s", component.ComponentSlug, component.SubComponentSlug, component.JiraMonitor.URL)
        }
        if strings.TrimSpace(component.JiraMonitor.JQL) == "" {
            return nil, fmt.Errorf("jql is required for jira_monitor on component %s/%s", component.ComponentSlug, component.SubComponentSlug)
        }
    }
- concern: `JiraMonitor.Severity` is new configuration input but is never checked with `types.IsValidSeverity`. A non-empty typo reaches `NewJiraProber`, `ToStatus()` returns `Status("Invalid")`, and the dashboard drops the report because it cannot map that status back to a severity. Reject invalid values during config loading, and add a test, so an operator gets a clear startup/reload error instead of silently missing matching-incident outages.

### [should-fix] Document the new per-reason outage setting in the root configuration overview
- where: `README.md:37-39`
- excerpt: |
    ## Configuration

    The dashboard reads component definitions and settings from a YAML config file (synced from openshift/release via git-sync in production). This includes component owners, monitoring config, and `trusted_delegators` for delegated write authorization. Set `exclude_from_main_outage_well: true` on a sub-component to keep it out of the home-page In Outage well and the ship-logo fire indicator. See [API_ENDPOINTS.md](API_ENDPOINTS.md) for endpoint details.
- concern: The PR introduces `monitoring.outage_per_reason`, a dashboard configuration option with materially different outage lifecycle behavior, but the root configuration overview documents only the other new setting. Add a short description here, with the detailed component-monitor document as the reference, so production configuration authors can discover the option.

## Checked

- Jira searches are unauthenticated, URL-encoded, paginated, bounded, and return only issue summaries and browse links.
- Scheduled probes record successful collection at cycle start, skip empty reports, and preserve the configured cadence for long-running probes.
- Per-reason creation, resolution, reopening, link backfill, and duplicate prevention are covered by unit and e2e tests.
- The new public report fields remain protected by the existing component-monitor authentication and ownership validation.
- `go test -mod=vendor ./cmd/component-monitor ./cmd/dashboard ./pkg/types ./pkg/utils` passed.
- Existing PR unit, lint, e2e, image, and MCP checks are passing.

## Open questions

- None.
