# Open Factory Profile

A profile of the [Open Factory Spec](https://github.com/warpdotdev/open-factory-spec) v0.2.0 for software factories that are **checked by code and improve themselves safely**. A factory using it is still a valid OFS tree: every addition is an `x-` extension.

- **Checks, not judgment.** Leaving a stage, taking a shortcut and closing findings depend on commands and review data, never on a model's opinion. Agents may add work, never skip it.
- **Reviews in [Open Review Format](https://github.com/flock-community/open-review-format).** Checks read the same review log the agents write.
- **Versioned and learning.** The factory, its workers and its skills carry versions. Lessons become pull requests on the factory, merged only when its benchmark shows no regression. A changelog records why and the evidence.
- **Claude Code first.** A `claude-code` hook format, and workers on the `claude-code` harness.

| Path | What |
|---|---|
| `PROFILE.md` | The profile |
| `schema/open-factory-profile-0.1.schema.json` | JSON Schema of every extension key |
| `examples/flock-factory/` | A complete factory: define and deliver blueprint, nine workers, risk-routed review, rework limits, learning loop, eval suite with hidden tests |

This repository contains the profile only. A runtime that enforces it is a separate project.

Status: 0.1 draft.

## License

Apache License 2.0, see [LICENSE](LICENSE). Copyright 2026 Sjors Engels.
