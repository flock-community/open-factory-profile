# Open Factory Profile 0.1

A profile of the [Open Factory Spec](https://github.com/warpdotdev/open-factory-spec) (OFS) **v0.2.0**. OFS defines the factory as files: workers, skills, stage prompts, blueprint, automations, runners, scorers, benchmarks. This profile adds what a factory needs to be **checked by code** and to **improve itself safely**:

- deterministic checks to leave a stage, and deterministic edges;
- parallel stages and a limit on rework rounds;
- review results in [Open Review Format](https://github.com/flock-community/open-review-format) (ORF);
- skills from other repositories, pinned to a commit;
- versions for the factory, its workers and its skills, and a changelog;
- a learning loop: lessons become pull requests on the factory, accepted only when the eval holds;
- a `claude-code` hook format.

Everything is an OFS `x-` extension, so a factory using this profile is still a valid OFS tree. The key words MUST, SHOULD and MAY are used as in RFC 2119. Schemas: `schema/factory.schema.json`, `worker.schema.json`, `benchmark-task.schema.json` and `skill.schema.json` combine the OFS schema of each file with the profile keys and reject unknown `x-` keys (except `x-warp`). In `factory.yaml` and worker frontmatter that holds for every object in which OFS allows extension keys: a profile key is valid only where its section places it. A name in a free-form map (an MCP server, its `env` and `headers`, a stage, a gate, a param) is not an extension key. `open-factory-profile-0.1.schema.json` defines the keys themselves.

**Design rule.** Code owns the flow; agents may add work, never skip it. A worker may choose *which* edge to follow, but leaving a stage, skipping work and closing findings are decided by checks, not by a model.

## 1. Declaring the profile

`factory.yaml` declares `x-profile: "open-factory-profile@0.1"`.

A runtime that implements this profile MUST enforce every profile key in the factory, or reject the run before any worker starts. A runtime that doesn't implement it will ignore the `x-` keys (OFS lets it), so authors SHOULD back their most important checks with [hooks](#9-hook-format-claude-code) as well, which OFS runtimes must enforce or reject.

## 2. Checks

A **check** is evaluated by the runtime, never by a worker. One of:

| Check | Passes when |
|---|---|
| `{ run: "<command>" }` | The command exits 0 in the run's workspace. `timeout` (seconds) MAY be set |
| `{ orf: "no-open-blocking" }` | The run's review has no thread root with `blocking: true` and status `open`. No `status` is `open`; no `blocking` is not blocking |
| `{ orf: { tagBelow: { id: "<tag>", value: <0–1> } } }` | Every value of that tag, on the diff and on open thread roots, is below `value`: strictly less, from every `by`, for exactly that tag id. A tag without a value doesn't count |

The output of a failed `run` check (last 200 lines) and the failing ORF threads are passed as input to the stage that handles the failure.

## 3. Stage keys

| Key | Meaning |
|---|---|
| `x-check` | `{ checks: [<check>, …], onFail?: <stage> }`. All checks MUST pass before any outgoing edge is followed. `onFail` names the sibling stage that handles a failure; default: the stage itself |
| `x-max-rounds` | How often the stage may start in one run (default 3). One more start opens the [escalation gate](#escalation) instead |
| `x-parallel` | `true`: follow **all** outgoing edges at once instead of the first that holds. Every edge's `when` still documents why |
| `x-join` | List of sibling stages this stage waits for. It starts when each listed stage has finished at least once and none is running |

### Escalation

When `x-max-rounds` is exceeded, the run pauses at an implicit human gate: *"`<stage>` failed `<n>` times; last failure attached. Answer `continue` (one more round), `rework` (back to the stage that failed with your note) or `stop` (end the run as failed)."*

## 4. Edge key

`x-when` on an entry of a conditional `to` list is a [check](#2-checks). The edge is **eligible** only when it passes. The worker's natural-language `when` then chooses among eligible edges.

An edge that leads to **less** checking than a sibling edge (light review instead of full review, skipping QA) MUST have `x-when`. Edges toward more work don't need one.

## 5. Review results (ORF)

Each run has one ORF event log, folded by the runtime. Workers append to it; `orf` checks read its view, with `diff.head` set to the branch head and `diff.ticket` and `diff.run` set by the runtime.

- A worker writes ORF as itself: `author.name` = worker name, `author.version` = the worker's `x-version`, tag `by` = `<worker>@<x-version>`.
- A worker MUST NOT set `resolved` or `wontfix` on a blocking thread it didn't author. The runtime refuses such events (ORF's close-thread policy). The author of a thread is its root's `author.name`; an actor of type `human` may close any thread.

## 6. Skills from other repositories

```yaml
x-skill-sources:
  - repo: github:mattpocock/skills
    commit: 61703f8f71d668e40369940cc95e0d758d02e67b
    include: [engineering/tdd, engineering/code-review]
    into: shared            # or worker:<name>
```

- `commit` MUST be a full 40-character SHA. Branches and tags are not allowed: a skill change is a factory change.
- `include` lists skill directories relative to the source's skill root (`skills/` when present, else the repo root). The skill keeps its directory name.
- `into: shared` behaves as `skills/<name>`; `into: worker:<name>` as `workers/<name>/skills/<name>`. A local skill with the same name wins, which is how a factory overrides a downloaded skill.
- Vendoring (copying the skill into `skills/`) is equally valid. Record the source and commit in the skill's `metadata`.

## 7. Versions and changelog

| What | Where | Format |
|---|---|---|
| The factory | `x-version` in `factory.yaml`, and a git tag `v<version>` on the factory repo | SemVer |
| A worker | `x-version` in its frontmatter | SemVer |
| A local skill | `metadata.version` in its `SKILL.md` frontmatter ([Agent Skills](https://github.com/agentskills/agentskills)) | SemVer |
| A downloaded skill | its `commit` in `x-skill-sources` | SHA |

Changing a worker's prompt or frontmatter bumps its `x-version`; changing a local skill bumps its `metadata.version`. Any change to the tree bumps the factory's `x-version`: **major** for a changed blueprint or check, **minor** for a new worker, skill or stage, **patch** for wording.

`CHANGELOG.md` sits next to `factory.yaml`, newest first, one section per factory version:

```markdown
## 1.4.0 — 2026-12-18
- Lesson: reviewer missed unchecked path variables (PRICE-123, run-42, ORF c4)
- Change: reviewer 1.2.0 → 1.3.0, adds an input-validation step
- Eval: core suite, pass rate 0.82 → 0.86, 5 runs per task; no task regressed
```

Every entry names its lesson, its change and its eval result. Git holds the diff; the changelog holds the *why* and the *evidence*.

## 8. Learning

`x-learning` in `factory.yaml` makes improvement part of the factory:

```yaml
x-learning:
  sources: [retro, orf-noise, eval-failure, escalation]
  proposer: retro
  routes:
    repeated-review-finding: lint-or-architecture-test
    escaped-bug: failing-test-then-fix
    misread-domain-word: glossary
    broken-convention: agents-md
    skill-missed-step: skill
    unclear-ticket: ticket-template
    production-lesson: reliability-checklist
    gate-too-strict-or-loose: human-only
  accept:
    suite: core
    runs: 5
    rule: no-regression
  humanOnly: [factory.yaml, hooks/**, CHANGELOG.md]
```

| Field | Meaning |
|---|---|
| `sources` | Where lessons come from: `retro` (after each run), `orf-noise` (human `noise` tags in ORF), `eval-failure`, `escalation` (an exceeded `x-max-rounds`) |
| `proposer` | The worker that turns lessons into a pull request on the factory repo |
| `routes` | Lesson kind → where the fix goes. A check is preferred over prose. `human-only` means: report, don't propose |
| `accept` | A proposal merges only when this benchmark suite, run `runs` times per task on the old and new factory version, shows no task getting worse (`no-regression`) or a mean pass-rate gain (`improves`) |
| `humanOnly` | Paths the proposer MUST NOT change. Checks, gates and hooks are never changed by the factory itself |

A proposal is a pull request with a version bump and a changelog entry. A human merges it; the eval result is attached as evidence. Auto-merge is out of scope for 0.1.

## 9. Hook format `claude-code`

`hooks: [{ format: claude-code, path: … }]` names a directory holding a `settings.json` with Claude Code's `hooks` and `permissions` keys. The runtime installs it as project settings for every Claude Code session it starts for a worker. Hook events are Claude Code's (`PreToolUse`, `PostToolUse`, `Stop`, `SubagentStop`, …); a hook that exits 2 denies the action. `permissions.deny` rules from all sources are combined; a later source cannot remove them.

## 10. Benchmarks with hidden tests

A benchmark task MAY add:

- `x-hidden-tests`: `{ from, to }`. The directory `from` (relative to the factory root) is copied to `to` (relative to the workspace) **after** the trial's worker finishes, so the worker never sees it;
- `x-check`: [checks](#2-checks) that decide success deterministically. When present, `successCriteria` is only the human-readable description.

## 11. Out of scope

Run state, evidence storage, the controller's API, and the GitHub or Jira wiring are runtime concerns. This profile defines files, not tooling.
