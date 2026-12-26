# Maintaining Independent Papers

Read the [repository instructions](../AGENTS.md) first. Then read the [catalogue](../README.md), the [subject index](README.md) and the relevant paper page. Check for instructions in the paper directory before editing it.

## Scope

Include papers on questions developed independently, raised in the literature or suggested by earlier work. Joint papers belong here too. Papers primarily answering a question from a named collection stay with that collection. If a separate paper develops a new question, link the two public papers where useful.

## Adding or updating a paper

1. Check the title and authors against the approved public version. Search the catalogue by title, authors and project link to avoid duplicate entries.
2. For a paper already maintained in a public project, link its title to that project and its PDF to the current public file. Check both links. Leave the original repository untouched and skip creating a local paper directory.
3. For a paper hosted here, create one directory directly under `Independent-Papers/` using a short descriptive name. Keep the English `README.md` and the approved PDF together. Preserve the path and PDF name when updating a version unless a rename is requested.
4. In each locally hosted paper README, give the title, authors, PDF link, question, sources and main results. State the hypotheses and any remaining cases. Explain how a variant differs from the original question. Preserve approved disclosures. Link back to `../README.md` and `../../README.md`.
5. Update the [subject index](README.md), **Independent Research Papers** and **Browse by Research Area** in the [catalogue](../README.md) together. Check the version label, year, author order and destinations across both indexes.

## Research areas

Use these headings in the subject index. Keep them in Markdown and add paper directories only when a paper is hosted here.

- Additive Number Theory
- Additive Combinatorics
- Multiplicative Number Theory
- Analytic Number Theory
- Other Topics

Choose one main area. Give the linked title, PDF, authors and a short description of the problem there. Replace the empty section notice when adding its first paper. In other relevant areas, use a short cross-reference to the same paper. Keep working notes, private links and internal problem numbers out of all public pages.

## Preview and verification

Follow the [Markdown guidelines](../AGENTS.md#markdown-and-readme-previews). Prefer native Markdown headings, lists, emphasis and relative links. Keep LaTeX out of navigation and use math only for notation in the paper description. Preview every changed README, check links in both directions and confirm that the PDF opens. Inspect the diff before committing and verify the files on the target branch afterwards.
