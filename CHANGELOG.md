# Changelog

All notable changes to this project are documented in this file. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [3.0.5] - 2026-12-10

### Fixed

- Same contents as 3.0.4. npm was still processing the 3.0.4 upload when the release was retried, so this version was published as well; either can be used.

## [3.0.4] - 2026-12-10

### Changed

- Dependencies updated to their latest releases; built and released with pnpm 12.29.0.

### Removed

- Automated test suite and the Vitest dev dependency.

## [3.0.3] - 2026-11-26

### Changed

- Built and released with pnpm 12.24.0. No code changes.

## [3.0.2] - 2026-11-26

### Fixed

- Test files are no longer included in the published package.

### Changed

- The README examples, package homepage and contact address use the production domain
  `entrolytics.dev`. The SDK's default endpoint is unchanged.
- Dependencies updated to their latest releases; the toolchain moved to oxlint, oxfmt, vitest
  and pnpm 12.23.

[Unreleased]: https://github.com/entrolytics/react-native/compare/v3.0.5...HEAD
[3.0.5]: https://github.com/entrolytics/react-native/compare/v3.0.4...v3.0.5
[3.0.4]: https://github.com/entrolytics/react-native/compare/v3.0.3...v3.0.4
[3.0.3]: https://github.com/entrolytics/react-native/compare/v3.0.2...v3.0.3
[3.0.2]: https://github.com/entrolytics/react-native/releases/tag/v3.0.2
