---
wbg_artifact:
  schema_version: "1.0.1"
  artifact_family_id: "wbg.sync.registration-contract"
  artifact_id: "urn:cosyn:wbg:artifact-registration-and-sync-contract:20.1.1"
  migration_parent_artifact_id: "urn:cosyn:wbg:artifact-registration-and-sync-contract:1.0.1"
  artifact_name: "WBG Artifact Registration and Sync Contract"
  artifact_version: "20.1.1"
  migration_parent_artifact_version: "1.0.1"
  filename: "CoSyn-WBG-Artifact-Registration-and-Sync-Contract-vC20.1.1.md"
  migration_parent_filename: "WBG-Artifact-Registration-and-Sync-Contract-v1.0.1.md"
  artifact_class: "subordinate_specification"
  wbg_layer: "root_support"
  status: "RATIFIED / ACTIVE / CANONICAL"
  migration_parent_status: "RATIFIED"
  authority_ceiling: "current Index-routed WBG Root"
  minimum_wbg_root: "20.3.0"
  required_parent_cgs: "inherited_from_active_wbg_root"
  capabilities_provided:
    - "writing.wbg.artifact-registration-schema"
    - "writing.wbg.independent-extension-versioning"
  activation:
    - "WBG extension discovery or registration"
  dependencies:
    - "family:wbg.root.authority"
  handoffs:
    []
  conflicts:
    []
  supersedes_artifact_id: "urn:cosyn:wbg:artifact-registration-and-sync-contract:1.0.1"
  development_predecessor: "WBG-Artifact-Registration-and-Sync-Contract-v1.0.0 candidate"
  integrity:
    method: "verified_repository_blob_identity_and_package_sha256_when_packaged"
---

# WBG Artifact Registration and Sync Contract — vC20.1.1

**Artifact:** `CoSyn-WBG-Artifact-Registration-and-Sync-Contract-vC20.1.1.md`
**Version:** vC20.1.1
**Status:** RATIFIED / ACTIVE / CANONICAL — User adoption 2026-12-01
**Source lineage:** `Historical/WBG General/cgs-v17.0.0-wbg-general-artifact-registration-and-sync-contract-v1.0.1.md`; source Git blob `628a7b66b3c268276953d46181d0c17880a3c93f`. Historical source ratification and checksums are preserved; this CoSyn 20 revision is ratified by explicit User adoption 2026-12-01.

## 1. Purpose

Define the identity, authority, compatibility, discovery, integrity, dependency, and activation information required for a WBG artifact to register without package-wide re-versioning.

## 2. Existing WBG Identifier Convention

This contract inherits the ratified v1.0.0 convention:

`artifact_id = urn:cosyn:wbg:<artifact-slug>:<version>`

The artifact ID is **version-specific**.

To support independent extension evolution, this contract adds:

`artifact_family_id`

The family ID is stable across versions and is used for dependency, supersession, and discovery relationships.

Example:

`artifact_family_id = wbg.anti-plagiarism.check`

`artifact_id = urn:cosyn:wbg:anti-plagiarism-check:1.0.3`

This resolves versioned canonical identity without losing a stable family identity.

## 3. Mandatory Self-Declaration

Every new WBG artifact must declare:

- `schema_version`
- `artifact_family_id`
- `artifact_id`
- `artifact_name`
- `artifact_version`
- `filename`
- `artifact_class`
- `wbg_layer`
- `status`
- `authority_ceiling`
- `minimum_wbg_root`
- `required_parent_cgs`
- `capabilities_provided`
- `activation`
- `dependencies`
- `handoffs`
- `conflicts`
- `supersedes_artifact_id`
- `integrity.method`

## 4. Identity Rules

`artifact_id`, `artifact_version`, filename version, and the version segment inside the URN must agree.

`artifact_family_id` must remain stable when a later version is still the same logical artifact family.

A material capability that is genuinely a new artifact family receives a new family ID.

## 5. Relationship References

Dependencies and handoffs should normally reference:

- `family:<artifact_family_id>`; or
- `capability:<capability_id>`.

This prevents unnecessary pinning to a particular extension version.

Exact `artifact_id` dependencies are permitted only when exact-version coupling is required.

## 6. Dependency Rule

A dependency means the artifact cannot perform its owned capability without the dependency.

A handoff means another artifact may receive work but is not required for the current artifact to register.

Do not create circular required dependencies.

If two artifacts must be co-activated, use an explicit registration group or make only the true downstream artifact depend on the upstream capability.

## 7. Status

Allowed:

- `PROPOSED`
- `RATIFIED`
- `SUPERSEDED`
- `RETIRED`

Only RATIFIED artifacts auto-activate in a ratified environment.

PROPOSED artifacts may be evaluated explicitly but do not silently become active governance.

The registered WBG v1.0.0 baseline is historically ratified by the Root's documented external-ratification exception. Prepared CoSyn 20 derivatives become governing only through User adoption; their source ratification alone is not adoption.

## 8. Integrity

An artifact must not embed its own digest as its verification anchor. For repository-native operation, verify the exact Index-routed source path, repository commit or Git blob identity and actual source contents. For portable packages, retain external per-member SHA-256 manifests and required package dependency hashes. Container ZIP hashes alone do not establish member identity. Historical digests remain tied to their original bytes.

## 9. Registration Sequence

1. Read self-declaration.
2. Validate schema.
3. Validate versioned URN/filename/version agreement.
4. Validate family identity.
5. Validate WBG Root compatibility.
6. Validate parent-CGS inheritance/direct dependency.
7. Validate status.
8. Validate external integrity.
9. Resolve required dependencies.
10. Check duplicate functional capability ownership.
11. Check declared conflicts.
12. Evaluate activation.
13. Register as ACTIVE or DORMANT.

## 10. Self-Announcement

A conforming available artifact can announce:

`who I am → what I own → what I require → when I activate`

It cannot:

- self-load from an unavailable source;
- self-ratify;
- bypass integrity;
- override the Root;
- take another artifact's capability.

## 11. Base Artifact Grandfathering

The historical Base Artifact Registry and verified recovery manifest establish exact source identity, family, layer, capability and effective source ratification. Repository-native successors retain this provenance. They must declare their own current identity and authority; no historical digest is reused to certify revised bytes.

The already-ratified Writing Team Personas, Anti-AI Prose Signature Gate, and General Fiction Drill Review Profile were carried forward from legacy flat metadata. Their verified source lineage, existing capability scope, status, and explicit Index routes supply the registration evidence for that inherited scope. This is not a grant of new capability or authority. New registrations and materially revised capability declarations must satisfy Section 3; existing capability ownership and conflict rules remain applicable.

## 12. Index and package registry

The controlling CoSyn Artifact Index supplies repository-native discovery. Use its task triggers, cache policy and authority rules rather than adding a competing routine WBG registry. Package-specific manifests and extension indexes retain their discovery/integrity function for portable packages. Validate required dependencies and capability ownership before activating a newly registered extension. Neither an Index entry nor a manifest confers ratification.

## 13. Sync Trigger Matrix

Root bump:
- hierarchy;
- authority;
- registration semantics;
- compatibility;
- required parent CGS.

Individual artifact bump:
- owned behavior;
- artifact-local metadata contract;
- dependencies/handoffs with operational effect.

Index or package registry bump:
- discovery/integrity entry changes in the applicable record.

No unrelated artifact bump:
- new extension added;
- another extension revised;
- optional extension removed.

## 14. Fail-Closed Conditions

Fail registration when:

- required metadata is missing;
- versioned identity disagrees;
- family identity is malformed;
- required Root is incompatible;
- a required dependency is absent;
- integrity fails;
- duplicate functional ownership is unresolved;
- authority ceiling exceeds WBG;
- the artifact attempts an undeclared override;
- an unresolved conflict remains.

## 15. One-Line Standard

**Versioned URNs identify the exact artifact; stable family IDs let the WBG hierarchy evolve without dragging every file with it.**
