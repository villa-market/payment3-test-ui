# Contributing to Payment3 Test UI

Use the [branch model](README.md#branches-where-to-work) and [team rules](AGENTS.md). Review owner: Villa Payment3 maintainers.

## Prerequisites and first run

Use Git, a POSIX shell and Python 3 (standard library only). A modern browser is needed for local visual checks. Payment interaction is a separate maintainer-approved sandbox exercise.

From the root of a fresh checkout:

```sh
# From the repository root. No install or build is required.
test -f index.html
python3 -m http.server 8080 --bind 127.0.0.1
```

Expected first-run or smoke result: Open http://127.0.0.1:8080/ and confirm the redirect and payment-form controls appear. Do not submit, load the external SDK, or use the prefilled external callback in a local smoke. Stop the local server with Ctrl+C.

Run the baseline checks locally with `sh scripts/check-docs-branch-model.sh main`. Document required access and approved ways to obtain it. Use sample configuration and non-sensitive fixtures.

## Repository map

- [index.html](index.html) holds markup, CSS, and browser JavaScript.
- [docs/architecture](docs/architecture/index.md) maps external dependencies and interface ownership.
- [docs/wiki](docs/wiki/index.md) records project knowledge and decisions.
- [scripts](scripts/) contains the locally run documentation checks.

Start with [architecture](docs/architecture/index.md), [wiki](docs/wiki/index.md) and the [plan](docs/PLAN.md). For UI work, see [DESIGN.md](docs/design-workflow.md).

## From issue to PR

1. **Issue.** Search [GitHub Issues](https://github.com/villa-market/payment3-test-ui/issues) first. Pick an unowned small issue or file a feature, bug, design or config request with the expected behavior, constraints and acceptance checks. Get scope and dependencies into [the plan](docs/PLAN.md) when the work spans multiple changes.
2. **Branch and spec.** Follow the [branch model](README.md#branches-where-to-work). Link a short spec to the issue, with goal, non-goals, acceptance criteria and exact test commands. If the behavior changes a UI, get the required design approval before implementation.
3. **Show red.** Add the smallest test that would catch the missing behavior or bug. Run it on the unchanged behavior and record the expected failure, not a broken test environment. For a docs-only change, name the relevant content or link check instead.
4. **Change and check.** Implement the scoped change, rerun the same test and `sh scripts/check-docs-branch-model.sh main` and record results. Test the real affected path wherever feasible. Keep unrelated work out.
5. **Document.** Update anything the change makes stale, including user or operator instructions, architecture, contracts, and regenerated dependencies where relevant. Add what the team learned to [the wiki](docs/wiki/index.md) and a [dated decision page](docs/wiki/decisions/TEMPLATE.md) for each decision. Link these in the same PR. If a category has genuinely nothing new, state the specific reason and have the reviewer verify it.
6. **Prepare the PR.** Fill [.github/pull_request_template.md](.github/pull_request_template.md) in a temporary file outside the repository. Use the [PR skill](.agents/skills/open-pull-request/SKILL.md) and the local checks below. Do not publish until the target and change scope are correct.

## Local checks and independent review

From the repository root, set `BASE_REF` to the locally available ref for the agreed target, `PR_BODY_FILE` to the file with the exact PR description, and `TRUNK_BRANCH` to the maintainer-confirmed trunk name.

```sh
sh scripts/check-pr-docs.sh "$BASE_REF" "$PR_BODY_FILE"
sh scripts/check-wiki-links.sh
sh scripts/check-docs-branch-model.sh "$TRUNK_BRANCH"
```

The PR docs check reads committed diffs and a local PR-body file. Stage and commit the intended contribution first. The other checks read your checkout. Use the same reviewed commit for all tests. The reviewer runs these commands, repeats or inspects the relevant behavioral checks, and checks the accuracy of the docs, wiki entries, decision rationale and design approval. GitHub Actions are not required. A failing check blocks merge. A structural PASS does not replace review.

## Merge, dev and rollback

1. Merge only after required review, checks and any applicable owner approvals. Use the documented merge policy and keep the issue linked.
2. Follow the [branch-to-environment map](README.md#branches-where-to-work) to get the change to dev. Record the reviewed commit or artifact and verify the actual result with `git rev-parse HEAD`. If there is no deployed environment, verify the resulting package or artifact instead.
3. Roll back using a maintainer-reviewed revert on the standalone trunk or the previous local Git revision. The standalone repo has no recorded deploy/rollback pipeline. Prefer a reviewed revert or the last known-good artifact per the runbook. Confirm the rollback with the same smoke check and record what changed. Never treat rollback as permission to rewrite history.

## Commit rules

Stage named paths only with `git add -- path/to/file`. Inspect the staged diff and keep credentials, private infrastructure identifiers and personal data out. Never force-push. Do not commit directly to the development trunk unless its documented policy explicitly permits it. Sign or format commits as required by the repository's actual policy.

## Repository-wide checks

No existing application test files, runner configuration or root-wide test discovery were found on the standalone trunk. The only baseline tracked files are README.md and index.html. New checkout-wide docs checks are `scripts/check-docs-branch-model.sh` (root guides), `scripts/check-wiki-links.sh` (walks Markdown in docs/wiki), and `scripts/check-pr-docs.sh` (scans the PR changed-path list and validates changed wiki decision Markdown). Run all three for the final PR body and head.

For docs-only changes verify `git diff --exit-code origin/main...HEAD -- index.html`. For a UI change, perform the local visual smoke above. Test payment interactions only with the Payment3 maintainers using approved sandbox fixtures and callback infrastructure. Never use the default external callback for that check.
