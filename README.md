## Copilot pull request workflows

Reusable workflows in [`.github/workflows/`](.github/workflows/), with
[workflow templates](https://docs.github.com/en/actions/how-tos/reuse-automations/create-workflow-templates)
in [`workflow-templates/`](workflow-templates/) that call them. They run on the organization's
self-hosted runner, which is managed in [Lodge104/lodge104.net](https://github.com/Lodge104/lodge104.net#github-actions-runner).

### Copilot pull request review

[`.github/workflows/copilot-review.yml`](.github/workflows/copilot-review.yml) is a reusable workflow that reviews non-draft
pull requests into the default branch on the runner and posts the result as a comment review. It
never approves or blocks a merge. Fork pull requests are skipped. The agent's messages and tool calls stream into the job log, which
is public for public repositories.

Copilot gets read-only file tools limited to the checkout, with no shell, GitHub token or
repository custom instructions.

**Repository MCP servers.** Reviews use the servers configured under the repository's
**Settings > Copilot > MCP servers** (`.mcp.json` is ignored). This needs:

- The GitHub App's repository permission **Copilot agent settings: Read-only**, installed on the
  repository.
- `id-token: write` in the workflow. A root-owned helper takes the repository name from the verified
  OIDC token, so a job can only read its own repository's settings.

Differences from Copilot on GitHub:

- There is no Docker. `mcp/aws-documentation` runs from a preinstalled package instead; other Docker
  servers are skipped. `npx`, `uvx` and remote HTTP/SSE servers are passed through.
- `"tools": ["*"]` is accepted only for the preinstalled server. Other servers must name their
  tools; list read-only ones, because the `readOnlyHint` annotation is not checked.
- Agents secrets are not readable from Actions. For `$COPILOT_MCP_*` references, create an Actions
  secret holding `COPILOT_MCP_NAME=value` lines and pass it as `mcp_env` (see below).

To check findings against current documentation it can fetch any public URL (`web_fetch`) and search
with Bedrock web search, through an MCP server installed on the runner
([`web-search-mcp.py`](https://github.com/Lodge104/lodge104.net/blob/main/terraform/modules/github-runner/files/web-search-mcp.py)). Because URLs are unrestricted, a prompt injection from a PR or a web
page could send checkout contents to an outside server. Keep that in mind before enabling it on a
private repository.

**Use it in a repository** from **Actions > New workflow > Copilot PR review**, or by adding
[`workflow-templates/copilot-review.yml`](workflow-templates/copilot-review.yml) as `.github/workflows/copilot-review.yml`:

```yaml
name: Copilot PR review

on:
  pull_request:
    types: [opened, synchronize, reopened, ready_for_review, edited]

jobs:
  copilot:
    permissions:
      contents: read
      pull-requests: write
      id-token: write
    uses: Lodge104/.github/.github/workflows/copilot-review.yml@v1
    # Only if an MCP server needs secrets:
    # secrets:
    #   mcp_env: ${{ secrets.COPILOT_MCP_ENV }}
```

The repository must also be allowed to use the `aws-bedrock` runner group. There is one runner, so
reviews across repositories queue.

### Copilot pull request description

[`.github/workflows/copilot-describe.yml`](.github/workflows/copilot-describe.yml) is a reusable workflow that writes the title and
description of draft pull requests, into any base branch, from their changes. It runs again on new
commits and stops once the PR is ready for review. Fork pull requests are skipped.

- The title is replaced on every run.
- The description is written between `<!-- copilot-description:start -->` and
  `<!-- copilot-description:end -->`. Edits between those markers are overwritten; text outside them,
  such as `Closes #12`, is kept.

Copilot gets read-only file tools limited to the checkout, with no shell, web access, MCP servers,
GitHub token or repository custom instructions. As with reviews, its messages stream into the job log.

**Use it in a repository** from **Actions > New workflow > Copilot PR description**, or by adding
[`workflow-templates/copilot-describe.yml`](workflow-templates/copilot-describe.yml) as `.github/workflows/copilot-describe.yml`:

```yaml
name: Copilot PR description

on:
  pull_request:
    types: [opened, synchronize, reopened, converted_to_draft, edited]

jobs:
  copilot:
    permissions:
      contents: read
      pull-requests: write
    uses: Lodge104/.github/.github/workflows/copilot-describe.yml@v1
```

The repository needs access to the `aws-bedrock` runner group, as for reviews.

**Releasing changes** (both workflows): callers follow the `v1` tag. After merging a change to `main`, move it with
`git tag -f v1 origin/main && git push -f origin v1`. Make breaking changes under a new `v2` tag.
