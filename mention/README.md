# Mention

An action in which Claude answers a comment, review or issue that mentions `@claude`: it replies on the pull request
or issue and, where the mention asks for a change, makes it.

## Usage

```yaml
---
name: 'Claude'

on:
  issue_comment:
    types:
      - 'created'
  issues:
    types:
      - 'opened'
  pull_request_review:
    types:
      - 'submitted'
  pull_request_review_comment:
    types:
      - 'created'

permissions: {}

jobs:
  mention:
    name: 'Mention'
    if: |
      contains(github.event.comment.body, '@claude') ||
      contains(github.event.review.body, '@claude') ||
      (github.event_name == 'issues' && (
        contains(github.event.issue.title, '@claude') || contains(github.event.issue.body, '@claude')
      ))
    runs-on: 'ubuntu-latest'

    permissions:
      actions: 'read'
      contents: 'read'
      id-token: 'write'

    steps:
      - name: 'Checkout'
        uses: 'actions/checkout@v7'

      - name: 'Answer the mention'
        uses: 'spence-com-au/claude-code-action/mention@master'
        with:
          claude_code_oauth_token: '${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}'
```

The `if` keeps a comment that does not mention Claude from starting a runner, and from failing one: the upstream action
checks that the commenter has write access before it looks for a mention, and fails the run when they do not, so without
the `if` every comment from someone without write access, such as an outsider on a public repository, ends in a failed
check. The job's `permissions` govern `GITHUB_TOKEN`, not the [Claude GitHub app][app]'s installation token that Claude
commits, pushes and comments with, so trimming them does not keep Claude to replies: it can push a branch whenever a
mention asks, including when steered by text in an issue or comment that someone else wrote. The calling repository also
needs that app installed and a `CLAUDE_CODE_OAUTH_TOKEN` secret.

On a pull request, Claude's CI tools read workflow runs and job logs with `GITHUB_TOKEN`, so that a mention can ask why
a check failed, and `actions: 'read'` is what they need; without it the action skips them with a warning. They can
fetch any run or job in the repository, not just the pull request's, and a job log holds whatever its workflow printed,
masked only where GitHub knows the value is a secret. The token also sits in the environment Claude runs in, with every
permission the job grants it, so the example grants it nothing to write with: everything Claude writes goes through the
app's token, which `id-token: 'write'` lets the action fetch.

On a pull request from a fork, Claude does not answer a mention at all. The upstream action skips every event that names
such a pull request, comments on its conversation included, unless its `allow_fork_prs` input is `true`, and this
action leaves that at its default. It logs a warning and the step succeeds without a reply.

Run it from a workflow of its own rather than alongside [`code-review`](../code-review): that action sets a prompt,
which keeps a mention from being answered, and it ends every run in a review verdict, which a mention should never
produce.

[app]: https://github.com/apps/claude
