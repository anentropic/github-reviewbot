# github-reviewbot

Review bot for my GitHub PRs.

Request a review from `anentropic-reviewbot` on a PR (or add the
`claude-review` label) and Claude reviews it, posting a single review: a
short summary plus inline comments on the problems it finds. As one review it
sends one notification, not one per comment. When it's done the request or
label is cleared, so you can ask again.

Asking again after new commits runs a re-review: Claude reviews only what
changed in the PR's files since its last review, and says which of the
earlier findings are fixed. Asking again on a commit it already reviewed
runs a full review. A review always covers the commit the request was made
on, and names that commit, so a push made while it runs is left for the next
re-review rather than counted as reviewed.

Each review also runs a code-slop pass: it reads the catalogue of the
`code-slop` plugin in [for-agents](https://github.com/anentropic/for-agents)
and flags slop patterns (one-off abstractions, tests that pin details,
side-channel dicts and so on) as optional findings, marked "Slop".

Only one review runs per PR at a time: asking again while one is running (or
requesting a review and adding the label together) cancels the older run.

GitHub doesn't let a GitHub App be requested as a reviewer, so the request
goes to the `anentropic-reviewbot` account. The review itself is posted by
the Claude GitHub App.

The review runs `.claude/commands/review-pr.md` from the PR's repo when
there is one. Otherwise it uses the generic command embedded in
`.github/workflows/review.yml`, which reads AGENTS.md, CLAUDE.md and
REVIEW.md for the project's own rules.

## Adding it to a repo

[`scripts/new-repo-setup.sh`](scripts/new-repo-setup.sh) does steps 2 and 3 from
your machine, plus the bot app secrets and the `claude-review` label:

```sh
ln -s "$PWD/scripts/new-repo-setup.sh" ~/.local/bin/new-repo-setup  # once
new-repo-setup anentropic/some-repo
```

It reads the keys from the macOS keychain; the one-time setup is in the
script's header. Step 1 stays manual: GitHub only lets a GitHub App user
token change an app's installed repos. Step 4 comes from the cookiecutter template or a PR.

1. Install the Claude GitHub App on the repo
   (https://github.com/apps/claude).
2. Add a `CLAUDE_CODE_OAUTH_TOKEN` repo secret, from `claude setup-token`.
3. Invite `anentropic-reviewbot` as a collaborator, then accept the invite
   while signed in as `anentropic-reviewbot`.
4. Add `.github/workflows/claude-review.yml`:

```yaml
name: Claude Review

on:
  pull_request:
    types: [review_requested, labeled]

jobs:
  review:
    if: >-
      (github.event.action == 'review_requested' && github.event.requested_reviewer.login == 'anentropic-reviewbot') ||
      (github.event.action == 'labeled' && github.event.label.name == 'claude-review')
    permissions:
      contents: read
      pull-requests: write
      issues: write
      id-token: write
      statuses: write
    uses: anentropic/github-reviewbot/.github/workflows/review.yml@main
    secrets:
      CLAUDE_CODE_OAUTH_TOKEN: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
```

Draft PRs are skipped, so mark the PR ready before requesting a review.

Each run sets a one-line "Claude review" status in the PR's checks list:
reviewing, reviewed, failed (including a run that ended without posting its
summary), or skipped with the reason (a draft PR, or a PR that changes the
review workflow, which the Claude app only runs once it matches the default
branch).

### Options

The shared workflow has four settings. They go in the caller workflow
file above, not in a PR comment, and apply to every review on that repo.
Add a `with:` block under `uses:` to change them:

```yaml
    uses: anentropic/github-reviewbot/.github/workflows/review.yml@main
    with:
      model: sonnet
```

- `model`: the Claude model to review with (default `opus`)
- `reviewer`: the account whose review request is cleared after a review
  (default `anentropic-reviewbot`)
- `label`: the label removed after a review (default `claude-review`)
- `runner`: the runner label for the review job. By default private repos
  use `ubuntu-slim` (1 vCPU, a third of the standard per-minute price, jobs
  capped at 15 minutes) and public repos use `ubuntu-latest`, which is free
  for them. Set `runner: ubuntu-latest` on a private repo whose reviews run
  close to 15 minutes.
- `code_slop`: run the code-slop pass (default `true`)
- `code_slop_ref`: the branch, tag or commit of for-agents to read the
  code-slop catalogue from (default `main`)

If you change `reviewer` or `label`, change the matching name in the
`if:` line too, since that line decides which requests start a review.

## Fixing a PR

`.github/workflows/fix.yml` is a second shared workflow. Add the `claude-fix`
label to a PR and Claude finds why its checks fail, fixes the cause on the
PR's branch, and comments what it did: the cause, the change, how it checked
it, and anything left for a person. If it can't fix it, it pushes nothing and
comments what it found. It never merges, approves or closes a PR, and never
skips or weakens a test to get green. The label is removed when the run ends,
so adding it again retries.

The scheduled jobs that find a break (a weekly run against the newest
dependency versions, a new-release monitor) open their PR with the label, so
Claude starts on it at once. That needs the PR opened with an app token or a
PAT: a label added with `GITHUB_TOKEN` starts no workflow, so on that fallback
add the label by hand.

Claude's push uses the Claude GitHub App's token, so the PR's CI runs on it.
That token can't change files under `.github/workflows/`; when a fix needs
one, Claude describes the change in its comment instead.

Add `.github/workflows/claude-fix.yml`:

```yaml
name: Claude Fix

on:
  pull_request:
    types: [labeled]

jobs:
  fix:
    if: github.event.label.name == 'claude-fix'
    permissions:
      contents: write
      pull-requests: write
      issues: write
      id-token: write
      actions: read
    uses: anentropic/github-reviewbot/.github/workflows/fix.yml@main
    with:
      setup-uv: true
      setup: uv sync --dev
    secrets:
      CLAUDE_CODE_OAUTH_TOKEN: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
```

Options:

- `model`: the Claude model (default `opus`)
- `label`: the label that starts a fix and is removed after (default
  `claude-fix`); change the `if:` line to match
- `setup-uv`: install uv first (default false)
- `setup`: a shell script run before Claude starts, to install what the
  build and tests need (default none)
- `runner`: the runner label (default `ubuntu-latest`)
- `timeout-minutes`: the job's limit (default 60); raise it for a repo with a
  long build
- `allowed-bots`: the bot apps whose `claude-fix` label starts a run (default
  `anentropic[bot]`, the bot app that opens the scheduled fix PRs).
  claude-code-action refuses a run started by any other bot

