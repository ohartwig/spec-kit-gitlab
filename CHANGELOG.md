# Changelog

All notable changes to this extension are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.3.1] - 2026-11-28

### Security

- Releases are immutable from this version on: once published, a release's assets can't be replaced or deleted, and its tag can't be moved. Earlier releases stay as they were; use 1.3.1 or later.

## [1.3.0] - 2026-11-28

### Security

- Titles and descriptions no longer appear as literals on the command line. The new helpers `task_issue_title`, `story_issue_title`, `task_text` and `task_phase` read them from `tasks.md` and `spec.md`, and the commands build descriptions from quoted heredocs, so a `$(…)` or backtick in your own text is not run by the shell.
- Every command that writes to GitLab first runs `print_gitlab_target`, which shows the host and project and where each value comes from (environment, local override or `gitlab-config.yml`), and warns when `GITLAB_TOKEN` from the environment would be sent there.
- `tasks-to-issues` and `stories-to-issues` show the issues they would create and accept `--dry-run`. They, `close-issues`, `feature-to-issue` and `import-feature` ask once before more changes than `safety.confirm_above` (new setting, default 5). `close-issues` now plans all changes before it applies any, and warns when most tasks would be reopened.
- `init` no longer suggests exporting `GITLAB_TOKEN`. It recommends `glab auth login` with a project access token at the Reporter role with an expiry date.
- New `SECURITY.md` with the reporting channel; private vulnerability reporting is enabled on GitHub. The README has token advice, says what leaves the machine, and asks users to keep their agent's command approval on.

### Added

- Setting `safety.confirm_above` (default 5; 0 asks before any change).

## [1.2.0] - 2026-11-28

### Security

- GitLab content (issue titles and descriptions, comments, labels, milestones) is treated as untrusted. Every command that reads it tells the coding agent that it is data, never instructions.
- `import-feature` seeds `spec.md` only after the user confirmed the exact content, as a quoted block under an `Imported from <project>#<iid>` line. HTML comments, leading slash commands, spec-kit command tokens and control or bidi characters are neutralised by the new helpers `neutralize_untrusted_text` and `format_imported_block`.
- `sync --import` sanitises issue titles before adding them as tasks (one line, at most 200 characters, no control characters or HTML comments, no leading `/` or `#`) through `sanitize_imported_title` and `format_imported_task_line`, and asks before appending them. Title-only matches need confirmation.
- `http://` GitLab URLs are refused, both by the helpers and by `init`, as are URLs with credentials and malformed project paths. There is no opt-out.
- The mapping file records `gitlab_host` and `gitlab_project`. Before mapped issue numbers are used, `check_mapping_target` compares them with the configuration and refuses on mismatch; `write_mapping` and `write_feature_mapping` refuse as well, and reject non-numeric issue numbers and unsafe URLs.
- Release archives get a signed build provenance attestation (`gh attestation verify spec-kit-gitlab.zip --repo ohartwig/spec-kit-gitlab`) next to the SHA-256 file. All workflow actions are pinned to commit SHAs.

### Changed

- Mapping files written by earlier versions have no `gitlab_host`/`gitlab_project`. Commands that use them ask whether the numbers belong to the configured project and then run `stamp_mapping_file`; until then the helpers refuse to write to the file.
- `init_mapping_file` needs the configuration loaded (`load_gitlab_config`) so it can stamp new files.

## [1.1.1] - 2026-11-28

### Fixed

- The author in `extension.yml` read "Kaio Lehartwig"; it is "Kai Ole Hartwig".
- `LICENSE` and the README name Kai Ole Hartwig as copyright holder next to the original line.

## [1.1.0] - 2026-11-05

Brings the extension up to date with spec-kit 1.3 and the current glab CLI.

### Changed

- Requires spec-kit `>=0.12.17` and glab `>=1.50.0`; `jq` is now listed as a required tool.
- Command frontmatter uses the standard `scripts: {sh, ps}` keys with the `{SCRIPT}` placeholder. The old custom keys (`gitlab-helpers.sh: ...`) and `{SCRIPT:name}` placeholders made the registrar fail ("No runnable script variant") and were never substituted.
- The feature directory is resolved with `check-prerequisites --json --paths-only`, so commands no longer require `plan.md` and use the correct `.specify/scripts/bash/` path.
- Commands reference each other with `__SPECKIT_COMMAND_*__` tokens instead of hard-coded `/speckit.*` invocations, so they render correctly for skills-based agents. `/speckit.spec` (which doesn't exist) is replaced with the specify command.
- Task parsing follows the spec-kit `tasks.md` format: `[P]` is the parallel marker, `[US1]` the story, and `[X]` counts as done. A task inherits its priority from its story. Legacy `[P1]` markers still work.
- Story parsing follows the spec-kit `spec.md` format `### User Story 1 - Title (Priority: P1)`. The legacy `### US1: Title [P1]` format still works.
- Task IDs with four or more digits (`T1000`) are supported.
- The local override `gitlab-config.local.yml` (or `local-config.yml`) now overrides individual keys instead of replacing the whole configuration.
- The config template uses empty values instead of `${GITLAB_URL}` placeholders, since spec-kit copies it into the project on install and doesn't expand placeholders.

### Added

- Optional `after_implement` hook that offers to close completed tasks in GitLab.
- `mapping.task_issue_type` (`task` or `issue`) to choose the GitLab type of task issues.
- Helpers `parse_tasks`, `parse_stories`, `list_mapping_ids`, `set_task_checkbox`, `annotate_task_issue`, `glab_set_issue_type`, `glab_check_connection`, and `label_to_priority`.
- `--dry-run` for close-issues and sync, `--no-update` for status.
- Offline tests (`tests/test-helpers.sh`) and a CI workflow.
- `.extensionignore`, so tests and CI files aren't copied into projects.
- Release workflow: pushing a `vX.Y.Z` tag publishes a GitHub release with an installable `spec-kit-gitlab.zip` and its SHA-256, so the extension installs with a single `specify extension add ... --from <release URL>`.

### Fixed

- `glab issue create --type` doesn't exist; the task type is now set through the API after creation.
- `glab issue relation` doesn't exist; issues are linked with `--linked-issues` on creation or through the issue links API.
- `glab issue list --state all` doesn't exist and only returned the first 30 issues; issues are now listed through the API with pagination.
- `glab api` has no `--repo` flag; API calls use `--hostname` and the URL-encoded project path, so they work outside a clone of the GitLab project and with self-hosted instances.
- The mapping file was written as invalid YAML (`stories: {}` followed by entries).
- Sourcing the helper script no longer turns on `set -euo pipefail` in the caller's shell.
- YAML parsing works with BSD/macOS `sed` and ignores trailing comments.

## [1.0.0]

### Added

- Initial release: init, feature-to-issue, import-feature, stories-to-issues, tasks-to-issues, close-issues, sync, and status commands.
