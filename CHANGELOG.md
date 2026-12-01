# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [5.0.2] - 2026-12-01

## Fixed

- Disable rule `typescript/no-unsafe-class-instance-assignment` as it breaks huge amount of existing test files.

## [5.0.1] - 2026-12-01

## Fixed

- Replace deprecate rules with the `@stylistic/list-style` rule.

## [5.0.0] - 2026-12-01

## Added

- [BREAKING] Add new rule: `@stylistic/jsx-shorthand-fragment`.
- [BREAKING] Add new rule: `@stylistic/jsx-shorthand-boolean`.
- [BREAKING] Add new rule: `typescript/no-unsafe-class-instance-assignment`.

## Changed

- Upgrade `oxlint` to v1.96.
- Upgrade `@stylistic/eslint-plugin` to v6.0.

## [4.0.0] - 2026-10-31

### Added

- [BREAKING] Add new rule: `typescript/no-unsafe-enum-assignment`.

### Changed

- Upgrade `oxlint` to v1.90.

## [3.0.0] - 2026-10-18

### Changed

- [BREAKING] `eslint/no-unused-vars` rule is now an error instead of a warning.

## [2.0.0] - 2026-09-30

## Added

- [BREAKING] Add new rule `typescript/no-generated-empty-object-type`.

## [1.0.1] - 2026-09-26

### Fixed

- Build artifacts.

## [1.0.0] - 2026-09-26

- Initial release.
