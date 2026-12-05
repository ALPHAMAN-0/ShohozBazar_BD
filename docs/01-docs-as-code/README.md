# Docs as Code: how this documentation is maintained

This documentation is treated like code. It lives in this repository next to the code it describes,
is written in Markdown with Mermaid diagrams, is versioned by git, and changes in the same commit (or
pull request) as the code change.

## Principles

1. **Same repository, same change.** A code change that changes behaviour, structure or a decision
   updates the docs in the same commit (or pull request).
2. **Plain text only.** Markdown for text and Mermaid for diagrams. No Word files and no pictures of
   diagrams that cannot be edited.
3. **Single source of truth.** Each fact lives in one place and is linked from elsewhere. Diagrams live
   in `03-c4-model/`, and arc42 links to them instead of copying them.
4. **Decisions are history.** An accepted ADR is never rewritten. A new decision supersedes it.
5. **Traceable requirements.** Every requirement has an ID in the RTM. The ID never changes or gets
   reused.
6. **Reviewed like code.** Docs changes get the same review as code changes.
7. **Truthful and current.** The docs describe the code as it is. Anything inferred is marked
   `(inferred)`. Outdated docs are a bug.
8. **No secrets.** The docs name environment variables and settings, never their values. The app reads
   no environment variables. Demo passwords are not copied into the docs.

## Where things live

| Folder | Pillar | Contents |
|--------|--------|----------|
| [02-arc42](../02-arc42/README.md) | arc42 | The whole architecture in 12 sections |
| [03-c4-model](../03-c4-model/README.md) | C4 model | System context, container, component, code and deployment diagrams |
| [04-adr](../04-adr/README.md) | ADR (MADR) | One file per architectural decision |
| [05-rtm](../05-rtm/README.md) | RTM | The requirements traceability matrix |

The project's own files that are not part of this documentation are listed in the
[documentation index](../README.md#other-documentation).

## When code changes, update the docs

| Change in the code | Update |
|--------------------|--------|
| New feature or user-visible behaviour | RTM: a new row. arc42 section 6 if it adds an important flow |
| Feature removed | RTM: status `Removed` (keep the row). Remove it from arc42 and the C4 pages |
| New or changed test | RTM: the Verification column |
| New framework, library, database or service | A new ADR. arc42 section 4. C4 Level 2 |
| New external system or API | C4 Level 1. arc42 section 3 |
| New module, layer or major component | C4 Level 3. arc42 section 5 |
| New entity, or a change to the stored data | C4 Level 4 (domain model). arc42 section 8 (persistence) |
| Deployment, run steps or settings change | arc42 section 7. C4 deployment diagram |
| Authentication, logging, error handling or validation change | arc42 section 8 |
| New risk or shortcut taken | arc42 section 11 |
| New domain term | arc42 section 12 (glossary) |

## Workflow

1. Change the code and the affected docs (table above) together.
2. For an architectural decision, copy [template.md](../04-adr/template.md) to the next number, set
   `status: proposed`, and include it in the same commit (or pull request) as the code change.
3. Review the code and the docs together, with the checklist below.
4. When the change lands, set the ADR status to `accepted`.

## Writing an ADR

- Write one when a decision is hard to reverse, affects the structure or a quality goal, or someone
  will later ask "why did we do it this way?".
- File name: `NNNN-short-title-in-kebab-case.md`, the next free number, never reused.
- Use the MADR template. Keep the record readable in about two minutes.
- Status flow: `proposed`, then `accepted` (or `rejected`), then later `deprecated` or
  `superseded by ADR-NNNN`.
- Never edit the content of an accepted ADR. Write a new one and mark the old one as superseded.
- Add the new ADR to the [ADR index](../04-adr/README.md) and to
  [arc42 section 9](../02-arc42/09-architecture-decisions.md).

## Updating the RTM

- A new requirement gets a new row with the next free `FR-` or `NFR-` number.
- Fill in the Design column (an arc42 or ADR link), the Implementation column (source paths) and the
  Verification column (test paths, or the plain words None (no automated test), without backticks).
- Status is one of `Implemented`, `Partial`, `Not implemented`, `Unverified` or `Removed`.
- Update the coverage summary and the gaps list.

## Diagrams

- Mermaid code blocks only, so that diagrams render on GitHub and show their changes in review.
- Follow the C4 notation in [the C4 README](../03-c4-model/README.md): every box has a name, a type, a
  technology and a one-line responsibility, and every arrow has a label.
- Use the same names for the same things in every diagram and page. The names are listed in the C4
  README.

## Style guide

- Plain English, short sentences, present tense ("The manager checks the role").
- Relative links between docs files. Repository paths in backticks, for example `manager.py`.
- Mark anything not confirmed by the code or a document as `(inferred)`.
- No secrets, no personal names, no private emails and no phone numbers. Use roles.
- If a section does not apply, write `Not applicable:` and the reason.

## Review checklist

For every commit or pull request that changes the code:

- [ ] The docs affected by the change are updated (see the table above).
- [ ] A new decision has a new ADR, and no accepted ADR was rewritten.
- [ ] New or changed requirements are in the RTM, with code and test paths.
- [ ] Diagrams still match the code, and the names are consistent.
- [ ] All links work, and all paths in the RTM exist.
- [ ] No secrets and no personal data.

## Automated checks

The repository has no CI workflow. The checks below are run by hand:

| Check | What it covers | Command |
|-------|----------------|---------|
| Unit tests | The rules, storage, validation and the window (the window tests need a display) | `python -m unittest discover -s tests -v` |
| Plan check | The app against the project plan, section by section, by driving the window | `python verify_plan.py` |
| Lint rules | Configured in `pyproject.toml` (ruff). Not run by the repository | `ruff check .` (needs ruff installed) |

Optional tools that fit this setup, not yet in use:

| Check | Tool | Command |
|-------|------|---------|
| Markdown style | markdownlint-cli2 | `npx markdownlint-cli2 "docs/**/*.md"` |
| Broken links | lychee | `lychee docs/` |
| Diagram syntax | mermaid-cli | `npx -p @mermaid-js/mermaid-cli mmdc -i <file>.md -o <out>.md` |
| Leaked secrets | gitleaks | `gitleaks dir docs` |

**Evidence:** `pyproject.toml`, `README.md`, `plan.md`, `verify_plan.py`, the folder layout of `docs/`
