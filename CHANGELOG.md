# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [v3.0.0] - 2026-12-01

### Added

- Support for PHP 8.3, 8.4, and 8.5.

### Changed

- Migrated CI from Travis CI to CircleCI.
- Upgraded PHPStan to v2.

### Fixed

- Implicitly nullable parameter deprecations.

### Removed

- Support for PHP 7.4, 8.0, 8.1, and 8.2.

## [v2.0.0] - 2022-12-05

### Added

- PHPStan analysis to Travis CI.
- Support for PHP 8.0, and 8.1.

### Changed

- Forked package from [`joshkulesza/php-flagr`](https://github.com/joshkulesza/php-flagr).

### Removed

- PHPUnit because all the tests were empty files.
- Support for PHP 5.5, 5.6, 7.0, 7.1, and 7.2.

## [1.1.13.1] - 2021-04-16

### Fixed

- Dependency issues.

## [1.1.13] - 2021-04-16

### Added

- Support for version 7 of `guzzlehttp/guzzle`.

## [1.1.12] - 2021-04-06

### Added

- First release of this package.

[unreleased]: https://github.com/HealthEngineAU/php-flagr/compare/v3.0.0...HEAD
[v3.0.0]: https://github.com/HealthEngineAU/php-flagr/compare/v2.0.0...v3.0.0
[v2.0.0]: https://github.com/HealthEngineAU/php-flagr/compare/1.1.13.1...v2.0.0
[1.1.13.1]: https://github.com/HealthEngineAU/php-flagr/compare/1.1.13...1.1.13.1
[1.1.13]: https://github.com/HealthEngineAU/php-flagr/compare/1.1.12...1.1.13
[1.1.12]: https://github.com/HealthEngineAU/php-flagr/releases/tag/1.1.12
