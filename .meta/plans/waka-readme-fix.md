# Waka Readme workflow — diagnosis and fix plan

Repo: Jon2G/Jon2G (profile README)
Workflow: `.github/workflows/waka-readme.yml` (`athul/waka-readme@master`, weekly Sunday + manual)

## Evidence (checked 2026-12-13)

- Latest run #903 (2026-12-13) failed in the `Run athul/waka-readme@master` step after 5m21s (retry pattern): https://github.com/Jon2G/Jon2G/actions/runs/49100851377
- Last successful run: #886 on 2026-11-01. Every scheduled run since has failed, so the profile README stats have been stale for ~6 weeks.
- The workflow file itself is structurally fine: it passes `WAKATIME_API_KEY` from Actions secrets and `TIME_RANGE: all_time`.

## Likely root cause

WakaTime changed what the secret must contain: for WakaTime, `WAKATIME_API_KEY` must now be an **OAuth token**, not the plugin API key. WakaTime API keys are write-only and cannot read stats, so the action's stats request is rejected and it retries until it fails. That matches the abrupt break after 2026-11-01 with no workflow change.

## Fix (only the account owner can do the secret step)

1. Get an OAuth token at https://wakatime.com/oauth (personal use / README stats).
2. In Jon2G/Jon2G → Settings → Secrets and variables → Actions, replace the `WAKATIME_API_KEY` secret value with that OAuth token. Do not paste the token anywhere else.
3. Re-run the workflow manually: Actions → Waka Readme → Run workflow.
4. Verify: run succeeds and the README waka section updates with a fresh commit.
5. If it still fails with the OAuth token, check the run log's first error line before changing anything else (next suspects: workflow read/write permissions under Settings → Actions, or an upstream action change — pin `athul/waka-readme` to a known-good ref instead of `@master`).

## Done when

- A manual run succeeds, the README stats refresh, and the next Sunday scheduled run also succeeds.
