# Proposal: analysis and delegation per hunk

Status: proposed, 2026-12-21. `x-analysers` and `x-analyse` with `analysers` and `require` are profile text since 2026-12-21 (section 13), built by flock-factory-tools. The rest is not part of the profile: `PROFILE.md` and the schemas do not have `carry`, `x-hunks` or the checks below, and a factory that uses them does not validate. Each becomes profile text when a runtime implements it (flock-factory-tools, DESIGN section 9) and a factory's benchmark shows the step helps.

## Why

A review stage gets the whole diff. A grade per hunk reaches the reviewer as a list in its input and decides one thing in code: light or full review for all of it. Nothing lets a factory say "this kind of hunk goes to that reviewer", and nothing but a model's grade describes a hunk. This proposal adds programs that describe hunks, and lets code hand hunks to review stages by what was found. ORF 0.1 needs no change for it: the tags are namespaced tags on annotations, a count goes in an `x_` field, and what a reviewer did not look at is the core tag `unexamined`.

## Words

A **hunk** is a hunk of the run's diff, base to the current head, as `git diff` shows it with its default context. A hunk of one head **is the same** as a hunk of another when its path and its lines are equal; the line numbers in its header do not count.

## Factory key: `x-analysers`

Profile text now: `PROFILE.md` section 13, Analysers, factory key `x-analysers`.

## Stage key: `x-analyse`

`analysers` and `require` are profile text now: `PROFILE.md` section 13, stage key `x-analyse`. This proposal adds `carry`: `{ analysers, require?, carry?: [<tag id or ns/*>, …] }`.

- `carry` lists tags of this stage's worker that depend on a hunk's text alone. Before the worker starts, for every hunk that is the same as a hunk of an earlier head, the runtime writes the worker's tags of that list again for the current head, as itself, with the original `by` and head in `x_carried_from`. The worker's input names the hunks that are left; a worker may still tag a carried hunk, and both tags count.

## Stage key: `x-hunks`

The hunks that are a review stage's. One selector, or a list of them (any):

| Selector | Holds for a hunk when |
|---|---|
| `{ hasTag: "<tag or ns/*>" }` | a current annotation on the hunk has the tag |
| `{ tagAtLeast: { id: "<tag>", value: <0–1> } }` | a current annotation on the hunk has the tag with a value at or above `value`, from any `by` |
| `{ rest: true }` | no other stage's `x-hunks` in the scope holds for it |

- Tags count as for `tagBelow`: those given to the diff's current head.
- The runtime gives the stage's worker its hunks, each with the tags and reasons on it, and the worker's own open threads. Hunks that are the same as when this worker last reviewed them are named as seen.
- A stage with no hunk to work on and no open thread of its own is not started and counts as finished. That is code choosing less work, which section 4 allows a condition to do.
- When the stage's review is recorded, the runtime adds `unexamined`, by that worker and with the reason, on every hunk that was not the stage's.
- A stage with `x-hunks` MUST have `x-review: true`. In a scope where any stage has `x-hunks`, exactly one MUST have `{ rest: true }`, so every hunk is some stage's. A stage that fails for want of tags (a hunk without a current annotation) fails like a failed check.

## Checks

| Check | Passes when |
|---|---|
| `{ orf: { everyHunk: "<ns>/*" } }` | as `everyHunk`, for any tag under the namespace, with or without a value; the diff itself needs none |
| `{ orf: "every-hunk-reviewed" }` | every hunk of the diff was examined in the text it has now: a review exists, of the current head or an earlier one, whose author had no `unexamined` tag on that hunk, at a head where the hunk was the same. The failure names the hunks |

## Decided against

- **A selector a worker evaluates.** Which reviewer gets a hunk is then a model's choice.
- **A fixed set of analysers in the profile.** The profile would define each one's rules. A command and a protocol keep it to a page, and a stack can bring its own.
- **Staleness per hunk** in place of carrying. It would change what a tag's `head` means in ORF and make every reader compare file versions.
- **A stage of its own for a check on the analysers' tags.** Every stage is a run of a worker (section 3): it would start a model to do nothing. `require` puts the check where the tags are written.
- **`x-hunks` on any stage.** Only a review leaves a record of what was looked at; a build stage that got "its hunks" could not be checked for it.
