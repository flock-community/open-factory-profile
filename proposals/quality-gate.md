# Proposal: the gate a stack owes, and the catcher of a finding

Status: built. `x-stacks` is profile text since 2026-12-21 (section 12), `x-classify` and the benchmark numbers since 2026-12-22 (sections 14 and 11). What remains here is why, and what was decided against.

## Why

The profile prefers a check over prose and over a model's judgment. Nothing shows whether a product's checks are there: a factory can tune its reviewers on findings a linter would have raised, and nobody sees it. This proposal lets a factory say what the check of a product on a stack must contain, and has every fixed finding of a run say what could have caught it. ORF 0.1 needs no change: a tag may go on any comment.

## Decided against

- **Tool names in the profile** (a `linter: detekt` key). The profile would know every stack's tools and every way to switch one off. A command is one mechanism.
- **Every stack must name all four kinds.** A stack may have no tool for one. The report names the missing kinds.
- **The gate in the product repository.** A product could leave a kind out and pass.
- **Classes a factory defines.** Shares could not be compared between factories, and the kinds of `x-stacks` and the catchers would drift apart.
- **A value on the catcher tag.** Six classes and a reason say it; a number would invite a threshold on a model's guess.
- **The classifying worker writes the check.** `humanOnly` already says checks are not changed by the factory itself; in a product the same holds for its owners.
