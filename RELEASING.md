# Releasing

A release is published to npm only when a GitHub Release is published. Nothing is released automatically on merge.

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
3. Title `vX.Y.Z`; the notes can stay empty (the workflow fills them from `CHANGELOG.md`)
4. **Publish release**

The `Release` workflow (`.github/workflows/release.yml`) then:

1. checks that the tag is `v` + the `package.json` version and that `CHANGELOG.md` has a `## [X.Y.Z]` section, and stops otherwise
2. installs, verifies registry signatures, compiles and runs the tests
3. publishes to npm (Trusted Publishing, with provenance)
4. writes the `CHANGELOG.md` section into the GitHub Release notes

If a check fails, nothing is published: fix it on `master`, delete the release and the tag, and publish again.

## One-time setup

npmjs.com → package `github-api-get` → **Settings** → **Trusted Publisher** → GitHub Actions:
owner `roebi`, repository `github-api-get`, workflow `release.yml`.
