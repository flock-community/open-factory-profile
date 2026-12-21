# Proposal: the gate a stack owes, and the catcher of a finding

Status: proposed, 2026-12-21. Not part of the profile: `PROFILE.md` and the schemas do not have these keys, and a factory that uses them does not validate. It becomes profile text when a runtime implements it (flock-factory-tools, DESIGN section 11).

## Why

The profile prefers a check over prose and over a model's judgment. Nothing shows whether a product's checks are there: a factory can tune its reviewers on findings a linter would have raised, and nobody sees it. This proposal lets a factory say what the check of a product on a stack must contain, and has every fixed finding of a run say what could have caught it. ORF 0.1 needs no change: a tag may go on any comment.

## Words

Six things can catch a defect. Four are **checkers**, which need no input chosen for the defect: `lint` (a rule over the source text or its syntax), `static-analysis` (a rule that needs types or data flow, compiler warnings included), `architecture-test` (a rule about what may depend on what, names and places of files), `coverage` (the changed lines were run by no test). The other two are `test`, a test with an input chosen for the defect, and `review`, where no check could tell.

A **fixed finding** of a run is a thread with status `resolved` whose root was written by the worker of a stage with `x-review`, or by an actor of type `human`.

## Factory key: `x-stacks`

A map from a stack's name to `{ when, gate }`.

```yaml
x-stacks:
  kotlin-gradle:
    when: "gradlew"
    gate:
      - kind: lint
        name: detekt runs in check for every module and fails it
        run: "<command>"
        timeout: 900
```

- `when`: a path pattern. The stack applies to a repository that has a file it matches.
- `gate`: one or more requirements `{ kind, name, run, timeout? }`. `kind` is one of the four checkers. `run` is a shell command; the requirement **holds** when it exits 0.
- A runtime's check of a product repository (a doctor) runs every requirement of every stack that applies, in a copy of the repository's `HEAD` that it throws away, so a command may change files: it can ask the build what its check runs, or break a rule and see the check fail. It reports each requirement by kind and name, and the kinds a stack that applies has no requirement for.
- A repository that no stack of a factory with `x-stacks` applies to has an unverified check, and the runtime's check of the repository fails.
- A gate is a check: `x-stacks` is in `factory.yaml`, which no worker changes.

What a product's check contains is the product's (tier 1). What it must contain on a stack is the same for every product on it (tier 2), so it is declared here and not in the product.

## Stage key: `x-classify`

`true`: the stage's worker says what could have caught each fixed finding of the run.

- At the start of the stage the runtime gives the worker every fixed finding: the root, its replies, and the change between the head it was raised at and the head it was resolved at.
- Before it ends, the worker MUST leave exactly one of these tags on each of those roots: `catcher/lint`, `catcher/static-analysis`, `catcher/architecture-test`, `catcher/coverage`, `catcher/test`, `catcher/review`. It takes the first in that order that would have caught the defect. The runtime writes their definitions to the log; a factory does not list them in `x-tags`.
- The tag's `reason` says what: for a checker the rule, by its id where the tool has one, and the file in the product it goes in, both also in the tag's `x_rule`; for `test` the input; for `review` why no check could.
- A worker that ends with a fixed finding without its tag, with two, or with a checker tag without `x_rule`, has failed the stage, like a review stage without a review. The runtime checks this before the stage's checks.
- With no fixed finding the stage is not started and counts as finished.
- The runtime refuses a `catcher/*` tag from a worker of a stage without `x-classify`.
- When the run is published, the runtime lists the proposed checks (kind, rule, file, finding) where the person who decides about the change reads them. The worker changes no file: a product's checks are a person's.

## Benchmarks

A trial's result adds: the findings raised, fixed and open, and the fixed ones by catcher.

A suite's result for one version adds, over all its trials: the fixed findings by catcher, and the **checkable share**: the fixed findings whose catcher is a checker, as a share of the fixed findings that have a catcher. It decides no verdict. A factory reads it before it changes a reviewer: a high share says the gate is where the change belongs.

## Decided against

- **Tool names in the profile** (a `linter: detekt` key). The profile would know every stack's tools and every way to switch one off. A command is one mechanism.
- **Every stack must name all four kinds.** A stack may have no tool for one. The report names the missing kinds.
- **The gate in the product repository.** A product could leave a kind out and pass.
- **Classes a factory defines.** Shares could not be compared between factories, and the kinds of `x-stacks` and the catchers would drift apart.
- **A value on the catcher tag.** Six classes and a reason say it; a number would invite a threshold on a model's guess.
- **The classifying worker writes the check.** `humanOnly` already says checks are not changed by the factory itself; in a product the same holds for its owners.
