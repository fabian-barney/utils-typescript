# Changelog

All notable changes to this project are documented in this file.

The format is based on Keep a Changelog and this project adheres to Semantic Versioning.

## [Unreleased]

### Maintenance

- Updated the CRAP Vitest adapter and core to 2.0.0 with the supported TOON 4.4 baseline,
  removing the temporary TOON 2.3.1 override.
- Updated TypeScript to 7.1.2 and tsdown to 0.23.11 while preserving ESM, CommonJS, and declaration outputs.
- Updated Vitest and its V8 coverage provider together to 5.1.1 and grouped future Vitest-family updates.
- Updated npm to 11.21.3 and pinned CI and release build tooling to Node.js 24.24.0.
- Raised the `source-map-js` security override floor to 1.3.0, the version PostCSS now requires.

## [0.0.4] - 2026-08-30

### Maintenance

- Migrated the build toolchain to TypeScript 7 and tsdown with ESM, CommonJS, and declaration output checks.
- Updated GitHub Actions to setup-node 7 and strengthened build-output validation in CI and releases.
- Updated Vitest and CRAP gate development tooling, including the native CRAP default threshold.

## [0.0.3] - 2026-08-29

### Maintenance

- Updated `vitest` and `@vitest/coverage-v8` from 4.1.10 to 4.1.11.

## [0.0.2] - 2026-08-09

### Maintenance

- Validated automated public npm publication through GitHub Actions Trusted Publishing and OIDC.

## [0.0.1] - 2026-08-09

### Added

- Published the initial `@barney-media/utils-typescript` package.
- Added `ByteUnit` and `BitUnit` conversions across binary and decimal storage and transfer units.
- Added cross-conversion helpers and configurable bits-per-byte support.
- Added ESM, CommonJS, and TypeScript declaration build artifacts.

[unreleased]: https://github.com/fabian-barney/utils-typescript/compare/v0.0.4...HEAD
[0.0.4]: https://github.com/fabian-barney/utils-typescript/releases/tag/v0.0.4
[0.0.3]: https://github.com/fabian-barney/utils-typescript/releases/tag/v0.0.3
[0.0.2]: https://github.com/fabian-barney/utils-typescript/releases/tag/v0.0.2
[0.0.1]: https://github.com/fabian-barney/utils-typescript/releases/tag/v0.0.1
