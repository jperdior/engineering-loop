---
name: open-pr
description: "Open a GitHub PR for the current branch with a templated body, labels, and a link to the spec. Triggers on \"open a PR\", \"create the PR\", \"submit PR\"."
---

# Open PR

> **Paths.** `<loop>` is the plugin's `loop/` directory, two levels above this skill's own directory
> (`<this skill's base dir>/../../loop`); Claude Code prints the base directory when the skill loads.
> **Names.** The engine's skills are invoked as `/engineering-loop:<name>`; a bare `/<name>` in this
> text means that one, never a host skill sharing the name.

Open a PR for the work already on the current branch (the branch must have commits ahead of the
base).

## Workflow

0. **The base is `main`.**
   ```sh
   BASE="${BASE:-main}"
   ```
   Everything below uses it.
1. **Check branch state**:
   ```sh
   git status
   git log --oneline "origin/$BASE"..HEAD
   git diff "origin/$BASE"...HEAD --stat
   ```
   If the branch has no commits ahead, stop and ask the user. Uncommitted changes mean the PR
   would be incomplete — commit or stash them first.
2. **Push** if not already pushed:
   ```sh
   git push -u origin $(git rev-parse --abbrev-ref HEAD)
   ```
3. **Read the gate commands**, so the test plan lists the real ones: from the spec this branch
   carries when there is one, else from the host's `AGENTS.md` validation section.
   ```sh
   <loop>/parse-ledger.sh .ai/specs/{file}.md --gates
   ```
   When the prompt names a telemetry file, put its markdown table in the body under a
   `## Sessions` heading, as it is: the repository carries no telemetry, so the PR is its record.
4. **Open the PR** with the body template, one test-plan checkbox per gate command:
   ```sh
   gh pr create --base "$BASE" --title "<type>(<scope>): <summary>" --body "$(cat <<'EOF'
   ## What
   <!-- One sentence: what does this PR do? -->

   ## Why
   Implements spec: <!-- .ai/specs/{file}.md — or "N/A" if no spec -->
   Delivery: <!-- the unit from the spec's ## Delivery ledger, and that this PR archives the
                  spec. Omit if no spec. -->

   ## How
   <!-- Key implementation decisions. Skip the obvious. -->

   ## Test plan
   - [ ] `<gate command>` exits 0
   - [ ] Manually tested: <!-- describe the happy path you exercised -->

   ## Checklist
   - [ ] Follows the conventions in the root AGENTS.md and the one nearest the changed code
   - [ ] No import across a boundary the host's conventions forbid
   - [ ] Schema migrations, if any, reviewed — forward and rollback both correct
   - [ ] Generated artifacts, if the host commits any, regenerated and committed with their source
   - [ ] No credentials, tokens or secrets committed
   - [ ] Docs updated for every directory this branch touched (`/sync-context-docs`)
   EOF
   )"
   ```
5. **Apply labels — only ones the repository already has**:
   ```sh
   gh label list --limit 200 --json name --jq '.[].name'
   ```
   Add the labels from that list that fit (a review label, a category such as
   `feature` / `bug` / `refactor` / `security` / `documentation`). A label the repository does
   not define is skipped silently — **never** create one, and never let a missing label fail the
   PR. If the PR is already open, say which labels were applied and which were skipped.
   When the repository defines QA labels (such as `needs-qa` / `skip-qa`), apply exactly one:
   the needs-QA label when the change has behaviour a person should exercise by hand, the skip
   label when it has none (docs, tests, internal refactors).
6. **Report** the PR URL.

## PR Title Convention

`<type>(<scope>): <summary>` — Conventional Commits.

| Type | When |
|------|------|
| `feat` | new behaviour |
| `fix` | bug fix |
| `refactor` | code change with no behavioural change |
| `chore` | maintenance, deps, CI |
| `docs` | documentation only |
| `test` | tests only |
| `perf` | perf improvement |
| `security` | security fix |

`<scope>` is the component or app the change belongs to, in the host's own vocabulary.

## Output

```
✅ PR opened: {URL}
   Title: {…}
   Labels: {applied} (skipped, not defined in this repo: {…})
   Base: {$BASE}
   Head: {branch}
```

## Rules

- NEVER force-push a shared branch.
- Always use a HEREDOC for the body to preserve formatting.
- Always include the spec link in the body if one exists.
- If the branch carries a spec, read its `## Delivery` ledger and state the unit in the body. A
  spec still sitting in `.ai/specs/` with its unit ticked means `/archive-spec` has not run — run
  it before opening the PR, since archival belongs in the delivery PR and nothing archives on
  merge.
- Always check `git status` first.
