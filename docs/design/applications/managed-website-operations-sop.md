# SOMS Managed Website — expected-behavior SOP

**Status: design walkthrough, not instructions for a live system.** Companion to the [ratified SOMS NOC design](email-domain-agent-work-package.md) and [Hosted Website Integrity rollout](hosted-website-integrity-rollout.md). “Run”, “send”, and “create” describe expected behavior after the relevant feature and permissions are enabled. The collection-only pilot records checks and alert matches but sends no notifications and opens no tickets automatically. No automated fixes are in scope.

## 1. Enroll and open a website

An authorized NOC operator selects the company and site in SOMS, then records the approved public URLs, expected redirects and content, hosting and backup sources, check schedules, and responsible human owner. Verify the site-to-company link before saving. Configure and test alert thresholds and allowed destinations separately from check schedules. A disabled delivery rule does not disable collection.

The site view shows **current observed status**, **Monitoring History**, **Daily Backup History**, and authorized **related tickets**. Each saved result has timestamp, source, scope, outcome, and a durable link. Use consistent time zones for display; keep original timestamps. Staff can filter by site, date and outcome; the NOC agent answers from the same evidence with source links.

## 2. Perform a nightly backup and verify coverage — NOC

1. The approved hosting backup system runs nightly against the site files and database, writing dated copies to a separate approved storage destination. SOMS records the outcome from the backup system; the NOC agent does not perform the backup.
2. Record expected and actual run time, file and database coverage, the off-host copy confirmation, finish state, and backup reference. Mark complete only when both components and the expected copy are confirmed. Distinguish partial, failed, missed, and unknown. A files-only backup is partial.
3. Show the last successful backup separately from the last verified isolated restore. A successful job is not a tested restore. An approved technician tests a restore off production and records the restored scope and successful validation.
4. For a failure, missed run, or stale backup, preserve the history and show the last verified coverage. When an approved alert rule matches, log the alert and deliver only if enabled. A NOC operator can open or attach a **Backup** or **Restore** work item. Never overwrite or restore production from a check, alert, or ticket alone.

## 3. Monitor public availability and host/HTTP changes — NOC

1. An external check runs every **15 minutes**. Record the HTTP result, timing, redirect chain and final URL, and whether the response matches expected content. A maintenance page returning HTTP 200 is not healthy. If the check itself doesn't run, record unknown rather than inferring uptime or downtime.
2. At least daily, record public and mail DNS changes and compare dated public captures. Track material changes such as unexpected destination, host or DNS answer, significant HTTP response change, or visible content change. Use host-side evidence only where separately authorized. Distinguish changes from a partial capture or unexecuted check. Public replay is not a restorable backup.
3. A confirmed outage can raise an availability alert under the configured rule. Group repeat failures in one episode; record first observed failure and verified recovery, not an exact inferred onset. Keep every underlying result. Provide **Set Up Monitor**, **Respond to Monitor**, and **Update DNS** work types; approval and execution are separate from ticket creation.

## 4. Review suspicious website changes — SOC

1. An unexpected redirect, visible spam, scanner finding, or unexplained file change is a **security indicator**, not confirmed malware. Preserve the associated response, capture or restricted finding and compare it with the last usable baseline and available approved change records.
2. Raise a security alert under the approved rule. If its delivery is enabled, send it only to the configured authorized channel(s) and audience. Link to the restricted evidence rather than posting it to a broad channel. In collection-only mode, record the indicator and rule match; send nothing.
3. SOC reviews the evidence and, if available, brackets the finding between the last snapshot where it was absent and the first where it was present. Note coverage gaps and any corroborating host logs. A human decides what further investigation or cleanup is warranted. No agent deletes files, changes DNS, or restores production.

## 5. Create or add to a WAYWO ticket — authorized staff

From a saved check, backup, capture, or authorized finding, choose **Create WAYWO Ticket** or **Add to Existing Ticket**. Preview the company, site, type, short factual summary, and scope-checked source link. Prefer the existing ticket for the same issue. WAYWO owns work and approvals; original observations stay in SOMS. Ticket types: **Backup**, **Restore**, **Update DNS**, **Set Up Monitor**, **Respond to Monitor**, and **Website Security Review**. A ticket is a request for work, not authority to make the change.

## Walkthroughs for acceptance

| Scenario | Expected result |
| --- | --- |
| Files and database backup complete off-host; no restore test | Record completed backup and show “restore not verified.” |
| Files backed up; database missing | Record a partial backup; don't show full coverage. |
| Homepage returns 200 with a maintenance page | Record availability failure; preserve the response and group repeat failures. |
| Daily capture misses the relevant page | Record partial or unknown review, not “unchanged.” |
| A page redirects unexpectedly or visibly contains spam | Preserve what was observed, let SOC review, and only deliver the approved alert when enabled. |
| Operator wants a DNS update or a restore | Create or append a WAYWO ticket with a source reference; nothing runs from the ticket alone. |
| Operator asks what happened last night | Return the checks, backup status and restore evidence with links and gaps. |
