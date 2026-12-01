---
wbg_artifact:
  schema_version: "1.0.1"
  artifact_family_id: "wbg.root.authority"
  artifact_id: "urn:cosyn:wbg:wbg-root-authority:20.3.0"
  migration_parent_artifact_id: "urn:cosyn:wbg:wbg-root-authority:1.2.0"
  artifact_name: "WBG Root Authority"
  artifact_version: "20.3.0"
  migration_parent_artifact_version: "1.2.0"
  filename: "CoSyn-WBG-Root-Authority-vC20.3.0.md"
  migration_parent_filename: "cgs-v17.0.0-wbg-general-root-authority-v1.2.0.md"
  artifact_class: "root_authority"
  wbg_layer: "root"
  status: "RATIFIED / ACTIVE / CANONICAL"
  migration_parent_status: "RATIFIED / ACTIVE"
  authority_ceiling: "current adopted CoSyn Core via Artifact Index"
  minimum_wbg_root: "20.3.0"
  required_parent_cgs: "current adopted CoSyn 20 Core"
  capabilities_provided:
    - "writing.wbg.hierarchy"
    - "writing.wbg.extension-registration-authority"
    - "writing.wbg.parent-compatibility-authority"
  activation:
    - "applicable writing task after verified adopted CoSyn 20 Core bind"
  dependencies: []
  handoffs: []
  conflicts: []
  supersedes_artifact_id: "urn:cosyn:wbg:wbg-root-authority:1.2.0"
  supersession_status: "RATIFIED — effective 2026-12-01"
  integrity:
    method: "verified_repository_blob_identity_and_package_sha256_when_packaged"
---

# WBG Root Authority — vC20.3.0

**Artifact:** `CoSyn-WBG-Root-Authority-vC20.3.0.md`
**Version:** vC20.3.0
**Status:** RATIFIED / ACTIVE / CANONICAL — User adoption 2026-12-01
**Required parent:** Current adopted CoSyn 20 Core, resolved through the current applicable Artifact Index.
**Source lineage:** `Historical/WBG General/cgs-v17.0.0-wbg-general-root-authority-v1.2.0.md`; source Git blob `840a69be399f8f083c695fc63156b53143776b44`. Historical source ratification and checksums are preserved; this CoSyn 20 revision is ratified by explicit User adoption 2026-12-01.

This successor retains the ratified v1.2.0 Root's hierarchy and ownership protections, while replacing its operational v17-only bind requirement with current source-validated repository routing. The exact v1.0.0 base and v1.1.0/v1.2.1 ZIP dependencies have been recovered and verified against their registered hashes. The 2026-08-26 wrapper ratifies the v1.2.2 General update and v1.3.2 Personal update notwithstanding their original embedded proposed status. The later v17 compatibility profile remains historical, not a CoSyn 20 compatibility waiver.

## 1. Purpose

Establish WBG's internal hierarchy under the current adopted CoSyn Core, enable independently versioned writing capabilities to evolve without forcing unrelated artifacts to be re-versioned, and preserve exact historical package identity while allowing current repository-native source binding.

## 2. Authority Hierarchy

`Platform authority`
→ `current adopted CoSyn Core and applicable Tier 2 authority`
→ `WBG Root Authority`
→ `registered WBG base governance`
→ `registered WBG functional extensions`
→ `applicable authorized WBG Personal specialization (optional)`
→ `project-specific writing governance`
→ `manuscript / project artifacts`

Lower layers may extend but may not weaken, fork, bypass, or compete with higher authority.

## 3. Baseline Preservation

The ratified WBG v1.0.0 11-member baseline and registered extensions remain historical source evidence. Preserve the original source bytes and content fingerprint `37ff43471c8b21756319ff5d9c603654bc56780b87176817a031e6d7691c4b98`. The exact nested v1.1.0 and v1.2.1 ZIP hashes and all 16 registered baseline/extension member hashes were verified during recovery.

For current repository-native operation, the applicable Index routes identify the ratified successors of the recovered ratified capabilities; use one controlling artifact per capability. Later source proposals do not displace ratified capabilities until approved. Where a later ratified artifact already controls a capability, retain that successor. Historical registry hashes apply to the original bytes only, not revised CoSyn 20 derivatives.

## 4. Legacy Ratification Status Exception

The actual v1.0.0 member metadata still contains the pre-ratification marker `PROPOSED / READY FOR USER REVIEW`.

External WBG v1.0.0 provenance records the later explicit User ratification and controls package status.

The registry may therefore mark those exact verified baseline bytes as RATIFIED without rewriting them.

This exception applies only to the registered v1.0.0 baseline.

## 5. Parent compatibility and portable packages

For repository-native work, require the actual current adopted CoSyn 20 Core and applicable authority to be source-validated, then resolve the current Root, required WBG capability owners, applicable Personal layer and project controls via the current Index. Do not infer binding from file presence, memory, a stale cache, or an old package's PASS.

This is a new, source-bound CoSyn 20 hierarchy, not an assertion that historical v16/v17/v18 package constraints accept CoSyn 20. Exact legacy package reconstruction continues to require its original dependency identities and compatibility conditions. New portable packages use the current Project Package Creation Workflow and preserve the applicable exact source set, manifest, hashes and authority boundaries. No old checksum, version-specific compatibility profile, or package ratification is rewritten.

Where an applicable required source or authority is unresolved, hold the affected capability, not unrelated work.

## 6. Root Ownership

This Root owns:

- WBG hierarchy;
- WBG layer precedence;
- extension-registration authority;
- WBG-level capability-conflict handling;
- WBG-level independent extension versioning;
- authority to define bounded CGS-version compatibility for preserved registered WBG artifacts.

It does not take over the substantive capabilities already owned by v1.0.0 base artifacts.

## 7. Registration Contract

New WBG artifacts conform to:

the current Index-routed WBG Artifact Registration and Sync Contract

The contract preserves the existing WBG v1.0.0 identifier rule:

`urn:cosyn:wbg:<artifact-slug>:<version>`

A separate `artifact_family_id` supplies stable cross-version registration identity.

## 8. Binding

Use the current CoSyn Artifact Index for source discovery and task-triggered retrieval. The current Core must be established from its exact applicable sources; bind only the writing capability owners required for the task and their actual dependencies. A verified current cache may be reused under the Index's cache rules. Validate identity, status, authority, dependencies, applicable integrity and capability ownership. The registration contract applies to WBG registration and extension changes; it is not a second routine bind traversal.

The old baseline template, hierarchical bind profile, compatibility profile and package registries retain their exact historical function for their own package configurations. They are not a second mandatory runtime layer for CoSyn 20 repository-native operation. Project governance definition is triggered when establishing a new project or materially changing its governance; reuse established valid project decisions. Do not silently promote templates, candidates, or historical evidence.

## 9. Self-Announcement

A WBG extension may announce its identity, capabilities, activation conditions, dependencies, and authority through its metadata when it is actually available to the session.

Self-announcement is not self-loading.

No artifact may claim it can inject itself into an unavailable model context.

## 10. Capability Ownership

One active governing capability has one active owner.

If two active artifacts claim the same capability and explicit supersession/precedence does not resolve the conflict:

`WBG CAPABILITY CONFLICT — FAIL CLOSED`

Advisory persona purview does not count as functional capability ownership.

## 11. Independent Versioning

Bump the Root only for hierarchy, authority, registration semantics, compatibility, or parent-governance changes.

Bump a functional artifact when its owned functional behavior changes.

Update the controlling Artifact Index when repository discovery routes change; update the relevant package manifest/registry when a portable package is produced.

Do not version-bump an unchanged base artifact merely because another artifact is added.

## 12. Project Governance

Project-specific writing governance remains downstream of WBG.

It may specialize WBG but may not:

- override this Root;
- take an already owned WBG capability;
- falsify provenance/source identity;
- convert a failed mandatory gate into a PASS.

## 13. Runtime Boundary

This hierarchy is interpreted governance/context.

It does not claim executable persistence, filesystem watching, automatic network loading, or independent host enforcement.

## 14. One-Line Standard

**Keep WBG subordinate to current adopted CoSyn authority; route only applicable verified capabilities; preserve exact historical and portable package identities.**
