# SchoolCode Docs

Start here for any documentation about this repo.

## Structure

- `releaselog.md` — short bilingual (EN/NL) index of every tagged release.
- `release-notes/vX.Y.Z.md` — narrative release notes per version (Summary, Highlights, Known Issues, Deployment notes).

## Conventions

### Documentation lives next to the work
- Subject- or course-specific notes go in `docs/<subject>/`.
- Code projects live in their own top-level dir alongside `docs/` (add subdirs as the repo grows).
- Every new top-level dir gets a short `README.md` explaining what's inside.

### Documentation is updated in the same commit as the change
- Behaviour change → CHANGELOG `[Unreleased]` bullet in the same commit.
- New doc → linked from `docs/README.md` (this file) in the same commit.

### Release ritual
See `../CHANGELOG.md` and the full procedure in the project-local `CLAUDE.md` (not committed; lives in the working tree).
