# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [2.0.1] - 2026-12-29

### Fixed

- Included `WordPress-Core` again after the VIP standards, as in the Pronamic WordPress Coding Standards. Without it, `PSR2.Classes.PropertyDeclaration.Underscore` and a few other messages were reported unintentionally.

## [2.0.0] - 2026-12-29

### Changed

- Decreased the PHP version required to install this package to `8.1`.

### Removed

- Removed the `testVersion` and `minimum_wp_version` settings, because projects could not override them. Set both in the `phpcs.xml.dist` file of your project. `testVersion` is required, without it PHP_CodeSniffer reports an error on every file.

## [1.0.0] - 2026-12-29

### Added

- Initial release, based on version `2.5.0` of the [Pronamic WordPress Coding Standards](https://github.com/pronamic/wp-coding-standards).

### Changed

Compared to the Pronamic WordPress Coding Standards:

- Renamed the standard from `PronamicWP` to `SolveBeamWP`.
- Increased minimum PHP version to `8.4`.
- Increased minimum WordPress version to `7.0`.
- Updated `automattic/vipwpcs` from `^3.0` to `^3.1`.
- Updated `dealerdirect/phpcodesniffer-composer-installer` from `^1.2` to `^1.2.1`.
- Updated `phpcompatibility/phpcompatibility-wp` from `^2.1` to `^2.1.8`.
- Updated `squizlabs/php_codesniffer` from `^3.13` to `^3.13.5`.
- Updated `wp-coding-standards/wpcs` from `^3.3` to `^3.4.1`, which includes a [security fix](https://github.com/WordPress/WordPress-Coding-Standards/security/advisories/GHSA-3pwp-g2mj-5p3v).

[Unreleased]: https://github.com/solvebeam/wp-coding-standards/compare/v2.0.1...HEAD
[2.0.1]: https://github.com/solvebeam/wp-coding-standards/compare/v2.0.0...v2.0.1
[2.0.0]: https://github.com/solvebeam/wp-coding-standards/compare/v1.0.0...v2.0.0
[1.0.0]: https://github.com/solvebeam/wp-coding-standards/releases/tag/v1.0.0
