# Maintaining Number Theory Papers

## Before every update

1. Read the current root `AGENTS.md` on the target branch first, including for changes made through the GitHub API. Check any additional instructions in the directories you will edit.
2. Read the [catalogue](README.md), the relevant collection README and the paper README. For a new entry, use a neighbouring paper in the same collection as a model.
3. For a paper update, identify the exact version approved for release. Check the title page, author order, theorem statements, source references and disclosures against that version. If another repository is in scope, read its own current instructions before editing it.

## Public files

- Publish only material authorized for public release. A paper entry normally contains its PDF and an English `README.md`. Keep source files, correspondence, working notes, review reports and build files out of the public history unless explicitly authorized for release.
- Follow the existing collection and topic directories. For new paths use short descriptive names with ASCII letters, digits and hyphens. Use the requested PDF filename. Preserve stable URLs when replacing a version and update all affected links if a path must change.
- Keep repository visibility and unrelated papers unchanged. Preserve existing history.

## Catalogue and paper pages

- The root README lists the paper title, authors in the order printed, year, problem collection and PDF. The collection README identifies the original source and links each topic to the relevant page, paper directory and PDF. Update affected entries together and avoid duplicate rows.
- Start the paper README with the exact title, authors and a relative PDF link. State the original question with a source and page when available. Give a separate heading to a quantitative version or other variant when the distinction affects the claim.
- Summarize the main results with their hypotheses, ranges, theorem numbers and remaining cases. Distinguish preprints from journal publications. Preserve the authors' approved disclosure for this paper. End with links back to the collection and the catalogue.
- Use concise English, relative links and GitHub-compatible math. Keep long equations outside tables. Check that Markdown renders inequalities, set braces and absolute values correctly.

## Verification

- Inspect the changed paths and diff before committing. If the branch has advanced, reconcile the latest changes without overwriting another contributor's work.
- Verify the committed files on the target branch. Check navigation from the catalogue through the collection and paper page to the PDF. For a PDF change, confirm the uploaded file opens and matches the approved version. Report the commit and any checks that could not be completed.
