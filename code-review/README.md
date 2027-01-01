# Code Review

An action in which Claude reviews a pull request with the [`code-review`][code-review] plugin, judging both whether the
change works and whether it is the best way to do what it sets out to do, and publishes the review as a single pull
request review: its findings as inline comments, or in the review body where they have no line of the diff to sit on,
and its verdict as the event — `APPROVE` only when it would change nothing, `REQUEST_CHANGES` for anything it would,
and `COMMENT` when it cannot decide. A review that ends without launching the agents that do it is sent back once to
launch them before it gives its verdict. A run that submits no review comments on the pull request and fails, and the
next run that submits one deletes that comment. A run whose commit is no longer the pull request's head, as a re-run of
an older one can be, reviews nothing.

A review checks the comments of the ones before it against the code again, with any replies to them, and counts only
those that still hold. So a mistaken one needs no edit to the lines it sits on: reply saying what it gets wrong and
re-run the review.

## Usage

```yaml
---
name: 'Claude Review'

on:
  pull_request:
    types:
      - 'opened'
      - 'synchronize'
      - 'ready_for_review'
      - 'reopened'

permissions: {}

jobs:
  review:
    name: 'Review'

    # Neither a run that Dependabot triggers nor one from a fork is passed secrets, so its review would be refused a
    # token and fail, and a fork's `github.token` can only read, so it could not post the comment that explains why.
    if: |
      !github.event.pull_request.draft && github.actor != 'dependabot[bot]' &&
      github.event.pull_request.head.repo.full_name == github.repository

    runs-on: 'ubuntu-latest'

    # A push supersedes the review running against the commit before it. A re-run does not, since it reuses the event
    # of the run it repeats, which may be an older commit's: it waits for the review in progress instead, and reviews
    # nothing if the pull request has moved on.
    concurrency:
      cancel-in-progress: '${{ github.run_attempt == 1 }}'
      group: 'claude-review-${{ github.event.pull_request.number }}'

    permissions:
      contents: 'read'
      id-token: 'write'
      pull-requests: 'write'

    steps:
      - name: 'Checkout'
        uses: 'actions/checkout@v7'

      - name: 'Review the pull request'
        uses: 'spence-com-au/claude-code-action/code-review@master'
        with:
          claude_code_oauth_token: '${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}'
```

The action reads the pull request from `github.event`, so it runs only on a `pull_request` event, and it needs the
repository checked out and the three permissions above. The calling repository also needs the
[Claude GitHub app][app] installed and a `CLAUDE_CODE_OAUTH_TOKEN` secret.

The action fetches the content of each file the pull request changes in Git LFS, which the diff shows only as a pointer,
so the checkout needs no `lfs: true`. It does so with the runner's Git LFS, which GitHub's hosted runners have; on a
runner without it, or where a download fails, those files stay pointers. The action also needs jq 1.7 or later, which
`ubuntu-22.04` lacks.

## Gating merges on the verdict

The verdict only gates a merge where a ruleset on the default branch requires an approving review. Turn on
`dismiss_stale_reviews_on_push` with it, so an approval of one commit does not carry over to a push that changes the
diff. An administrator bypass is what lets a pull request that edits the calling workflow land, since the action is
refused a token for one.

[app]: https://github.com/apps/claude
[code-review]: https://github.com/anthropics/claude-plugins-official/tree/main/plugins/code-review
