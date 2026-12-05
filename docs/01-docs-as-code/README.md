# Docs as Code: how this documentation is maintained

This documentation is treated like code. It lives in this repository next to the code it describes,
is written in Markdown with Mermaid diagrams, is versioned by git, and changes in the same commit (or
pull request) as the code change it describes.

## Principles

1. **Same repository, same change.** A code change that changes behaviour, structure or a decision updates the docs in the same commit or pull request.
2. **Plain text only.** Markdown for text, Mermaid for diagrams. No Word files, no images of diagrams that cannot be edited.
3. **Single source of truth.** Each fact lives in one place and is linked from elsewhere. Diagrams live in `03-c4-model/`; arc42 links to them.
4. **Decisions are history.** An accepted ADR is never rewritten. A new decision supersedes it.
5. **Traceable requirements.** Every requirement has an ID in the RTM. The ID never changes or gets reused.
6. **Reviewed like code.** Docs changes get the same review as code changes.
7. **Truthful and current.** Docs describe the code as it is. Anything not confirmed by code or a document is marked `(inferred)`. Outdated docs are a bug.
8. **No secrets.** Docs name environment variables, never their values.

## Where things live

| Folder | Pillar | Contents |
|--------|--------|----------|
| [02-arc42](../02-arc42/README.md) | arc42 | The architecture in 12 sections |
| [03-c4-model](../03-c4-model/README.md) | C4 model | System context, container, component, code and deployment diagrams |
| [04-adr](../04-adr/README.md) | ADR (MADR) | One file per architectural decision |
| [05-rtm](../05-rtm/README.md) | RTM | Requirements traceability matrix |

## When code changes, update the docs

| Change in the code | Update |
|--------------------|--------|
| New feature or user-visible behaviour | RTM: new row with the next free `FR-` ID. arc42 §6 if it adds an important flow. |
| Feature removed | RTM: status `Removed` (keep the row). Remove it from arc42 and C4. |
| New or changed test | RTM: Verification column. |
| New framework, library, database or service | New ADR. arc42 §4. C4 Level 2. |
| New external system or API | C4 Level 1. arc42 §3. |
| New module or major component | C4 Level 3. arc42 §5. |
| Schedule, runner or hosting change | ADR (ADR-0007 covers the current choice). arc42 §7. C4 deployment diagram. |
| Environment variable added, renamed or removed | `.env.example`. arc42 §7 secrets table. C4 deployment notes. |
| Outage, error-handling or validation change | arc42 §8 and §6. RTM rows FR-08, FR-11, FR-12. |
| New risk or shortcut taken | arc42 §11. |
| New domain term | arc42 §12 glossary. |

## Workflow

The owner commits straight to `main`. For a larger change, a pull request is also fine.

1. Change the code and the affected docs (table above) together.
2. For an architectural decision, copy [`../04-adr/template.md`](../04-adr/template.md) to the next number, set `status: proposed`, and include it in the same commit (or pull request).
3. Commit the code and docs together. Check the diff before the commit.
4. When the change is on `main`, set the ADR status to `accepted`, and add its row to the [ADR index](../04-adr/README.md) and to [arc42 §9](../02-arc42/09-architecture-decisions.md).

## Writing an ADR

- Write one when a decision is hard to reverse, affects structure or quality, or someone will later ask "why did we do it this way?".
- File name: `NNNN-short-title-in-kebab-case.md`, next free number, never reused.
- Use the MADR template. Keep it readable in about two minutes.
- Status flow: `proposed` → `accepted` (or `rejected`) → later `deprecated` or `superseded by ADR-NNNN`.
- Never edit the content of an accepted ADR. Write a new one and mark the old one superseded.

## Updating the RTM

- New requirement: a new row with the next free `FR-` or `NFR-` number.
- Fill Design (arc42 or ADR link), Implementation (source paths) and Verification (test paths, or the plain words None (no automated test), without backticks).
- Status: `Implemented`, `Partial`, `Not implemented`, `Unverified` or `Removed`.
- Update the coverage summary and the gaps list.

## Diagrams

- Mermaid code blocks only, so diagrams render on GitHub and diff in reviews.
- Follow the C4 notation in [`../03-c4-model/README.md`](../03-c4-model/README.md): every box has a name, type, technology and one-line responsibility; every arrow has a label.
- Use the same names for the same things in every diagram and page.

## Style guide

- Plain English, short sentences, present tense ("The scraper fetches the listing").
- Relative links between docs files. Repository paths in backticks: `src/main.py`.
- Mark anything not confirmed by code or a document as `(inferred)`.
- No secrets, personal names, private emails or phone numbers. Use roles.
- If a section does not apply, write `Not applicable:` and the reason.

## Review checklist

- [ ] Docs affected by this change are updated (see the table above).
- [ ] A new decision has a new ADR; no accepted ADR was rewritten.
- [ ] New or changed requirements are in the RTM with code and test paths.
- [ ] Diagrams still match the code; names are consistent.
- [ ] All links work and all paths in the RTM exist.
- [ ] No secrets or personal data.

## Automated checks

The repository runs one workflow, `.github/workflows/check-notices.yml`, which runs the bot. It does
not check the docs, and it has no test suite on `main`. Optional tools that fit this setup:

| Check | Tool | Command |
|-------|------|---------|
| Markdown style | markdownlint-cli2 | `npx markdownlint-cli2 "docs/**/*.md"` |
| Broken links | lychee | `lychee docs/` |
| Diagram syntax | mermaid-cli | `npx -p @mermaid-js/mermaid-cli mmdc -i <file>.md -o <out>.md` |
| Leaked secrets | gitleaks | `gitleaks dir docs` |

Not set up in the repo yet. The documentation checker in the skill runs by hand, not in CI.
