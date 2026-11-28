# spec-kit GitLab Extension

GitLab integration for [spec-kit](https://github.com/github/spec-kit): create issues, sync, and post status updates via the `glab` CLI.

Supports gitlab.com and self-hosted GitLab instances.

## Requirements

- **spec-kit** >= 0.12.17 (tested against the 1.3 extension format)
- **glab CLI** >= 1.50.0 ([GitLab CLI](https://gitlab.com/gitlab-org/cli))
- **jq**
- **bash** (macOS, Linux, or Git Bash/WSL on Windows)

## Installation

In your spec-kit project:

```bash
specify extension add gitlab --from https://github.com/ohartwig/spec-kit-gitlab/releases/download/v1.3.1/spec-kit-gitlab.zip
```

Then run the setup command `speckit.gitlab.init` in your coding agent. Done.

On install, spec-kit copies the config template to `.specify/extensions/gitlab/gitlab-config.yml` and registers the commands for your coding agent. Each [release](https://github.com/ohartwig/spec-kit-gitlab/releases) lists its install command and the archive's SHA-256.

### Verifying a release

Each release archive comes with a SHA-256 file and a build provenance attestation, signed through Sigstore by the release workflow of this repository. To check an archive before you install it:

```bash
V=v1.3.1
curl -fsSLO "https://github.com/ohartwig/spec-kit-gitlab/releases/download/$V/spec-kit-gitlab.zip"
curl -fsSLO "https://github.com/ohartwig/spec-kit-gitlab/releases/download/$V/spec-kit-gitlab.zip.sha256"

sha256sum -c spec-kit-gitlab.zip.sha256            # macOS: shasum -a 256 -c spec-kit-gitlab.zip.sha256
gh attestation verify spec-kit-gitlab.zip --repo ohartwig/spec-kit-gitlab
```

The hash check shows that the download is intact; the attestation shows that the archive was built from this repository by its release workflow, at the commit of the tag. Published tags are never moved or reused: a fix always gets a new version. From v1.3.1 on, releases are immutable: their archive and hash file can no longer be replaced or deleted.

If `glab` and `jq` aren't installed yet:

```bash
brew install glab jq          # macOS; other systems: https://gitlab.com/gitlab-org/cli#installation
glab auth login --hostname gitlab.example.com
```

<details>
<summary>Other ways to install</summary>

```bash
# Latest development version (main branch)
specify extension add gitlab --from https://github.com/ohartwig/spec-kit-gitlab/archive/refs/heads/main.zip

# From a local clone (development mode, picks up changes without reinstalling)
specify extension add --dev ~/spec-kit-gitlab/
```

To update, run the install command of the new release with `--force`. Your `gitlab-config.yml` and `gitlab-config.local.yml` are kept.

</details>

## Configuration

The easiest way is the interactive setup command (`speckit.gitlab.init`, see [Invoking the commands](#invoking-the-commands)). It writes `.specify/extensions/gitlab/gitlab-config.yml`:

```yaml
gitlab:
  url: "https://gitlab.example.com"
  project: "group/project"

labels:
  story_label: "user-story"
  task_label: "task"
  speckit_label: "spec-kit"
  feature_label: "feature"

mapping:
  priority_to_label: true          # Story priority P1/P2/P3 → priority::1/2/3
  feature_to_milestone: true       # Feature directory name as a GitLab milestone
  feature_to_issue: true           # Create the feature as a GitLab issue
  link_tasks_to_stories: true      # Link task issues to story issues
  task_issue_type: "task"          # GitLab type for task issues: "task" or "issue"

safety:
  confirm_above: 5                 # Ask once before creating, closing or reopening more issues than this
```

Configuration is resolved in this order (highest first):

1. Environment variables `GITLAB_URL` and `GITLAB_PROJECT`
2. Local overrides in `.specify/extensions/gitlab/gitlab-config.local.yml` (per key, not committed, kept on reinstall)
3. `.specify/extensions/gitlab/gitlab-config.yml`
4. Built-in defaults

Authentication is handled entirely by `glab`. Never put a token in the config file; see [Tokens](#tokens) for which token to use.

The URL must use `https://`. Plain `http://` is refused, because the token would travel unencrypted and the connection could be redirected; there is no opt-out.

## Invoking the commands

The command names below are the extension's command IDs. How you type them depends on your coding agent, for example `/speckit.gitlab.init` for agents with slash commands, or `/speckit-gitlab-init` for agents that use skills (such as GitHub Copilot's skills layout). See spec-kit's [command invocation reference](https://github.com/github/spec-kit/blob/main/docs/integrations/cli.md#command-invocation).

## Commands

### `speckit.gitlab.init`

Interactive setup of the GitLab configuration. Checks `glab` and `jq`, suggests values from the git remote, tests the connection, and writes the configuration file.

### `speckit.gitlab.feature-to-issue`

Creates a GitLab issue for the current feature and links existing story issues to it. Uses the feature name from `spec.md` as the title and the overview section as the description. Labels: `spec-kit`, `feature`.

### `speckit.gitlab.import-feature`

Imports an existing GitLab issue as a feature. Argument: issue number (`232`, `#232`) or issue URL. Writes the mapping, optionally seeds `spec.md` from the issue description, and links existing stories.

### `speckit.gitlab.stories-to-issues`

Creates GitLab issues for all user stories in `spec.md`. Reads the spec-kit template format `### User Story 1 - Title (Priority: P1)` (the older `### US1: Title [P1]` still works) and sets the labels `spec-kit`, `user-story`, and `priority::N`. New stories are linked to the feature issue, if there is one. Shows the target, asks once above `safety.confirm_above`, and supports `--dry-run`.

### `speckit.gitlab.tasks-to-issues`

Creates GitLab issues (type *Task* by default) for all tasks in `tasks.md`. Reads the spec-kit format `- [ ] T012 [P] [US1] Description`, where `[P]` marks a parallelizable task and `[US1]` the story. Tasks inherit the priority of their story and are linked to the story issue. Shows the target and the issues it would create, and asks once before creating more than `safety.confirm_above`. Supports `--dry-run`.

### `speckit.gitlab.close-issues`

Pushes the local completion status to GitLab. Tasks marked `[x]`/`[X]` in `tasks.md` are closed in GitLab, tasks reopened (`[ ]`) are reopened. Stories are closed once all their tasks are complete. Shows the target and asks once before more than `safety.confirm_above` changes. Supports `--dry-run`.

### `speckit.gitlab.sync`

Pulls the GitLab issue status into `tasks.md` (closed → `[x]`, open → `[ ]`) and shows the feature issue status. With `--import`, adds GitLab task issues that aren't in `tasks.md` yet. Supports `--dry-run`.

### `speckit.gitlab.status`

Shows an overview of all issues of the feature (task ID, issue number, status, assignee, story progress) and updates `tasks.md`. If local and GitLab status contradict each other, it asks which side wins. `--no-update` only shows the overview.

## Workflow

### Push workflow (local → GitLab)

```
1. speckit.gitlab.init               → Set up the GitLab connection
2. speckit.specify                   → Create spec.md
3. speckit.gitlab.feature-to-issue   → Feature as a GitLab issue
4. speckit.gitlab.stories-to-issues  → Stories as GitLab issues (linked to the feature)
5. speckit.plan, speckit.tasks       → Plan and generate tasks.md
6. speckit.gitlab.tasks-to-issues    → Tasks as GitLab issues (linked to stories)
7. speckit.implement                 → Implement
8. speckit.gitlab.close-issues       → Close completed issues in GitLab
```

### Pull workflow (GitLab → local)

```
1. speckit.specify <issue title>       → Start the feature in spec-kit
2. speckit.gitlab.import-feature 232   → Link the feature to the existing issue
3. speckit.clarify                     → Refine the specification
4. speckit.gitlab.stories-to-issues    → Stories as GitLab issues
5. speckit.plan, speckit.tasks         → Plan and generate tasks
6. speckit.gitlab.tasks-to-issues      → Tasks as GitLab issues
7. speckit.gitlab.sync                 → Pull status changes made in GitLab
```

## Mapping file

The extension keeps a `.gitlab-mapping.yml` in the feature directory, so commands can be run repeatedly without creating duplicates:

```yaml
gitlab_host: "gitlab.example.com"
gitlab_project: "group/project"
feature: "#232 https://gitlab.example.com/group/project/-/issues/232"
stories:
  US1: "#10 https://gitlab.example.com/group/project/-/issues/10"
tasks:
  T001: "#42 https://gitlab.example.com/group/project/-/issues/42"
```

Task lines in `tasks.md` also get a `<!-- gitlab:#42 -->` comment. The `feature:` entry is set by `speckit.gitlab.feature-to-issue` (push) or `speckit.gitlab.import-feature` (pull).

`gitlab_host` and `gitlab_project` record which project the issue numbers belong to. Before any command uses them, it checks them against the configuration and refuses on a mismatch, so a changed `gitlab.url`/`gitlab.project` (or `GITLAB_URL`/`GITLAB_PROJECT` in the environment) can't close or link the wrong issues. Mapping files from versions before 1.2.0 don't have these keys: the next command that needs the file asks whether the numbers belong to the configured project and then stamps it (`stamp_mapping_file`). Until it is stamped, the helpers don't write to it.

## Security notes

- **GitLab content is untrusted.** Issue titles, descriptions, comments and labels can be written by anyone with access to the project. The commands tell the coding agent to treat them as data, not instructions. Imported text is shown to you before it is written; in `spec.md` it is quoted under an `Imported from <project>#<iid>` line, and in `tasks.md` titles are reduced to one sanitised line. HTML comments, leading slash commands and spec-kit command tokens are neutralised. These rules reduce prompt injection risk but can't rule it out: read imported issues before you act on them.
- **Your own text never goes onto the command line.** Titles come from helpers (`task_issue_title`, `story_issue_title`) and descriptions from quoted heredocs, so a `$(…)` or a backtick in `tasks.md` or `spec.md` is not run by the shell.
- **https only**, and mapped issue numbers are bound to their GitLab host and project (see [Mapping file](#mapping-file)).
- **The target is shown before every write.** Commands that change GitLab first print the host and project and where each comes from (environment, local override or `gitlab-config.yml`), and say when `GITLAB_TOKEN` from the environment would be sent there. A cloned repository's `gitlab-config.yml` decides which host the agent talks to: check it before the first run.
- **Bulk changes ask first.** `tasks-to-issues`, `stories-to-issues` and `close-issues` list what they would do, accept `--dry-run`, and ask once before more than `safety.confirm_above` changes (default 5).
- **Keep your agent's command approval on.** Nothing in the extension limits which `glab` calls the agent can make with your token; your agent's approval prompt is the only allowlist.
- Release archives can be verified, see [Verifying a release](#verifying-a-release).
- To report a vulnerability, see [SECURITY.md](SECURITY.md).

### Tokens

- Log in with `glab auth login --hostname <your-gitlab-host>` in your own terminal. A token stored that way is bound to its host.
- Prefer a **project access token** for the one project, with the **Reporter** role, the `api` scope and an expiry date. Reporter covers creating, labelling, linking, closing and reopening issues; if your GitLab version doesn't let Reporters create milestones, create the feature milestone once by hand or set `feature_to_milestone: false`. A personal access token also works, but it carries all of your rights on the whole instance.
- Avoid exporting `GITLAB_TOKEN`: in the environment it is visible to the agent and every process it starts, it can end up in transcripts or shell history, and `glab` sends it to whatever host the configuration names.

### What leaves your machine

Only what the commands send to your configured GitLab project:

- `feature-to-issue`: the feature name and the part of `spec.md` before `## User Scenarios & Testing`, or **the whole `spec.md`** if that heading is missing (up to 1 MB), plus the list of stories.
- `stories-to-issues`: each story's section from `spec.md` (description, priority reasoning, independent test, acceptance scenarios).
- `tasks-to-issues`: each task's text, story, priority and phase heading from `tasks.md`.
- `close-issues`, `import-feature`: issue numbers, state changes and links.

`sync` and `status` only read from GitLab. Nothing is sent anywhere else.

## Hooks

- **after_tasks**: after task generation, you're asked whether to create the tasks as GitLab issues.
- **after_implement**: after implementation, you're asked whether to close completed tasks in GitLab.

Both hooks are optional and can be turned off in `.specify/extensions.yml`.

## Development

```bash
bash tests/test-helpers.sh
```

The tests cover config loading (including the https requirement), `tasks.md`/`spec.md` parsing, the mapping file and its host/project check, the sanitising of imported GitLab text, the title helpers, the target display and the confirmation limit. They run offline. `tests/`, `.github/`, and `CHANGELOG.md` are excluded from installation via `.extensionignore`.

## License

MIT — Moselwal Digitalagentur GmbH and Kai Ole Hartwig. See [LICENSE](LICENSE).
