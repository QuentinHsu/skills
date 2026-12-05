# PR Template Detection

Prefer the repository's own PR template over the fixed heading map.

## Lookup Order

Use the first match; read-only, never create or modify template files.

Filenames are case-sensitive, and templates commonly use `PULL_REQUEST_TEMPLATE.md` while some repositories use the lowercase spelling. Never conclude that no template exists from one guessed path. List the directory or test both spellings:

```bash
# Current working tree.
ls .github/pull_request_template.md .github/PULL_REQUEST_TEMPLATE.md \
   docs/pull_request_template.md docs/PULL_REQUEST_TEMPLATE.md \
   pull_request_template.md PULL_REQUEST_TEMPLATE.md 2>/dev/null

# The target owner's community health repo.
gh api repos/<owner>/.github/contents --jq '.[].name'
gh api repos/<owner>/.github/contents/.github --jq '.[].name'
gh api repos/<owner>/.github/contents/docs --jq '.[].name'
```

1. Current working tree, in this order:
   - `.github/pull_request_template.md`
   - `.github/PULL_REQUEST_TEMPLATE.md`
   - `docs/pull_request_template.md`
   - `pull_request_template.md`
   - `PULL_REQUEST_TEMPLATE.md`
2. `.github/PULL_REQUEST_TEMPLATE/` directory (multiple templates):
   - pick the one whose name or content best matches the PR type
   - if several match equally, ask the user which to use
3. If the PR targets an `upstream` remote (e.g. a fork), and nothing is found locally, read from the upstream base branch:
   `git show upstream/<base>:<path>` for the paths above
4. If the target repo has no template, check the owner's community health repo: `<owner>/.github`, where `<owner>` is the owner of the target repo (the upstream owner in a fork workflow). Read-only, via `gh api repos/<owner>/.github/contents/<path>` (default branch), using the same paths and order as step 1 (root-level, `.github/`, `docs/`), then the `PULL_REQUEST_TEMPLATE/` directory as in step 2
   - list the directory with `gh api repos/<owner>/.github/contents/<dir>` instead of guessing a filename; repositories commonly keep `.github/PULL_REQUEST_TEMPLATE.md` (uppercase), and the file names are case-sensitive
   - if the `.github` repo does not exist or is not accessible, treat it as not found and continue; do not error out
   - a template found here applies as the repository PR template and follows the Filling Rules below

If nothing is found, fall back to [pr-heading-map.md](./pr-heading-map.md).

## Reporting

State which source supplied the template (the working tree, `<target-remote>/<base>`, or `<owner>/.github`), or that no template was found. A lookup that silently skips a source is a failed lookup.

## Filling Rules

- Keep the template's headings, order, comments, and checklists as written; do not rename, drop, or reorder sections
- Fill each section from the actual diff and commits; remove HTML placeholder comments only where the section is filled
- Checklist items: check (`[x]`) only items the diff or commit history actually supports; leave the rest unchecked
- Sections that do not apply: keep the heading and write `N/A`
- Linked issues (e.g. `Closes #`): fill only when the issue number is known from commits or user input; otherwise leave blank
- Do not add sections the template does not have

## Language

- The template is authoritative for headings: keep them verbatim in every language version
- Write the body content of each version independently in its own language (see [bilingual-output.md](./bilingual-output.md))
- If the template is written in a single language and the user did not ask for bilingual output, output one description in the template's language

## Title

The PR Title still follows `type(scope): subject`, unless the template or a repository convention file explicitly prescribes another title format.
