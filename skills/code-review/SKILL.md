---
name: code-review
description: "Review code changes (PR, diff, branch, commit) against the host repository's documented conventions, security, and test quality. Runs the verification gate once, after the review and its fix wave. Triggers on \"code review\", \"review this PR\", \"review the diff\", \"review my branch\"."
---

# Code Review

> **Paths.** `<loop>` is the plugin's `loop/` directory, two levels above this skill's own directory
> (`<this skill's base dir>/../../loop`); Claude Code prints the base directory when the skill loads.
> **Names.** The engine's skills are invoked as `/engineering-loop:<name>`; a bare `/<name>` in this
> text means that one, never a host skill sharing the name.

## Method

Where this skill needs a way of working, it takes, in order: the skill the host's root `AGENTS.md` /
`CLAUDE.md` routes that job to; else a skill in your own skill list that does it; else the steps here.

- **One response, every reviewer.** Dispatch the reviewer agents — three, four when the diff
  touches UI code — in a single response, so they
  run in parallel. Then **stop**: your harness wakes you when each one returns. Never arm a sleep,
  a timer or a background "wait for the reviewers" command, and never re-arm one — polling costs
  wall clock, tells you nothing the arriving result would not, and leaves timers draining into the
  terminal long after the work is done.
- **Acting on a finding.** Verify it against the code before changing anything: open the file, read
  the line, confirm the claim. A finding that is wrong is answered with the technical reason, not
  applied to keep the peace. A suggestion nobody verified is never implemented.

- **The gate runs once, last.** Run `/run-gates` after the review and after any fix wave it
  triggers, never beside the reviewers: a gate run before the fixes proves a tree that no longer
  exists, and a full gate run is the most expensive step in the flow. A review that leads to no
  fixes runs it straight after the findings are merged.

All reviewer agents run with `model: "opus"`. The main thread (current session) synthesises
findings.

Review code changes against:
- The host's documented rules — the root `AGENTS.md` / `CLAUDE.md` and the nearest one to each
  changed directory
- The spec the change implements, when there is one
- Security and data integrity
- Test coverage and code quality

Produce categorised findings (Critical / High / Medium / Low) with `file:line`, then run the
**verification gate** over the tree the review leaves behind.

## Workflow

1. **Scope**: identify the changed files (`git diff --name-only "$BASE"...HEAD`) and group them
   by the directory that governs them.
2. **Context**: read the root `AGENTS.md` / `CLAUDE.md` and the nearest one to each changed
   directory. If the change references a spec under `.ai/specs/`, read it — including its
   Integration Coverage section. If the host keeps a lessons file (known pitfalls, past
   corrections) or design-system rules, the root doc names them: read them too.
3. **Parallel review**: spawn the reviewer agents (below) in one response. They analyse the diff
   statically; no gate runs yet.
4. **Backward-compatibility gate**: check every change for contract-surface impact. Flag a break
   as **Critical** unless a deprecation path is provided.
5. **Checklist**: apply [references/review-checklist.md](references/review-checklist.md). Flag
   with severity + file + line + fix.
6. **Lessons**: check every entry of the host's lessons file against the diff; a change that
   repeats a recorded pitfall is a finding citing the lesson's id.
7. **Merge findings**: combine the reviewers' findings + the BC gate + the checklist + the lessons.
   Deduplicate — the same `file:line` reported by several agents keeps the highest severity.
8. **Fix wave**, when findings call for one: apply it (one wave, verified finding by finding, as
   **Acting on a finding** says) with only the targeted tests each fix reaches.
9. **Verification gate**: run `/run-gates` once, over the tree as it now stands — after the fix
   wave, or straight after step 7 when nothing was fixed. When the caller runs the full gates itself
   after the fix wave, skip this step and report the caller's result (see Verification Gate).
10. **Output**: produce the review report in the format below.

## Parallel Reviewer Agents

After loading context (step 2), spawn them simultaneously: Reviewers 1–3 always, Reviewer 4 when
the diff touches UI code. Each receives: the diff, the `AGENTS.md` / `CLAUDE.md` content that
governs the changed directories, the host's lessons file when it keeps one, and the spec if there
is one.

### Reviewer 1 — Architecture & conventions `model: "opus"`
**Role**: You review structural correctness against the rules this repository documents for
itself. You do not review security or test coverage.
**Scope**: every rule the host's `AGENTS.md` / `CLAUDE.md` states — layering, module boundaries,
allowed and forbidden dependency directions, naming, file placement, public-contract discipline
— applied to the changed files. Where the host is silent, judge against the shape of the
surrounding code, and say explicitly that the rule is inferred rather than documented. Also
check the change against the spec: does it build what the spec describes, and nothing the spec
does not?
**Produces**: Architecture findings (Critical / High / Medium / Low).

### Reviewer 2 — Security & data integrity `model: "opus"`
**Role**: You are an application security engineer. Your sole focus is authorisation, input
validation, data integrity and safe credential handling. You do not review architecture or test
coverage.
**Scope**: OWASP-style review of the diff — authorisation declared on every new or changed
endpoint and every non-public entry point; input validated at the boundary; injection surfaces
(SQL, command, template, path); secrets, tokens and credentials never hard-coded, logged or
committed; PII kept out of logs; schema migrations reviewed for scope and for a working
rollback; retried or asynchronous work idempotent; error responses that do not disclose more
than they must — sign-in, sign-up and password-reset responses never reveal whether an account
exists.
**Produces**: Security findings (Critical / High / Medium / Low).

### Reviewer 3 — Tests & quality `model: "opus"`
**Role**: You review whether the change is tested and whether the code earns its place. You do
not review architecture or security.
**Scope**: every case in the spec's **Integration Coverage** has a test; new behaviour and every
risk path are covered; tests assert behaviour rather than implementation and are independent of
each other and of ordering; no `.only`, skipped tests, or debug output left behind; dead code,
unreachable branches and commented-out blocks; logic duplicated from somewhere that already has
it; error paths handled rather than swallowed.
**Produces**: Test and quality findings (Critical / High / Medium / Low).

### Reviewer 4 — UI (only when the diff touches UI code) `model: "opus"`
**Role**: You review user-facing interface code. You do not review backend architecture or
security.
**Scope**: the server/client boundary, where the host's UI framework has one — each client-side
component justified by interactivity or a browser API; the host's design-system rules and tokens
rather than hard-coded colours, sizes or spacing; no hard-coded user-facing string where the host
localises its UI; calls to the host's API through its typed client where it has one, never a raw
request; dialogs that submit on Cmd/Ctrl+Enter and close on Escape, unless the host documents
otherwise; loading, error and empty states for every view that fetches; forms built the way the
host's conventions name.
**Produces**: UI findings (Critical / High / Medium / Low).

## Verification Gate (MANDATORY)

**NEVER claim "ready to merge" without running the gate.** Run it once, after the review and its
fix wave (workflow step 8), never in parallel with the reviewers.

Invoke `/run-gates`. It reads the gate commands from the spec this branch carries (`## Gates`),
else from the host's `AGENTS.md` validation section, and dispatches each as a parallel subagent.

Rules:
- Every failure is a finding, even when it also fails on the base. If it fails on the branch,
  CI fails. Fix it or flag it.
- The review output MUST include actual pass/fail evidence from `/run-gates`.

**When the caller runs the full gates after the fix wave, the review starts none of its own.** A full
gate run can cost tens of minutes, and the branch runs it **once** before the PR. `/implement-spec`'s
closing flow and the delivery loop's review step say so when they invoke this skill: they run
`/run-gates` after the fix wave, over the code that will actually ship. Then the review is static,
each fix in the wave is proved by the targeted tests it reaches (the host's targeted test commands,
as its `AGENTS.md` / `CLAUDE.md` documents them), and the Verification table carries the caller's
`/run-gates` result. Any other invocation — a review of a branch on its own — runs the gate as
above.

## Output Format

```markdown
# Code Review: {PR title or change description}

## Summary
{1-3 sentences: what the change does, overall assessment}

## Verification

| Gate | Status | Notes |
|------|--------|-------|
| `{gate command from the spec}` | PASS/FAIL | |

## Findings

### Critical
{Security hole, data loss, contract break without a deprecation path, a documented rule broken
in a way that cannot be merged.}

### High
{Convention violation with real consequences, missing test on a risk path, missing authorisation
declaration, a spec requirement not built.}

### Medium
{Convention violation, suboptimal pattern, duplicated logic, missing best practice.}

### Low
{Style suggestion, minor improvement, nit.}

## Backward Compatibility

- [ ] No public API route, message or event name renamed or removed
- [ ] No response field removed (additive only)
- [ ] No database column or table renamed or removed (additive only)
- [ ] No exported type or function signature broken
- [ ] No configuration key renamed without a fallback
- [ ] No service or container identifier renamed
- [ ] Deprecation path provided where a break was unavoidable

## Checklist

(See `references/review-checklist.md`; mark passing items `[x]`, failing `[ ]` with explanation.)
```

## Severity

| Severity | Criteria | Action |
|----------|----------|--------|
| Critical | Security, data integrity, contract break without a deprecation path, a documented boundary rule violated | MUST fix before merge |
| High | Convention violation with real consequences, missing test on a risk path, missing authorisation, spec requirement not built | MUST fix before merge |
| Medium | Convention, suboptimal pattern, duplication, missing best practice | Should fix |
| Low | Style, nit | Nice to have |

## Rules

The host's documented rules are the standard — the root `AGENTS.md` / `CLAUDE.md`, the nearest
one to each changed directory, and the host's lessons file. A finding that cites no documented rule and no spec
requirement is at most **Low**, and says so.

**A fix wave stays inside the spec's scope.** When the review is followed by fixes, they touch the
unit's own code and tests. A finding against a host skill, an `AGENTS.md` or any other doc beyond
what the spec names — a template that teaches the wrong thing, a rule the change revealed as
incomplete — is written into the review as a **proposal**, with the exact edit, and not applied.
The user approved the spec's scope at gate 1; a doc change they did not see there is theirs to
approve on the PR, not the reviewer's to make.
