# AGENTS.md

For AI agents working on Convito: read this documentation to understand the workflow and
the files you need to know before starting any work.

Convito is a multi-event digital invitation product for Indonesian families — weddings,
birthdays, aqiqah, family gatherings. The repository currently holds the brand only:
there is no application code, package manager, or build yet.

## Project map

- `brand/BRAND.md` — brand rules for UI, assets, and copy. Read it first. Where the two
  disagree, the brand wins on appearance, colour, and how copy is written.
- `brand/logo/*.svg` and `brand/favicon.svg` — the only approved logo files.
- `brand/mobile-size-test.html` — evidence for the size rules. Explains, does not overrule.
- `brand/archive/` — history of decisions. Never copy anything from it into new work.

## Working rules

- **Language.** English for everything written into the repository: application code,
  identifiers, comments, commit messages, and documentation. Indonesian is only for
  conversation with the owner. User-facing product copy is written in Indonesian and
  English.
- **Plan first.** Present the development plan and wait for the owner's approval before
  implementing anything.
- **No commits without permission.** Never run `git commit` or `git push` unless the owner
  asks for it.

## Changing the brand

Edit `BRAND.md`, bump the version in its title, and add the change to its Revisions
section. Move a superseded artefact to `brand/archive/` instead of deleting it.
