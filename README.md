# GitHub Actions Workflow Templates

This repository contains reusable GitHub Actions workflow templates for CI/CD pipelines.

## Project Structure

```
workflow-templates/          # Workflow template definitions
.github/workflows/           # Active workflow implementations
Makefile                     # Build and tagging automation
```

## Workflow Templates

- `format-on-label` - Automatically format code when a label is applied to pull requests
- `js-ci-defaults` - Default CI configuration for JavaScript projects
- `js-react-to-s3-deploy` - Deploy React applications to AWS S3
- `js-update-browserlist` - Automatically update browserlist configurations
- `npm-monorepo-publishing` - Publishing workflows for npm monorepos
- `sonar-qube` - SonarQube code quality analysis integration

### Format-on-Label Workflow

Automatically formats code in pull requests when a specific label is applied. Useful for enforcing code style consistency without blocking PRs on formatting issues.

**Features:**

- Triggers on PR label events (default label: `needs formatting`)
- Supports customizable format scripts (default: `npm run format`)
- Dry-run mode for testing without committing/pushing changes
- Configurable Node.js version and npm scope
- Automatically removes the label after formatting completes

**Usage:**

Add the workflow to your repository via GitHub's workflow templates UI, or manually create `.github/workflows/auto-format.yml`:

```yaml
name: Auto-format on Label

on:
  pull_request:
    types: [labeled]

permissions:
  contents: write
  pull-requests: write

jobs:
  format:
    uses: ucm-it/.github/.github/workflows/format-on-label.yml@format-on-label/v1
    with:
      format-script: "npm run format"
      label-name: "needs formatting"
    secrets:
      github-token: ${{ secrets.GITHUB_TOKEN }}
      node-auth-token: ${{ secrets.GH_PKG_READ }}
```

**Configuration:**

| Parameter         | Type    | Default              | Description                             |
| ----------------- | ------- | -------------------- | --------------------------------------- |
| `format-script`   | string  |                      | The command to run for formatting       |
| `label-name`      | string  | `"needs formatting"` | The label that triggers formatting      |
| `node-version`    | string  | `"24.x"`             | Node.js version to use                  |
| `dry-run`         | boolean | `false`              | Skip commit/push (formatter still runs) |
| `setup-node`      | boolean | `true`               | Whether to set up Node.js environment   |
| `node-auth-scope` | string  | `"@ucm-it"`          | npm scope for registry authentication   |

**Secrets:**

| Secret            | Required    | Description                                                                                                                                                    |
| ----------------- | ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `github-token`    | Yes         | GitHub token with `contents` (commit/push) and `pull-requests` (remove label) write access                                                                     |
| `node-auth-token` | Conditional | Required only if `setup-node: true` AND your dependencies include private npm packages from the configured scope. Use `${{ secrets.GH_PKG_READ }}` or similar. |

> [!CAUTION]
>
> The `dry-run` option will only skip the commit + push functionality of this workflow, it will still remove the label from a PR on formatting success.

## Ruleset Recipes

This repository includes GitHub ruleset configurations for branch and tag protection strategies.

### Branch Rulesets

- `Protect Main Branch` - Enforces protection rules for the main branch

### Tag Rulesets

- `Enforce SemVer Tags` - Ensures all tags follow semantic versioning format prefixed with a `v`.
- `Enforce Prefixed SemVer Tags` - Ensures all tags follow prefixed semantic versioning format (e.g., `project/v1.0.0`)

## Makefile Commands

### Format Files

```bash
make format
```

Formats all markdown (`.md`), YAML (`.yml`), and JSON (`.json`) files in the repository using Prettier.

### Create a Tag

```bash
make tag <workflow-name>/<version>
```

Creates a semantic version tag for a workflow and automatically updates the major version tag.

**Example:**

```bash
make tag common-ci-js/v1.0.7
```

This will:

1. Validate that `.github/workflows/common-ci-js.yml` exists
2. Create a tag `common-ci-js/v1.0.7`
3. Force update the major version tag `common-ci-js/v1` to point to the same commit

### Push Tags

```bash
make push-tags
```

Syncs all local tags with the remote repository.

**Behavior:**

- **New tags** (exist locally but not remotely) → pushed normally with `git push origin <tag>`
- **Outdated tags** (exist both locally and remotely but point to different commits) → force pushed with `git push -f origin <tag>`
- **Synchronized tags** (identical on local and remote) → skipped

This is useful when you've updated major version tags (like `common-ci-js/v1`) locally and need to push those changes along with any new patch version tags.

**Example:**

```bash
make tag common-ci-js/v1.0.7
make push-tags
```

This creates and pushes both `common-ci-js/v1.0.7` and updates `common-ci-js/v1` to the same commit.
