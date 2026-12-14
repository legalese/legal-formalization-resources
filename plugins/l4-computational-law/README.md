# L4 Computational Law — plugin bundle

> ## ⚠️ Experimental prototype
>
> This directory is an experiment in packaging the L4 authoring skill so it can
> be used **outside** the [l4-ide](https://github.com/legalese/l4-ide) monorepo,
> whose plugin install otherwise resolves to a clone of the whole l4-ide
> monorepo to deliver the skills and the files they cite.
>
> It has **not been through architectural review**. It is not a supported
> product, it carries no compatibility promise, and it may be **moved, renamed,
> restructured or deleted without notice or deprecation period**. It is
> published from the `plugins/l4-computational-law/` directory of
> [legalese/legal-formalization-resources](https://github.com/legalese/legal-formalization-resources),
> not from a repository of its own.
>
> If you depend on anything here, vendor it: take a copy, pin a commit, and do
> not assume this URL resolves next month. The skill itself is stable and lives
> in l4-ide; it is only this *packaging* that is provisional.

**This directory is generated. Do not edit it by hand.** Every file here was
copied out of [legalese/l4-ide](https://github.com/legalese/l4-ide) by
`etc/build-plugin-bundle.mjs`; edits made here are lost on the next build.
Change a skill in l4-ide under `skills/` and rebuild.

Generated from l4-ide `76c56eec06ae`.

## What is here, and why

`skills/encoding-a-subject/` and `skills/writing-l4-rules/` are the skills:
`writing-l4-rules` teaches the language, and `encoding-a-subject`, where present, is
the workflow for encoding a whole body of law and filing it in legalese/commons.
Everything else is the material the skills **cite**: they teach by worked example,
naming files like `jl4/examples/canon/us/regcf/regcf.l4` in prose rather than
restating them.
Those citations are carried at their original repo-relative paths, so each one
resolves against this bundle root exactly as it resolves against the l4-ide
root. Nothing in the skill text was rewritten.

The set is computed from the skills' own text, not from a maintained list, so
citing a new example carries that example on the next build.

One class is deliberately **not** carried: `jl4-core/libraries/*.l4`, the
standard library. The `l4` binary embeds it at compile time and resolves it
under the `jl4-embedded` scheme, so a copy here would be a second copy of
something the runtime already has -- and a second copy that ages past the
user's binary is worse than none, because an `l4` pointed at a prelude newer
than itself does not report a version mismatch; it fails as cascading
`could not find a definition` errors that read as a broken program.

| | |
|---|---|
| skills | 2 (141 files) |
| cited material | 68 files |
| cited but NOT carried | 5 standard-library files |
| bundle | 5.79 MB |
| the repo it came from | the whole l4-ide monorepo |

That last row is the reason this bundle exists: installing the plugin used to
mean cloning the whole monorepo to deliver the skills and the files they cite.
