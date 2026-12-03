# Contentauth CI workflows

Reusable GitHub Actions workflows for Content Authenticity Initiative repositories.

## Slack alerts and failure reminders

The reusable [CI Slack workflow](.github/workflows/ci-slack.yml) alerts on every
new failed run or rerun of a monitored workflow, even if it is already failing.
It also reminds at **03:00 UTC and 15:00 UTC** while failures persist.
Each workflow is tracked independently. Successful runs silently stop reminders;
there are no recovery messages. Timeouts and startup failures count as failures.
Cancelled, skipped, neutral, pull-request, fork, and unrelated-branch results are
ignored. Pushes, schedules, and manual source runs are supported.
Reminders identify the last completed result and the known failure duration; they
do not rerun CI or imply that a fresh build has failed.

### Setup

1. Create a Slack incoming webhook for the destination channel.
2. Save it as the organization Actions secret `SLACK_WEBHOOK_URL`, granting access
   only to participating repositories. Never commit or log the webhook URL.
   A repository secret of the same name overrides the organization secret.
3. Add a wrapper like this to each repository's default branch. Replace
   `REVIEWED_COMMIT_SHA` with a full commit SHA from this repository:

```yaml
name: Main CI Slack alerts

on:
  workflow_run:
    workflows: ['*']
    types: [completed]
    branches: [main]
  workflow_dispatch:
  schedule:
    - cron: '0 3,15 * * *' # 03:00 UTC and 15:00 UTC.

permissions:
  actions: read

jobs:
  notify:
    uses: contentauth/ci-workflows/.github/workflows/ci-slack.yml@REVIEWED_COMMIT_SHA
    with:
      branch: main
      workflow-names: '["*"]'
      caller-workflow-path: .github/workflows/main-ci-slack.yml
      reminder-snoozes: ${{ vars.CI_SLACK_REMINDER_SNOOZES }}
      test-delivery: ${{ github.event_name == 'workflow_dispatch' }}
    secrets:
      slack-webhook-url: ${{ secrets.SLACK_WEBHOOK_URL }}
```

Use `["*"]` to monitor all workflows, including future additions. The notifier
excludes its own caller workflow by path. For selected workflows, replace both
lists with their exact `name` values, such as `[Tier 1A, Tier 1B, Tier 2]` in the
trigger and `'["Tier 1A", "Tier 1B", "Tier 2"]'` in `workflow-names`.
Change both branch settings together. `caller-workflow-path` must match the
wrapper's actual path. GitHub requires the wrapper on the default branch for
`workflow_run` delivery.

The schedule checks for due reminders even when CI runs only nightly.
Reminders use 03:00 UTC and 15:00 UTC year-round. GitHub schedules are best-effort
and may run late. Each reminder slot is sent at most once after successful state persistence;
repeated or delayed executions do not replay every missed slot. New failure
alerts do not postpone the fixed-time reminders. A failure immediately before a
scheduled reminder can therefore produce both messages close together.

All-workflow coverage still accepts only push, schedule, and manual source runs.
It checks overall workflow conclusions, not individual jobs. A failed job with
`continue-on-error` may leave the workflow successful and will not produce an alert.

Run the wrapper manually on the configured branch to send a labeled test message
without changing alert state. This is a real Slack post, not a dry run.

### Snoozing one workflow's reminders

The optional `reminder-snoozes` input above explicitly passes the calling
repository's `CI_SLACK_REMINDER_SNOOZES` Actions variable. An unset/empty variable
or `{}` disables snoozing. Pin the caller to a reviewed commit containing this
input before adding the wiring; older revisions do not accept it. No additional
permissions, token, or service are required.

1. Find the workflow's numeric **workflow ID**, not a run ID:

   ```sh
   gh api repos/contentauth/c2pa-rs/actions/workflows --paginate \
     --jq '.workflows[] | [.id, .name, .path] | @tsv'
   ```

2. Find its current incident's `failing_since` in the latest successfully saved
   `ci-slack-state-WORKFLOW_ID` artifact, or in the matching notifier decision log
   from that successful caller execution:

   ```sh
   gh run list --repo contentauth/c2pa-rs --workflow main-ci-slack.yml --limit 10
   gh run view CALLER_RUN_ID --repo contentauth/c2pa-rs --log
   ```

   Match `workflow_id` and copy the log's UTC `failing_since` exactly. The artifact
   stores the same value as epoch milliseconds; convert with
   `new Date(state.failing_since).toISOString()` if reading the artifact.
   Do not substitute the latest run's `updated_at`: the incident timestamp
   survives subsequent failed runs. If there is no retained state yet, let the
   initial failure alert and state upload succeed first.

3. In the **calling repository**, open **Settings > Secrets and variables >
   Actions > Variables**, then create/update `CI_SLACK_REMINDER_SNOOZES`.
   Use a JSON object keyed by workflow ID. Replace the illustrative ID and
   incident timestamp below with the values from steps 1–2, choose a future
   UTC expiry, and supply a reason (not credentials):

   ```json
   {
     "12345678": {
       "failing_since": "2026-11-09T03:12:34Z",
       "until": "2026-12-10T15:00:00Z",
       "reason": "Preflight with Rust beta: known failure; waiting for upstream fix"
     }
   }
   ```

   Each entry must contain exactly `failing_since`, `until`, and a nonempty
   `reason`. Timestamps must be UTC ISO timestamps ending in `Z`, with optional
   three-digit milliseconds; `until` must be later than `failing_since`.
   Add another workflow ID to snooze another incident independently.

4. The next scheduled sweep logs `suppressed` / `snoozed` with `workflow_id`,
   `snooze_reason`, and `snooze_until`. Only due reminders for the matching
   incident are suppressed. **Every new eligible failed run or failed rerun
   still alerts**, including failures first discovered by a sweep.
   Other workflows and manual test delivery are unchanged.

To **unsnooze**, remove that workflow's entry and save the variable. Use `{}` or
delete the variable to unsnooze all workflows. At **expiration**, suppression
stops automatically, including exactly at `until`. The next sweep at 03:00 UTC
or 15:00 UTC (or its delayed execution) sends at most one due reminder, not a
backlog; snoozing never marks reminders as delivered or postpones their slots.
In-flight executions use the input snapshot they started with.

An eligible **recovery** clears the persisted incident timestamp, ending its
snooze. A later failure starts a new incident and its reminders remain enabled
even if the old variable is unchanged and unexpired. To snooze that new incident,
explicitly update `failing_since`; the notifier never edits repository variables.
Deleting/expiring state also does not silently bind a snooze to a different
incident.

Invalid JSON or a non-object configuration fails visibly before processing.
Invalid entries (including unknown fields or invalid workflow-ID keys) are
reported as `discovery-failed` and fail the discovery job, while valid workflows
still run. An invalid entry for a workflow also fails its completion job rather
than silently accepting a snooze; correct/remove it promptly. Entries are checked
even when expired or when their workflow has no eligible result.

### Security and operational behavior

- The workflow runs [scripts/ci-slack.mjs](scripts/ci-slack.mjs), downloaded from
  the exact called workflow SHA recorded in the current GitHub run attempt.
  The caller's SHA pin therefore covers all privileged code. Missing or ambiguous
  revision metadata fails the job; no moving branch is used as a fallback.
  No caller or triggering-run code is checked out.
- Only `actions: read` is needed. The caller's GitHub token reads run metadata and
  prior artifacts; uploading state uses the job's artifact runtime credentials.
- Workflow changes in participating repositories can access the shared webhook.
  Protect those branches and review changes to their workflows. The webhook
  grants posting access to its Slack channel, not channel-history access.
- Messages include the repository, workflow name, result, commit SHA, and
  source-run link, plus failure age and last-result time for reminders. Link and
  media unfurling are disabled.
- Per-workflow state artifacts live in the **calling repository**, with 90-day
  retention refreshed on each processed result. Expired or deleted state means
  the next observed failure alerts again. Use one wrapper per monitored workflow
  and branch; changing the wrapper path or branch resets its trusted state.
- State is accepted only from the configured wrapper's `workflow_run` or scheduled executions
  on the configured branch in the same repository.
- Rerun attempts are tracked. Duplicate completion events and results from older
  run numbers are suppressed, so stale results cannot overwrite newer health.
- A sweep that discovers an unprocessed failed result sends its failure alert
  before saving state, even outside a reminder slot. The subsequent completion
  event is then safely suppressed as a duplicate.
- Notifications are serialized per wrapper, branch, and workflow, using GitHub's
  `queue: max` (up to 100 pending jobs). Completion events and reminder sweeps use
  the same lock and reload state inside it. Queue overflow cancels excess jobs.
- Sweeps inspect the latest eligible completed result across push, schedule, and
  manual runs. Discovery queues only notifications, recoveries, and state
  upgrades; healthy workflows do not each consume a notification runner.
- Discovery errors are isolated per workflow and logged as `discovery-failed`.
  The discovery job fails visibly, but reminders for unaffected workflows still
  run. Completion events use one notification job; ignored events are filtered
  before allocating a runner.
- Each decision logs `sent`, `suppressed`, `queued`, or `delivery-failed`, its reason,
  and relevant workflow/run metadata. Failing state includes the next reminder
  due time and seconds until that slot. No webhook URLs or tokens are logged.
- Slack or GitHub API errors fail visibly. Failed Slack delivery does not advance
  state; rerun the failed notifier after fixing the problem. Slack delivery and
  state upload are not atomic: if upload fails after Slack accepts the message,
  a retry can send a duplicate. There are no automatic webhook retries.

## Development

No package installation is required. With Node.js 22+, Bash, `jq`, and `zip`/`unzip`:

```sh
node --test tests/*.test.mjs
```

Tests import the notifier module and execute its CLI with network requests mocked,
and exercise archive extraction. Loader tests check immutable revision selection
and fail-closed behavior with mocked GitHub and download commands.
The test workflow runs these on pushes and PRs.
Use `actionlint .github/workflows/*.yml` for workflow validation. If your
actionlint version predates GitHub's `queue: max`, exclude only that diagnostic:

```sh
actionlint -ignore 'unexpected key "queue" for "concurrency" section' .github/workflows/*.yml
```
