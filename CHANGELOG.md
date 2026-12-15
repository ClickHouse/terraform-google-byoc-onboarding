# Changelog

All notable changes to this module are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [3.0.1] - 2026-12-15

### Fixed

- Broken changelog link in the README on the Terraform Registry.

## [3.0.0] - 2026-12-05

First release from this repository. The module code is unchanged from
v2.5.1 of terraform-byoc-onboarding; only the source address changes.

### Added

- CI checks for `terraform fmt`, `terraform validate` and TFLint, and validation of
  pull request titles against Conventional Commits.

### Changed

- The module moved from `modules/gcp` of
  [terraform-byoc-onboarding](https://github.com/ClickHouse/terraform-byoc-onboarding)
  to the root of this repository. Use `source = "ClickHouse/byoc-onboarding/google"`
  from the Terraform Registry.

## Earlier versions

Versions up to v2.5.1 were released from
[terraform-byoc-onboarding](https://github.com/ClickHouse/terraform-byoc-onboarding/releases).

[Unreleased]: https://github.com/ClickHouse/terraform-google-byoc-onboarding/compare/v3.0.1...HEAD
[3.0.1]: https://github.com/ClickHouse/terraform-google-byoc-onboarding/compare/v3.0.0...v3.0.1
[3.0.0]: https://github.com/ClickHouse/terraform-google-byoc-onboarding/releases/tag/v3.0.0
