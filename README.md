# LSP Workflows

Reusable GitHub Actions workflows and a CLI for tracking JSON schema-based settings of an upstream language server across releases.

Both workflows read a `settings-processor.json` config file (see [Configuration](#configuration)) from the calling repository's working directory. It declares the upstream repository, the path to its configuration file, and how to transform/render it.

## Workflows

### Changed Settings

`changed-settings.yaml` runs on a pull request. It extracts the upstream version from a file on the default branch and on the PR branch, and - if the version changed - regenerates the settings and posts a diff as a PR comment. It handles the regenerated settings like [Update Settings](#update-settings): instead of pushing them to the PR, it opens a stacked settings PR and fails while the settings need changes.

The caller has to pass the `SUBLIMELSP_APP_PRIVATE_KEY` organization secret, and only that one, rather than all secrets with `secrets: inherit`.

```yaml
name: Check settings

on:
  pull_request:
    branches:
    - main

permissions:
  contents: read
  pull-requests: write

jobs:
  check-settings:
    uses: sublimelsp/workflows/.github/workflows/changed-settings.yaml@v3
    with:
      # Repo-relative path to the file that contains the upstream version.
      version_file: 'plugin.py'
      # Regexp to extract the version; the first capturing group is the tag.
      version_regexp: 'TAG = "([^"]+)"'
      # Optional. Transforms the captured tag; `{}` is replaced with the tag (e.g. to prepend a 'v').
      version_transform: 'v{}'
    secrets:
      SUBLIMELSP_APP_PRIVATE_KEY: ${{ secrets.SUBLIMELSP_APP_PRIVATE_KEY }}
```

Inputs:

| Input | Required | Default | Description |
|---|---|---|---|
| `version_file` | yes | - | Repo-relative path to the file that contains version information. |
| `version_regexp` | yes | - | Regexp pattern to extract the version. The first capturing group must match the release tag in the upstream repository. |
| `version_transform` | no | `{}` | String used to transform the captured tag. `{}` is replaced with the captured tag. |

Outputs: `version_changed`, `new_version`, `settings_changed`. `settings_changed` tells whether the settings differ between the two upstream versions, not whether the PR still needs a settings PR. Since the job fails while the settings PR is open, a job that `needs` this one only runs once it is merged, unless it uses `if: ${{ !cancelled() }}`.

### Update Settings

`update-settings.yaml` takes no inputs. It looks up the latest release of the upstream repository (via `gh release view`) using `input_repository_url` from `settings-processor.json` and regenerates the settings for that tag. Instead of pushing the changes to the PR, it:

- force-pushes them to `settings/<branch>` and opens a PR (or updates it) with the PR's branch as its base, so that they can be reviewed. The PR is created with the SublimeLSP App token, so CI runs on it.
- comments on the PR with a link to the settings PR and the script output.
- fails while the settings need changes, so that Renovate doesn't automerge the update. Merging the settings PR into the PR's branch runs the workflow again, which then passes.
- closes the settings PR when the settings no longer need changes.

When run from `workflow_dispatch`, the settings PR is opened against the branch the workflow runs on. For PRs from forks, which get no secrets, it only fails the check, with the script output in the job summary.

The caller has to pass the `SUBLIMELSP_APP_PRIVATE_KEY` organization secret, and only that one, rather than all secrets with `secrets: inherit`. The app's client ID is read from the `SUBLIMELSP_APP_CLIENT_ID` organization variable.

```yaml
name: Update settings

on:
  pull_request:
    branches:
      - main
    paths:
      - 'language-server/package.json'
  workflow_dispatch:

permissions:
  contents: read
  pull-requests: write

jobs:
  update-settings:
    uses: sublimelsp/workflows/.github/workflows/update-settings.yaml@v3
    secrets:
      SUBLIMELSP_APP_PRIVATE_KEY: ${{ secrets.SUBLIMELSP_APP_PRIVATE_KEY }}
```

## Configuration

Both workflows and the CLI require a `settings-processor.json` file in the working directory:

```json
{
  "input_repository_url": "https://github.com/rust-lang/rust-analyzer",
  "input_repository_json_configuration_path": "editors/code/package.json",
  "transformers": [
    {
      "type": "jq",
      "options": ".contributes.configuration.properties"
    }
  ],
  "render_templates": [
    {
      "type": "settings",
      "template_path": "templates/settings.tmpl",
      "output_path": "LSP-rust-analyzer.sublime-settings"
    }
  ]
}
```

| Key | Description |
|---|---|
| `input_repository_url` | GitHub URL of the upstream repository containing the configuration file. |
| `input_repository_json_configuration_path` | Path to the configuration file, relative to the upstream repository root. |
| `transformers` | Ordered list of transforms applied to the parsed configuration. |
| `render_templates` | Templates to render from the resulting settings. |

Transformer types:

| `type` | `options` | Effect |
|---|---|---|
| `jq` | jq query string | Runs the query against the configuration JSON. |
| `prepend_keys` | object, or list of groups | Merges the given keys in front of the configuration. |
| `append_keys` | object, or list of groups | Merges the given keys after the configuration. |
| `remove_keys` | list of strings | Removes the given setting keys. |

The transformers must produce either a flat object of settings, keyed by setting name, or a list of groups in the array form of VS Code's `contributes.configuration`: `[{"title": "…", "properties": {…}}]`. Use groups to keep section headers in the generated settings file: each group's settings follow a `// --- <title> ---` comment, and groups are separated by a blank line. Consecutive groups with the same title are merged, and groups without settings are dropped. The schema and the comparison between tags use the settings of all groups together.

For example, `"[.contributes.configuration]"` keeps the title of an upstream configuration that is a single object, and `".contributes.configuration"` keeps the groups of one that is already an array. With grouped settings, `prepend_keys` and `append_keys` take a list of groups; an object is added as one untitled group.

Each `render_templates` entry has a `type` (`settings` or `schema`), a `template_path`, and an `output_path`. The Jinja2 template receives the rendered settings as the `settings` variable.

Templates can use the `wrap_comments(width)` filter to wrap the `//` comments in the rendered settings, so that each comment line is at most `width` characters long, counting from `//`. Apply it before `indent`, so the indentation the template adds is not counted, for example `{{ settings | wrap_comments(100) | indent('\t\t') }}`. Lines in fenced code blocks and table rows are kept as they are, and long words such as URLs are not broken.

## Running locally

Prerequisites: [uv](https://docs.astral.sh/uv/getting-started/installation/)

Install dependencies:

```sh
uv sync
```

Run with a `settings-processor.json` in the working directory. Pass one tag to generate settings for that tag, or two tags to also produce a diff between them:

```sh
uv run scripts/changed_settings.py <tag_from> <tag_to>
```

Using the rust-analyzer example above, comparing tags `2024-11-25` and `2024-12-02`:

```sh
uv run scripts/changed_settings.py 2024-11-25 2024-12-02
```

### Installing globally

To make `changed-settings` available as a command anywhere on your system, install the package in editable (dev) mode:

```sh
uv tool install --editable .
```

The command can then be invoked directly without `uv run` or a script path:

```sh
changed-settings 2024-11-25 2024-12-02
```

To uninstall: `uv tool uninstall workflows`

### Options

| Flag | Default | Description |
|---|---|---|
| `--config` | `settings-processor.json` | Path to the configuration file (see [Configuration](#configuration)). |
| `--github-output` | - | When comparing two tags, appends `settings_changed=true` or `settings_changed=false` to this file. The workflows pass `$GITHUB_OUTPUT`. |

## Development

CI lints and type-checks the script and the workflows. Run the same checks locally with:

```sh
uv run --group lint ruff check
uv run --group lint basedpyright
uv run --group lint actionlint
```

The tools are in the `lint` dependency group, not `dev`, so that `uv run` in the reusable workflows doesn't install them.
