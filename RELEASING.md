# Releasing

A release goes live on npm only after two deliberate steps: publishing a GitHub Release, then approving the staged version on npmjs.com. Nothing is released automatically on merge.

## 1. Prepare the release (pull request)

On a branch, for version `X.Y.Z`:

- `package.json` and `package-lock.json`: set `"version": "X.Y.Z"`
  (`npm version X.Y.Z --no-git-tag-version` does both)
- `CHANGELOG.md`: rename `## [Unreleased]` to `## [X.Y.Z] - YYYY-MM-DD`, add a new empty `## [Unreleased]` above it, and update the compare links at the bottom
- `npm run compile` and commit the compiled `.js` / `.d.ts` files

Open a pull request, let CI pass, merge it into `master`.

## 2. Publish (GitHub web GUI)

1. **Releases** → **Draft a new release**
2. **Choose a tag** → type `vX.Y.Z` → **Create new tag: vX.Y.Z on publish**, target `master`
3. Title `vX.Y.Z`; the notes can stay empty (the workflow sets them to a link to the `CHANGELOG.md` section)
4. **Publish release**

The `Release` workflow (`.github/workflows/release.yml`) then:

1. checks that the tag is `v` + the `package.json` version and that `CHANGELOG.md` has a `## [X.Y.Z]` section, and stops otherwise
2. installs, verifies registry signatures, compiles and runs the tests
3. stages the version on npm with `npm stage publish` (Trusted Publishing); it is **not live yet**
4. sets the GitHub Release notes to a link to the `## [X.Y.Z]` section of `CHANGELOG.md` (no duplicated text)

## 3. Approve on npmjs.com

npmjs.com → package `github-api-get` → **Staged Packages** → check the version → **Approve** (2FA code). Only now can people install it.
(CLI alternative: `npm stage list github-api-get` shows the stage id, then `npm stage approve <stage-id>`.) If something is wrong, **Reject** instead.

## If a check fails

Nothing is staged or published: fix it on `master`, delete the release and the tag, and publish again.

## One-time setup

npmjs.com → package `github-api-get` → **Settings** → **Trusted Publisher** → GitHub Actions:
owner `roebi`, repository `github-api-get`, workflow `release.yml`, environment empty.
Leave **allow npm publish** and **allow npm dist-tag** unchecked: the workflow may only stage.
Package access: **Require two-factor authentication and disallow bypass 2fa tokens**.

Docs: [Trusted publishing](https://docs.npmjs.com/trusted-publishers/), [Staged publishing](https://docs.npmjs.com/staged-publishing/), [npm stage](https://docs.npmjs.com/cli/v11/commands/npm-stage/).
