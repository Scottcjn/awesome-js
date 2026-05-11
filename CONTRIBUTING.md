# Contributing to Awesome JS

Thanks for helping improve this JavaScript resource list. This repository is a
curated Markdown index, so contributions should make the list easier to scan,
more accurate, and more useful for JavaScript and TypeScript developers.

## Setup

1. Fork the repository and clone your fork.
2. Create a branch for your change:

   ```bash
   git checkout -b docs/update-js-resource
   ```

3. Edit `README.md` or supporting documentation.
4. Preview the Markdown locally before opening a pull request.

No package install or build step is required for normal documentation updates.

## What to Contribute

Good contributions include:

- JavaScript or TypeScript runtimes, libraries, frameworks, tools, and guides.
- Corrections for stale project names, moved repositories, or broken links.
- Clearer descriptions for existing entries.
- New categories when several high-quality resources do not fit an existing
  section.

Avoid adding:

- Affiliate links, sponsored blurbs, or marketing copy.
- Duplicates of projects that already appear in the list.
- Packages that are unmaintained, unrelated to the JavaScript ecosystem, or
  only useful to a narrow private workflow.
- Links that do not resolve or point only to placeholder pages.

## Entry Style

Use the existing list format:

```markdown
* [Project Name](https://example.com/project) - Short, factual description.
```

Keep descriptions concise and neutral. Mention the runtime, platform, package
type, or special capability when it helps readers compare similar tools.

## Section Guidelines

- Put each entry in the most specific existing section.
- Keep alphabetical order when a section already appears to use it.
- Add a short section description only when it helps explain a new category.
- Keep the table of contents in sync if you add or rename headings.

## Validation

Before opening a pull request, run:

```bash
git diff --check
```

Also manually verify that any new or changed links open successfully. For
larger link updates, `curl -I <url>` is enough to confirm that the target
responds.

## Pull Request Guidelines

When opening a pull request:

- Explain what changed and why.
- List any links you added, removed, or fixed.
- Note how you checked the Markdown or links.
- Keep unrelated formatting changes out of the same PR.

Small, focused pull requests are easier to review and merge.
