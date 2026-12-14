# Contributing

How to contribute to any Camus Labs repository. A repository's own `CONTRIBUTING.md` adds its specific steps and
checks, and wins where the two differ.

## Making a change

1. Branch off `main` as `<type>/<slug>`, e.g. `feat/check-frontmatter`.
2. Make the change. Follow the style of the existing code.
3. Run `npx markdownlint-cli2 --fix "**/*.md"`.
4. Open a pull request to `main` titled `type(scope): description`, e.g. `fix(ci): retry the login step`.
   The scope is required. Add `!` before the colon for a breaking change.
5. A code owner approves it and merges it with **Squash and merge**: the title becomes the commit on `main`.

## Releases

release-please keeps a release pull request open with the next version and changelog. Merging it creates the
`vX.Y.Z` tag and the GitHub Release.

| Pull request title | Release |
| ------------------ | ------- |
| any type with `!`  | major   |
| `feat`             | minor   |
| `fix`, `perf`      | patch   |
| any other type     | none    |

- Never edit `CHANGELOG.md` or `version.txt` by hand.
- CI does not run on the release pull request; the code owner merges it with the bypass.

## Checks

Every pull request runs `Check: PR Title`, `Scan: Secrets`, `Lint: Actions`, and `Lint: Markdown`, required
across the organization, plus any checks the repository adds.

## Security

Never commit secrets, `.env` files, or concrete IDs (tenant, subscription, object, or client). See `SECURITY.md`.
