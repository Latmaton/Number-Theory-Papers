# Maintaining Number Theory Papers

## Before every update

1. Read the current root `AGENTS.md` on the target branch first, including for changes made through the GitHub API. Check any additional instructions in the directories you will edit.
2. Read the [catalogue](README.md), the relevant section README and any existing paper README. For independent papers, read the [directory instructions](Independent-Papers/AGENTS.md) and [subject index](Independent-Papers/README.md) before editing either index. For a new entry, use a neighbouring paper as a model.
3. For a paper update, identify the exact version approved for release. Check the title page, author order, theorem statements, source references and disclosures against that version. If another repository is in scope, read its own current instructions before editing it.

## Where a paper belongs

- Give each paper one full catalogue entry. Keep papers tied to a named problem collection in that collection. Use [Independent Papers](Independent-Papers/) for other work, including joint papers and standalone extensions of earlier questions.
- For a paper maintained in a separate public repository, link to the project and its current public PDF. Leave its files, history and visibility unchanged unless the user requests work there. Do not mirror the PDF here.
- A paper can address more than one problem or research area. Link to the same paper from each relevant topic or collection. Keep a separate entry for each distinct paper on the same question.

## Public files

- Publish only material authorized for public release. A paper entry normally contains its PDF and an English `README.md`. Keep source files, correspondence, working notes, review reports and build files out of the public history unless explicitly authorized for release. Omit private identifiers, links to private records and internal ratings.
- Follow the existing collection and topic directories. For new paths use short descriptive names with ASCII letters, digits and hyphens. Use the requested PDF filename. Preserve stable URLs when replacing a version and update all affected links if a path must change.
- Keep repository visibility and unrelated papers unchanged. Preserve existing history.

## Catalogue and paper pages

- List each paper under **Papers by Problem Collection** or **Independent Research Papers** in the root README. Link the exact title to the paper page or project. Give the year of the linked version and a labelled PDF link. Use a verified year and distinguish preprints from published versions.
- In the root README’s **Authors** column, list every author in the order printed in the paper. Use given-name initials with periods followed by the full surname, as in `Y. Ding and H. Liu` or `Y. Ding, H. Li, H. Liu and Z. Zhang`. Use this format when adding or updating entries in either section. Keep full author names on individual paper pages and in the independent papers index.
- In **Browse by Research Area**, include papers from both sections. Use short topic links. Keep the root catalogue, subject links and relevant section README in sync in the same commit.
- For a named collection, link its heading to the collection directory. Its README identifies the original source and links each topic to the relevant page, paper directory and PDF.
- Start each locally hosted paper README with the exact title, authors and a relative PDF link. State the original question with a source and page when available. Give a separate heading to a quantitative version or other variant when the distinction affects the claim.
- Summarize the main results with their hypotheses, ranges, theorem numbers and remaining cases. Distinguish preprints from journal publications. Preserve the authors' approved disclosure for this paper. End with links back to the collection or subject index and the catalogue.
- Write concise English. When a paper addresses problems from several collections, cite each public source and explain the precise scope of each result. Keep internal assessments and review notes out of the catalogue.
- For a new proof or a substantive revision, check the review status of the version being described. Distinguish a claimed result, an independently checked proof and a journal publication. A preprint listing alone does not establish verification or priority.

## Markdown and README previews

**Use native GitHub Markdown wherever it can express the content.** Apply this to every README, including catalogue and collection pages, and to other Markdown files.

- Use headings, paragraphs, lists, emphasis, simple tables and relative links. Leave blank lines around blocks. Use plain text for titles, author names, theorem numbers and citations. Avoid raw HTML, layout tricks and pasted LaTeX document structure.
- Reserve math for actual notation. Use `$...$` for short expressions and a fenced `math` block or `$$` on separate lines for displays. Use one delimiter style per expression. Put long formulas outside lists and tables when that makes them easier to read.
- Expand manuscript macros. For example, write `$\mathcal{A}$` and `$\mathrm{rad}(n)$`. Replace `\section`, `\begin{theorem}`, `\ref` and `\cite` with headings, bold labels, verified numbers and Markdown links. Keep the mathematical meaning and hypotheses intact.
- Keep table cells short. Escape literal pipes as `\|` in text. For mathematical bars use `\lvert A\rvert` or `\mid` as appropriate, or move the expression below the table.
- Preview each edited README. Check headings, list indentation, table columns, links, dollar delimiters, braces, subscripts, inequalities and absolute values. Simplify broken markup and check again. If GitHub preview is unavailable, check a local GitHub Flavored Markdown rendering and flag anything still unverified, especially math rendering.

## Verification

- Inspect the changed paths and diff before committing. If the branch has advanced, reconcile the latest changes without overwriting another contributor's work.
- Verify the committed files on the target branch. Check navigation from the catalogue through the section and paper page to the PDF. Check heading anchors, return links and any external project and PDF links affected by the change. For a PDF change, confirm the uploaded file opens and matches the approved version. Report the commit and any checks that could not be completed.
