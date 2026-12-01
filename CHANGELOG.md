# Changelog

All notable changes to this project are documented in this file.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project uses [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.4.6] - 2026-12-01

### Security

- `underscore` forced to `^1.13.8` (used by `jsonpath`): fixes unlimited recursion in `_.flatten` / `_.isEqual` (GHSA-qpx9-hpmf-5gmw)
- dev dependencies: `cross-spawn` 7.0.7, `glob` 15, `minimatch` 11

### Removed

- unused runtime dependencies `undici` and `@actions/http-client`
- runtime dependency `node-fetch`: Node's built-in `fetch` is used instead (Node.js 18 or newer)

### Changed

- `@types/jsonpath` moved to devDependencies
- releases are now made manually from a GitHub Release (see `RELEASING.md`), staged on npm with Trusted Publishing and approved by a maintainer on npmjs.com; semantic-release removed

## [0.4.5] - 2026-02-10

Earlier versions: see the [git tags](https://github.com/roebi/github-api-get/tags) and [npm](https://www.npmjs.com/package/github-api-get?activeTab=versions).

[Unreleased]: https://github.com/roebi/github-api-get/compare/v0.4.6...HEAD
[0.4.6]: https://github.com/roebi/github-api-get/compare/v0.4.5...v0.4.6
[0.4.5]: https://github.com/roebi/github-api-get/releases/tag/v0.4.5
