# reviewing-legal-formalizations

A Claude Code plugin with one skill, [`reviewing-legal-formalizations`](skills/reviewing-legal-formalizations/SKILL.md).
The skill reviews someone's formalization of law or of a contract for errors of interpretation and logic, and re-cuts the passage in L4.

**Status, 15 December 2026: draft v0.**
It has not been reviewed by a lawyer or by the L4 maintainers.
The skill's [README](skills/reviewing-legal-formalizations/README.md) says what was tested and what was not.

## Install

```
/plugin marketplace add legalese/legal-formalization-resources
/plugin install l4-computational-law@legalese
/plugin install reviewing-legal-formalizations@legalese
```

Install `l4-computational-law` as well.
The review skill refers to its two skills, `writing-l4-rules` and `encoding-a-subject`, by name, and does not repeat them.
This plugin does not declare a dependency on `l4-computational-law`, so installing one without the other raises no error.

The skill's checker, `assets/passes_lsp.py`, needs an `l4` binary on the path.
The `encoding-a-subject` skill says how to get one.

## Where things are

This plugin is the `plugins/reviewing-legal-formalizations/` directory of [legal-formalization-resources](https://github.com/legalese/legal-formalization-resources), which is also the marketplace.
Unlike `l4-computational-law`, this directory is written by hand here and is not generated from another repository.
As of 15 December 2026 this directory is the only published copy of the skill.

Until 15 December 2026 the skill sat at `skills/reviewing-legal-formalizations/` in this repository, and that path no longer exists.
A copy made from it keeps working, and does not receive updates.

`l4-computational-law`, which this plugin builds on, is an experimental prototype, and its README says it may be moved, renamed or deleted without notice.
This plugin is a draft too, and its path and packaging may change.

A licence for this directory has not been chosen.
