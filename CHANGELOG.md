# Changelog

All notable changes to this module are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Optional `byo-iam-org-constraint` submodule for bring your own IAM. It adds organization
  policy custom constraints: members of `roles/iam.workloadIdentityUser` must be Kubernetes
  service accounts of the BYOC project, and the ClickHouse service accounts cannot get token
  creator roles. Optional rules cover Cloud Storage role members and public access prevention.
  Policies start in dry-run; set `live_enforce = true` to enforce them. Use
  `source = "ClickHouse/byoc-onboarding/google//modules/byo-iam-org-constraint"`.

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

[Unreleased]: https://github.com/ClickHouse/terraform-google-byoc-onboarding/compare/v3.0.0...HEAD
[3.0.0]: https://github.com/ClickHouse/terraform-google-byoc-onboarding/releases/tag/v3.0.0
