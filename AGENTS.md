# Agent guide: enablement-studio-connector

The public connector (MCP plugin, skills and docs) for Enablement Studio. The Worker it calls lives in https://github.com/ryanclawjr/enablement-studio (`connector/`). This repo has no GitHub Actions workflows and no local gate script yet.

## CI minutes (GitHub Actions budget): required reading for every coding agent
GitHub Actions minutes are a shared monthly budget (3,000 on ryanclawjr). Every push to an open, non-draft PR spends them. These rules apply in every ryanclawjr repo, from any agent or tool.

1. Open every PR as a draft: gh pr create --draft. CI skips drafts.
2. Iterate locally. Run the local gate (scripts/ci-local-gate.sh, or the commands in this file's Commands section) until it passes. Mark the PR ready once with gh pr ready.
3. Batch fixes into one push. Never push just to see whether CI passes. Squash WIP, fixup and squash commits first.
4. Never run gh workflow run or gh run rerun, and never use git push --no-verify or git commit --no-verify. If CI looks flaky, say so to Ryan.
5. After merge, do not re-run CI on main. If main needs a check, read the PR's result instead.
6. When you edit .github/workflows: keep a top-level concurrency group, a timeout-minutes on every job, a branch filter on push when pull_request is also on, a pull_request.draft check, and job-level if: gating (never workflow-level paths:, because a skipped required check stays Pending). Run python3 scripts/check_workflows.py before you commit. No macOS, Windows or larger runners without a "# ci-cost-ok: runner -- reason" comment that Ryan has approved.
7. These rules are enforced, not advisory: agent hooks block the commands above, the pre-push hook runs the gate, and the required check workflow-lint fails a PR that breaks rule 6.

This repo has no workflows, no scripts/ci-local-gate.sh, and no agent or git hooks today, so rule 7 describes the Studio repo; rules 1, 3, 4 and 5 apply here now, and rules 2 and 6 apply the day a gate script or workflow is added.
