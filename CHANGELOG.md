# Changelog

All notable changes to this module are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [3.1.0] - 2026-12-17

### Added

- `include_iam_write_permissions` variable, default `true`. Set it to `false` to bring
  your own IAM: ClickHouse then gets no permission to create service accounts or custom
  roles, or to change IAM policies, in the project. See "Bring your own IAM" in the README.
- Four roles that exist only when `include_iam_write_permissions` is `false`:
  `clickhouseDpMgmtRole`, `clickhouseDpMgmtBucketRole`, `clickhouseBucketReaderRole` and
  `clickhouseWorkloadIdentityBinderRole`. The `per-infra-iam` submodule binds them.
- `clickhouse_byo_iam_role_ids` output with the IDs of these roles, or null in default mode.
- When `include_iam_write_permissions` is `false`, `roles/container.clusterViewer` on the
  project for the ClickHouse data plane management and ArgoCD identities.
- `per-infra-iam` submodule for bring your own IAM. It creates the 7 service accounts of one
  BYOC infra and their grants. Apply it once per infra, before ClickHouse creates the infra.
  Use `source = "ClickHouse/byoc-onboarding/google//modules/per-infra-iam"`. It needs the root
  module applied with `include_iam_write_permissions = false`.
- The binder grants of `per-infra-iam` use an IAM Condition on
  `iam.googleapis.com/modifiedGrantsByRole`, so ClickHouse can only grant or revoke
  `roles/iam.workloadIdentityUser` on those service accounts.

### Changed

- With `include_iam_write_permissions = false`, `clickhouseIamRole` keeps read permissions
  only, including the service account tag reads `iam.serviceAccounts.listEffectiveTags` and
  `iam.serviceAccounts.listTagBindings`. `iam.serviceAccounts.actAs`, `storage.buckets.setIamPolicy`,
  `compute.subnetworks.setIamPolicy` and `cloudkms.cryptoKeys.setIamPolicy` are removed from
  their roles. Nothing changes in default mode.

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

[Unreleased]: https://github.com/ClickHouse/terraform-google-byoc-onboarding/compare/v3.1.0...HEAD
[3.1.0]: https://github.com/ClickHouse/terraform-google-byoc-onboarding/compare/v3.0.1...v3.1.0
[3.0.1]: https://github.com/ClickHouse/terraform-google-byoc-onboarding/compare/v3.0.0...v3.0.1
[3.0.0]: https://github.com/ClickHouse/terraform-google-byoc-onboarding/releases/tag/v3.0.0
