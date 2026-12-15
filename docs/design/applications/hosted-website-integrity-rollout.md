# SOMS SOC — Hosted Website Integrity rollout

Status: proposed rollout plan, not a production activation. The ratified [public-facing monitoring plan](email-domain-agent-work-package.md) is unchanged. Apply only to authorized Traxler-hosted WordPress sites; authorized read-only inventory may run against production, and the first restore exercise is on an isolated staging site. This plan does not itself authorize installing tools, changing a production schedule, or restoring over Zero/Six production.

## Agent naming key

- **MOMS Marketing Manager:** Website and SEO questions; can request only approved cross-department summaries.
- **SOMS NOC Agent:** Infrastructure operations, public monitoring, hosting status and backup coverage.
- **SOMS SOC Agent:** Website integrity, restricted security findings and incident review.

**MOMS and SOMS are applications, not agent names.** The two initial read-only routes are **MOMS Marketing Manager → SOMS NOC Agent** for **Backup Coverage** and **Website Uptime**. Both default to off. Neither calls the SOMS SOC Agent. All three are defined roles, not proof of deployment.

## Tools and owners

| Tool | Job | Owner |
| --- | --- | --- |
| [Wordfence Scan](https://www.wordfence.com/help/scan/) | Scheduled malware and file scans. Retain scan time, health and findings; no automatic file repair or deletion in this pilot. Verify installed tools and plan-specific scheduling before adding anything. | SOMS SOC |
| [WP Activity Log with Melapress File Monitor](https://melapress.com/support/kb/wp-activity-log-wordpress-files-changes-warning-activity-logs/) | Record supported WordPress administrative and file-change events. Verify coverage for changes made outside WordPress rather than assuming it. | SOMS SOC |
| [Off-host syslog](https://melapress.com/support/kb/wp-activity-log-mirror-wordpress-activity-log-syslog/) | Receive the activity log in a Traxler-controlled, access-restricted collector. Confirm plugin edition, transport and recording before purchase or rollout; use a protected transport or network path. Preserve server-side hosting logs as independent evidence. | SOMS SOC |
| Existing hosting backup tool, if verified | Back up files and database nightly to separate Traxler-controlled storage. Record completion, artifact location, retention and latest successful isolated restore test. Prefer existing cPanel/hosting backup capability if adequate; do not install a redundant backup plugin by default. | SOMS NOC |
| Host-side integrity monitoring, if needed | Cover important changes the WordPress plugin misses. Select the mechanism after staging tests and host access review; don't infer that plugin events are complete or identify the actor. | SOMS SOC |
| SOMS Check History and restricted SOC review | Correlate backup timestamps, scan findings, file changes and public observations by site. Raw security evidence stays restricted to SOC. WAYWO remains a manual create/link option for authorized staff, with a permitted reference only. | SOMS SOC / WAYWO |

## Production file and backup coverage

- Give the collector a dedicated, read-only identity scoped to the approved site's document root and backup metadata. Query file paths, size, timestamps and hashes as needed for integrity checks. Default to metadata and approved paths; do not return configuration secrets or unrelated tenants' files to an agent. Record source, collection time, and missing permissions.
- NOC keeps a per-site coverage record: which document root and database are in scope, scheduled cadence, last successful files-and-database job, separate storage destination and retention, age of latest usable backup, and last successful isolated restore test. Daily success alone does not prove recoverability.
- Show **verified recoverable**, **backed up but restore not yet verified**, **partial or stale**, or **unknown/not covered** with the supporting job and test records. A files-only copy does not cover a WordPress database; an inaccessible backup is not verified.
- The NOC agent can answer coverage questions from SOMS without unrestricted shell access. SOC can review permitted file change evidence; backups are maintained by the hosting system, with separate authorization for creating, downloading, modifying, deleting, or restoring backup artifacts as applicable.

## Managed website view: backup, scan and cleanup

- **Daily Backup History (NOC):** Show one record per scheduled night, including missing or failed runs, coverage of files and database, off-host copy status and latest verified restore date. Don't count missing runs as successes or imply every backup was restore-tested.
- **Run Security Check (SOC):** An authorized user may request an on-demand scan through the approved site scanner, such as Wordfence, once connected. Report the scan timestamp, scope and status, with findings linked for review. Show incomplete, stale or unavailable explicitly; “no findings” is not proof that a site is clean. Scanning does not repair or delete files.
- **Review and clean up (SOC / authorized technician):** For a confirmed finding, preserve the relevant files/logs and confirm a rollback path. Prepare a site-scoped remediation plan, including the proposed tool and effect. A human approves production action; a technician carries out targeted repair, replacement or quarantine using the appropriate approved tool. Re-scan, verify public site and key functions, and record what changed, who approved it and what was verified. If the finding is unclear or rollback unavailable, escalate for human review instead of allowing autonomous changes.
- Manual **Create WAYWO ticket** and **Add to existing ticket** can link authorized evidence. No automatic cleanup, blanket deletions, production restores, or new customer service commitments are implied. Approved cleanup capability is distinct from what any current hosting agreement includes.

## Rollout order and sign-off

1. **Inventory, read-only:** Confirm the hosting owner, currently installed scanner and logging tools, backup frequency and retention, most recent successful job, most recent verified restore, and an approved off-host destination. Do not disable or duplicate existing protections.
2. **Staging:** Enable scan and activity collection, mirror logs off-host, and configure a separate nightly files-and-database backup. Protect staging and do not run suspected code or restore over production. Use synthetic or sanitized data where practical.
3. **Prove it:** Make one harmless approved WordPress edit and one harmless server-side file change. Verify which changes each source records; confirm timestamps and off-host receipt, then check that dated snapshots bracket the first appearance. Verify a files-plus-database restore in staging. Simulate a missed backup or stopped feed and confirm SOMS records a coverage gap, not healthy.
4. **Human approval before production:** Review runtime impact, storage, privacy, retention, existing overlap, and rollback. Then enable on one separately approved production site. Keep automatic remediation, customer/vendor notifications and automatic WAYWO ticket creation off initially.

The SOC agent assembles an evidence timeline; it does not run the checks itself. For a verified artifact, report last snapshot absent, first snapshot present, corroborating logs and uncertainty. No exact injection time or attribution from a file modified time alone. A public archive is not a restorable backup. No live integration, purchase, schema change or deployment is implied.
