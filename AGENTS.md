# AGENTS.md

MkDocs Material docs site → https://it-gssb.github.io/ (GitHub Pages, deployed by Actions).

## Hard rules
- Repo and site are PUBLIC, history included. Never add secrets, passwords, keys, internal IPs/serials, or personal data about students, parents, or staff. Reference where a secret is stored, never its value.
- Exception: "Last verified" names the person who verified (`YYYY-MM-DD, by <first name>`), with their consent. Their own name only; no other personal data.
- Maintainers edit via the GitHub web UI + PR. Never require a local build to update a page.
- AGENTS.md must be correct at all times, and must use terse language

## Layout
- `docs/`: Markdown pages. `mkdocs.yml`: config + explicit `nav`.
- New page → add it to `nav` in the same change.
- `about-gssb.md`: org context, roles (never personal names), yearly calendar, glossary. Mark guesses *(inferred)*.
- Sections: `common-issues/` (fixes), `aatg/` (AATG exam registration, practice test, parent laptop checklists; `parents-*.md` audience is parents), `it-scripts/` (one page per it-gssb org repo, for engineers), `templates/` (copyable templates + examples for non-engineers).
- Common issues follow `templates/common-issue-template.md`: Symptoms, Quick fixes, Step-by-step fix, Still not working?, Owner, Last verified.
- Repo pages (`it-scripts/`): repo link + summary, then as relevant: Purpose, What's in it, Prerequisites, How to run, Useful context; always Owner, Last verified. Windows commands; `<placeholders>` for IDs/tokens/passwords. New org repo → add page + row in `it-scripts/index.md`.
- How-tos follow `templates/how-to-template.md`: Purpose, Prerequisites, Steps, Troubleshooting, Owner, Last verified.
- `docs/templates/` is excluded by MkDocs by default; `exclude_docs: !/templates/` re-includes it. Keep it.
- UI text (button captions, menu items, email subjects): `code` font, not bold.
- Audience uses Windows only. Write Windows steps; no Mac/Linux tabs. Exception: student laptops (`aatg/practice-test.md`, `aatg/parents-*.md`) may be Windows, Mac, or Chromebook; keep steps browser-based.
- Only enabled markdown extensions work (see `mkdocs.yml`); e.g. no `pymdownx.keys`.

## Build
```sh
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
NO_MKDOCS_2_WARNING=1 .venv/bin/mkdocs build --strict
```
- Must pass `--strict` with zero warnings; CI uses the same command.
- `deploy.yml`: push to main / manual → build + deploy. `pr-check.yml`: PRs → build only.

## Dependencies
- mkdocs-material is maintenance-only (EOL 2027-05-05); successor is Zensical. Planned migration once Zensical is stable.
- Keep pins: `mkdocs-material==9.8.0`, `mkdocs<2` (2.0 is incompatible).
- No third-party plugins; use only built-in Material/pymdownx features (keeps Zensical migration simple).
- No Dependabot. Bump versions only deliberately.
