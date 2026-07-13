# CLAUDE.md

Guidance for AI assistants (Claude Code and others) working in this repository.

> **Status: this repository is currently empty.** As of the last update to
> this file, `companion2` contained no source code, build configuration, or
> history beyond this document. The sections below are a **template and set of
> conventions to adopt as the project takes shape** — not a description of code
> that exists today. When real code lands, replace the placeholder guidance in
> each section with specifics and delete this notice.

## How to use this file

- Keep this file accurate. It should describe the repository as it *actually
  is*, not as it is imagined to be. If you make a structural change (new
  top-level directory, new build tool, new test command), update the relevant
  section in the same change.
- Prefer concrete, runnable commands over prose. An assistant should be able to
  copy a command from this file and have it work.
- When something here is out of date or contradicts the code, trust the code
  and fix this file.

## Repository overview

Per the repository description, `companion2` is intended to be a **Discord
bot** ("磚哥哥陪著鬧鬧蓋出來的 Discord Bot"). No implementation has been
committed yet, so the details below are the intended purpose, not a description
of existing code. `companion1` is a sibling repository with the same stated
purpose; document how the two relate once that is decided.

- **Purpose:** A Discord bot (per the repo description). Specific features TBD.
- **Language / runtime:** Not yet chosen. _(Common choices for Discord bots are
  Python with `discord.py` or Node.js with `discord.js`; confirm before
  assuming.)_
- **Primary framework(s):** _TBD_

## Project structure

Once source is added, document the top-level layout here, e.g.:

```
.
├── src/            # application/library source
├── tests/          # automated tests
├── docs/           # documentation
└── ...
```

_Currently there is nothing to document. Update this tree when the first files
are committed._

## Development workflow

Fill these in with the real commands as tooling is introduced:

- **Install dependencies:** _TBD (e.g. `npm install`, `pip install -e .`, `go mod download`)_
- **Build:** _TBD_
- **Run locally:** _TBD_
- **Test:** _TBD (name the test runner and how to run a single test)_
- **Lint / format:** _TBD (name the linter/formatter and whether it must pass before commit)_
- **Type-check:** _TBD_

Until these exist, do not assume any build or test step is available.

## Git conventions

- **Branching:** Do work on feature branches; do not commit directly to the
  default branch.
- **Commits:** Write clear, imperative commit messages that explain the *why*,
  not just the *what*.
- **Pull requests:** Open a PR for review before merging. Keep PRs focused.

## Conventions for AI assistants

- **Don't invent structure.** If asked to describe or modify code that isn't
  here yet, say so rather than fabricating it.
- **Keep this file in sync.** Update the affected section whenever you add
  tooling, directories, or workflows.
- **Small, verifiable steps.** Prefer changes that can be built and tested over
  large speculative scaffolding.
- **Ask when scope is ambiguous.** The intended purpose of this repository is
  not yet documented; confirm before making architectural decisions.
