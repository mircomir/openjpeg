# AGENTS.md

Guidelines for AI agents working in this repository.

## What this repository is

Unofficial, experimental fork of [OpenJPEG](https://github.com/uclouvain/openjpeg)
(2.5.x base) preparing the **2.6** release. The exact patch release and
the working branch are tracked in `doc/Agents/HANDOFF.md`. The work
consists of
backporting selected upstream security fixes, one at a time, under explicit
user decision. See `doc/Agents/HANDOFF.md` for the current state, the
pending queue, and the decision log.

## Language

- All documentation, code comments, NEWS/CHANGELOG entries, and commit
  messages are written in **English**.
- Repository content must stay generic: no absolute paths, no
  references to the machine the work is done on, and no
  machine-specific toolchain versions or configuration details (the
  repository is public).
- Links between Markdown files must be relative (e.g.
  `[NEWS](NEWS.md)`), never absolute GitHub URLs pinned to a branch:
  the repository is browsed on multiple branches and release tags.

## Handoff

`doc/Agents/HANDOFF.md` is the single source of truth for the work state.
Keep it updated with every change: fix applied, fix evaluated or rejected,
verification results, release steps.

## Backport workflow

- Each upstream fix is reviewed individually; nothing is applied without an
  explicit user decision (apply / apply with regression test / skip).
- Security fixes come first; non-security items are skipped unless the user
  explicitly asks for them.
- Verify the bug claim before applying: static analysis of the code context,
  and a dynamic repro (e.g. an AddressSanitizer build in a temp directory
  outside the repository) when the claim is not obvious.
- Keep backports minimal and faithful to the upstream fix; do not rewrite or
  extend them.
- Keep `NEWS.md` and `CHANGELOG.md` up to date for every applied change
  (fixes, features, build system changes), in the current release
  sections, using the existing style:
  - "Security fixes" bullet;
  - "Merged pull requests" entry with the upstream PR link
    (`https://github.com/uclouvain/openjpeg/pull/NNNN`) and the author.
- Fork-specific links (release/compare pages) use
  `https://github.com/mircomir/openjpeg/...`.
- Commit on the current release branch (tracked in the handoff); name the
  upstream PR number in the commit message.

## Build & test

- CMake + MSVC on Windows; `cl` is not on PATH by default, so build through
  CMake, not manual compiler invocations.
- This fork has no CI; the pre-release check is a full build plus `ctest`.
- Keep the repository clean: temporary verification projects, repro
  programs, and build trees live in a temp directory, never in the working
  tree, and are never committed.
