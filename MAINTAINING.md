# Maintaining the unbound-force GitHub Organization

This document covers operational workflows for managing the unbound-force
GitHub organization using two complementary tools: **peribolos** and
**safe-settings**.

## Tool Boundary

| Area | Tool | Config Location |
|------|------|----------------|
| Org membership (admins, members) | peribolos | `org/config.yaml` |
| Team creation, membership, privacy | peribolos | `org/config.yaml` |
| Team-to-repo permission mappings | peribolos | `org/config.yaml` |
| Repo description | peribolos | `org/config.yaml` |
| Repo has_projects | peribolos | `org/config.yaml` |
| Repo default_branch | peribolos | `org/config.yaml` |
| Repo visibility (private) | peribolos | `org/config.yaml` |
| Repo merge strategies | safe-settings | `safe-settings/settings.yml` |
| Repo auto-merge, delete-branch | safe-settings | `safe-settings/settings.yml` |
| Repo has_wiki | safe-settings | `safe-settings/settings.yml` |
| Dependabot alerts and fixes | safe-settings | `safe-settings/settings.yml` |
| Branch protection rules | safe-settings | `safe-settings/settings.yml` |
| Rulesets | safe-settings | `safe-settings/settings.yml` |
| `.github` repo ruleset | **manual** | `rulesets/dot-github-main.json` |

**Why two tools?** Peribolos manages org-level concerns (who is a member,
what teams exist, what permissions teams have). Safe-settings manages
repo-level concerns (how branches are protected, what merge strategies
are allowed, what security features are enabled). This separation follows
the principle of least privilege for their respective GitHub App
permissions.

**Boundary enforcement:** Go tests in `config/boundary_test.go` validate
that neither tool manages fields owned by the other. These tests run on
every PR via CI.

## Common Workflows

### Add or Remove an Org Member

1. Edit `org/config.yaml` -- add/remove the username from the `admins` or
   `members` list (keep sorted alphabetically).
2. If adding, add to the appropriate team(s) as well.
3. Submit a PR. CI validates the config automatically.
4. After merge, peribolos applies the change (push-triggered or daily
   at 05:30 UTC).

### Create a New Team or Change Team Membership

1. Edit `org/config.yaml` -- add/modify the team under the `teams` section.
2. Ensure team members are org members (CI validates this).
3. Ensure admins are listed as `maintainers`, not `members` (CI validates).
4. Submit a PR and merge.

### Add a New Repository

1. Add the repo to `org/config.yaml` under the top-level `repos` section
   with `description`, `has_projects`, and `default_branch` (peribolos-owned
   fields).
2. Add the repo to the appropriate team `repos` mapping.
3. Add the repo to the appropriate suborg file:
   - `safe-settings/suborgs/code-repos.yml` for code repositories
   - `safe-settings/suborgs/non-code-repos.yml` for non-code repositories
4. Add the repo to the matching ruleset `repository_name.include` list
   in `safe-settings/settings.yml`. **Both files must be updated** -- the
   suborg controls settings inheritance, the ruleset controls branch
   protection.
5. Add the repo to `restrictedRepos.include` in
   `safe-settings/deployment-settings.yml`. Safe-settings manages only the
   repos on that allowlist and silently ignores every other repo.
6. Submit a PR. CI boundary tests validate consistency.
7. After merge, peribolos creates the repo and sets team permissions.
8. Trigger `workflow_dispatch` on the "Safe Settings Sync" workflow to
   apply repo settings.

### Transfer an Existing Repository into the Org

Peribolos runs with `--fix-repos`, so it creates any repo in
`org/config.yaml` that does not exist yet. If the config change lands
before the transfer, peribolos creates an empty repo with the same name
and the transfer then fails. Transfer first, then merge:

1. Open the PR with every change from "Add a New Repository", copying
   the repo's current `description` and `has_projects` so peribolos does
   not change them. Leave the PR unmerged.
2. Prepare the repo for the code-repos ruleset: a `CODEOWNERS` file and
   the status checks it will require.
3. Transfer the repo to `unbound-force` (an org admin, since members
   cannot create repositories).
4. Merge the PR. Peribolos adopts the existing repo and applies team
   permissions.
5. Run "Safe Settings Sync" in dry-run mode for the repo alone, then
   apply it.
6. Grant the repo access to any org secrets it needs.

### Change Branch Protection Rules or Rulesets

1. Edit `safe-settings/settings.yml` -- modify the ruleset under `rulesets`.
2. The `safe-settings: code repos` ruleset applies to code repos.
3. Submit a PR and merge.
4. Trigger `workflow_dispatch` to apply.

### Add a Repo-Specific Override

Use repo overrides sparingly. Only create one when a repo needs settings
that differ from its suborg defaults.

1. Create `safe-settings/repos/<repo-name>.yml`.
2. Set only the fields that differ from the suborg/org defaults.
3. Do NOT set peribolos-owned fields (`description`, `has_projects`,
   `default_branch`, `private`, `visibility`).
4. Keep label declarations additive: retain the catch-all label exclusion so
   labels not explicitly managed by Safe Settings are preserved. Treat label
   deletion as a separately reviewed change.
5. Submit a PR. CI boundary tests validate the override.

## Override Validator Policies

Override validators in `safe-settings/deployment-settings.yml` enforce
a security floor:

- **Approver count floor**: Suborg or repo configs cannot lower
  `required_approving_review_count` below the org default. Setting it
  higher is allowed.
- **No admin collaborators**: The `admin` permission cannot be granted
  to collaborators via safe-settings. Use peribolos team membership
  with admin role instead.

**Requesting an exception:** If a legitimate use case requires bypassing
a validator, discuss with org admins. Exceptions require modifying the
validator script in `deployment-settings.yml` via a reviewed PR.

## Local Validation

### Prerequisites

- Go (version in `go.mod`)
- Node.js 22 or newer (for the local Safe Settings runner behavior test)
- `yamllint` (for YAML validation)

### Commands

```bash
# Validate all YAML (peribolos + safe-settings)
make lint

# Run all Go tests (peribolos + boundary)
make test-unit

# Validate only safe-settings YAML
make safe-settings-validate

# Full validation: format, vet, lint, tests, diff check
make sanity
```

## Workflow Scaffold Maintenance

The OpenSpec and Speckit commands, scripts, templates, constitutions, specs, and
schemas are tracked so a fresh clone has complete workflow support. Installer
metadata under `.specify/` and runtime state under `.uf/` are regenerated
locally and are not tracked.

Refresh the scaffold on a dedicated branch so generated changes receive a
separate review from organization configuration:

```bash
specify init --here --force --non-interactive --integration opencode
uf init
git diff -- .opencode .specify openspec AGENTS.md opencode.json
```

Review the diff before committing. Preserve the project constitution, existing
OpenSpec changes, and repository-specific guidance when reconciling upstream
updates. Run `uf doctor` and `make sanity` after the refresh.

## Applying Safe-settings Changes

safe-settings reads its config from the `.github` repo's default branch
via the GitHub API. Config changes must be **merged to main** before
safe-settings can apply them.

### Testing sequence

1. **Local validation** (before PR):
   ```bash
   make test-unit              # boundary tests
   make safe-settings-validate # YAML syntax
   ```

2. **Submit PR** -- CI runs boundary tests and YAML validation.

3. **Merge PR** -- config lands on main.

4. **Dry-run against a single repo** -- go to Actions > "Safe Settings
   Sync" > "Run workflow":
   - Set `dry-run` to `true`
   - Set `repos` to a single repo (e.g., `dewey`)
   - Review the workflow output to see what would change

5. **Apply to a single repo** -- same workflow:
   - Set `dry-run` to `false`
   - Set `repos` to the same repo

6. **Apply to all repos** -- same workflow:
   - Set `dry-run` to `false`
   - Leave `repos` empty (applies to all managed repos)

### Rollback

If safe-settings applies incorrect settings:
1. `git revert` the config change and push to main
2. Trigger `workflow_dispatch` with `dry-run=false` -- safe-settings
   reverts to the previous config state
3. Or fix settings manually via the GitHub UI (safe-settings will
   re-apply them on the next sync)

## Triggering Manual Sync

### Peribolos

Go to Actions > "Peribolos: Apply" > "Run workflow". Set `dry-run` to
`true` for a preview, or `false` to apply.

### Safe-settings

Go to Actions > "Safe Settings Sync" > "Run workflow":
- **dry-run**: `true` to preview, `false` to apply (defaults to `true`)
- **repos**: comma-separated list of unique, Safe Settings-managed repos to
  target (e.g., `dewey,gaze`). Invalid, unmanaged, and duplicate names fail
  validation. Leave empty to apply to all managed repos.

### Future automation

After initial validation, the workflow can be extended with:
- `push` trigger on `safe-settings/**` path changes to main
- `schedule` trigger (daily at 06:00 UTC) for drift correction

These triggers are intentionally disabled during the initial rollout to
ensure full manual control.

## Troubleshooting

### Settings not applied after merge

1. Trigger `workflow_dispatch` manually -- safe-settings only runs on
   manual dispatch during initial rollout (no push/schedule triggers).
2. Check the "Safe Settings Sync" workflow run in the Actions tab.
3. Look for errors in the workflow logs (credential expiry, API errors).

### Boundary test failures

Boundary tests fail when:
- A repo in a suborg file does not exist in `org/config.yaml` -- add it
  to peribolos first.
- A repo appears in multiple suborg files -- each repo belongs to exactly
  one suborg.
- A safe-settings config sets `description`, `has_projects`,
  `default_branch`, `private`, or `visibility` -- these are
  peribolos-owned fields.
- A suborg repo list does not match the corresponding ruleset
  `repository_name.include` -- update both files together.

### safe-settings sync errors

Common causes:
- **Credential expiry**: The GitHub App private key may need rotation.
  Update the `SAFE_SETTINGS_PRIVATE_KEY` secret.
- **API rate limits**: The sync may fail if it hits GitHub API rate
  limits. Wait and re-trigger.
- **Invalid YAML**: The workflow validates YAML before applying. Check
  the yamllint output in the workflow logs.
- **safe-settings version issue**: If safe-settings behavior changes,
  check the pinned version in the workflow file.

### Known upstream workarounds

The workflow pins safe-settings 2.1.19 (`6a8b6ae`) and runs a patched
`full-sync.js`. In dry-run (NOP) mode, upstream's `handleResults`
crashes because `payload.check_suite` is undefined outside the webhook
flow. The patch wraps `handleResults`: it records every plugin `ERROR`
result and logged error and fails the step with an `::error::` line for
each, and in dry-run mode it logs the results instead of commenting.
Outside dry-run mode it still calls upstream's, which creates the
Safe-Settings check run. (The earlier patch caught the crash instead,
which also hid dry-run errors: such a run reported success.)

- **Upstream issue**:
  [github-community-projects/safe-settings#818](https://github.com/github-community-projects/safe-settings/issues/818)
- **Upstream fix PR**:
  [github-community-projects/safe-settings#1018](https://github.com/github-community-projects/safe-settings/pull/1018),
  merged by #1047 and released in 3.0.0
- **Search tag**: `TODO(safe-settings-818)` in the workflow file

When we pin to 3.0.0 or later, revert the patched script back to
`npm run full-sync`.

2.1.19 already has the fix for the repo-name race
([safe-settings#851](https://github.com/github-community-projects/safe-settings/issues/851),
fixed by #943), in which a sync of several repos sends another repo's
name in each repository PATCH. A pin older than 2.1.19 needs a patch
for it: zero-dot-force carried one (zero-dot-force/.github#43).

## Excluded Repos

The following repos are excluded from safe-settings management:

- `.github` -- the admin repo (avoids circular dependency). Its
  ruleset is applied by hand from `rulesets/dot-github-main.json`.

### The `.github` ruleset

A push to `main` here changes org membership, teams and every repo's
settings, so `main` is protected by the ruleset
**main: reviewed changes only**:

- one approving review, from a code owner in `CODEOWNERS`, and a new
  approval after any later push
- the `Lint`, `Test` and `Verify peribolos` checks must pass
- no force pushes, and `main` can't be deleted

A code owner must be an org admin, or a member of a team in
`org/config.yaml` with write access or higher to `.github`. GitHub
ignores code-owner approvals from anyone else, and `TestOrgs` in
`config/config_test.go` fails if `CODEOWNERS` lists such a user.

Org admins can bypass it, but only when merging a pull request. Direct
pushes stay blocked for everyone. Each bypass is logged under the
ruleset's **Insights** tab.

`rulesets/dot-github-main.json` is the source of truth, and matches the
zero-dot-force `.github` ruleset. After changing it, apply it with:

```bash
id=$(gh api repos/unbound-force/.github/rulesets \
  --jq '.[] | select(.name == "main: reviewed changes only") | .id')
gh api -X PUT "repos/unbound-force/.github/rulesets/$id" \
  --input rulesets/dot-github-main.json
```

These are listed in `safe-settings/deployment-settings.yml` under
`restrictedRepos` and/or excluded from suborg files.
