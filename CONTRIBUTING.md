# Contributing

Additions and corrections are welcome as pull requests or issues. The readers of this list check claims, so the rules are about accuracy.

## What can be listed

- Sources about Rattle, AnTT or the x86 model: documentation, papers, talks, write-ups.
- Tools that work with them.
- Projects that contain Rattle or AnTT code.

## Rules for an entry

1. **Open it first.** Read the page or the repository before proposing it. Do not add something from its title or description.
2. **It must have content.** A repository with only a README stating intentions, a name reservation, or an unmodified copy of upstream is not listed. A design document with no implementation is not listed either.
3. **One line, and it must be true today.** Describe what is there, not the roadmap. If the project's own README says it is unfinished, untested or not compiled, the line says so too.
4. **Say what was checked.** "Proved" means a proof checker accepted it. If only AnTT checked a part, or nothing was compiled, write that. Do not write "verified" for code that was only compiled with `--unproved` or with rustc.
5. **Mark unofficial things as unofficial.** Nothing here may suggest a connection to Anthropic that does not exist.
6. **Papers** are listed only if upstream cites them (in its README, `rattle/RELATED_WORK.md` or `antt/docs/sources.md`) or if they are about Rattle itself. Link the publisher's DOI or the authors' own page, and check that the link resolves to the paper you mean.
7. **No bulk entries.** Many near-identical repositories from one account get one line at most.
8. **Self-promotion is fine** if the entry follows the rules above. Say in the pull request that the project is yours.

## Format

```markdown
- [name](https://link) - One sentence that says what it is and how far it got.
```

Put the entry in the section that fits and keep the section's existing order. English, no emoji, no badges.

## Corrections and removals

If an entry is wrong or out of date, open an issue or a pull request with a link that shows the current state. Entries whose links die, or whose description is no longer true and cannot be fixed, are removed. Authors can ask for their own project to be removed at any time.
