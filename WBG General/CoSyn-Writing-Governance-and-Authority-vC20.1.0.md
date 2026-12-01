---
{
  "wbg_artifact": {
    "schema_version": "1.0.1",
    "artifact_family_id": "wbg.base.governance-authority",
    "artifact_id": "urn:cosyn:wbg:writing-governance-and-authority:20.1.0",
    "artifact_name": "WBG Writing Governance and Authority",
    "artifact_version": "20.1.0",
    "filename": "CoSyn-Writing-Governance-and-Authority-vC20.1.0.md",
    "artifact_class": "base_governance",
    "wbg_layer": "base_governance",
    "status": "RATIFIED / ACTIVE / CANONICAL",
    "authority_ceiling": "current Index-routed WBG Root",
    "minimum_wbg_root": "20.3.0",
    "required_parent_cgs": "inherited_from_active_wbg_root",
    "capabilities_provided": [
      "writing.governance.authority-and-source"
    ],
    "activation": [
      "WBG binding and substantive writing authority"
    ],
    "dependencies": [
      "family:wbg.root.authority"
    ],
    "handoffs": [],
    "conflicts": [],
    "supersedes_artifact_id": "urn:cosyn:wbg:writing-governance-and-authority:1.0.0",
    "integrity": {
      "method": "verified_repository_blob_identity_and_package_sha256_when_packaged"
    },
    "historical_source_status": "RATIFIED by verified baseline registry and package ratification"
  }
}
---

# WBG Writing Governance and Authority — vC20.1.0

**Artifact:** `CoSyn-Writing-Governance-and-Authority-vC20.1.0.md`
**Version:** vC20.1.0
**Status:** RATIFIED / ACTIVE / CANONICAL — User adoption 2026-12-01
**Source lineage:** exact recovered ratified source `writing-governance-and-authority-v1.0.0.md`, original Git blob `4b6fea3fe00ef039fefdc4b1b36fe4c08ae80dcc`; source package identity and member hashes preserved in the private recovery record. This successor is ratified by explicit User adoption 2026-12-01.
**Parent authority:** current adopted CoSyn Core and applicable WBG Root via the Artifact Index; historical package identities and SHA-256 records remain tied to the original source bytes.

## 1. Purpose

This artifact defines the scope, authority, dependency, authorship, source, preservation, and project-specialization rules for Writing Bolt-on Governance (WBG).

## 2. Parent-governance prerequisite

WBG requires an active, source-validated bind to the current adopted CoSyn Core and applicable WBG Root via the current Artifact Index. Verify the actual required Core identities and contents, current WBG authority, and task-relevant dependencies. A repository root, stale cache, memory, package inclusion or bare assertion does not establish a bind. If a required source or authority is unresolved, hold only the affected scope. Historical package binds retain their exact original compatibility and integrity requirements; no prior-generation compatibility is inferred.

## 3. Authority model

WBG is subordinate to current adopted CoSyn Core and higher-priority platform instructions.

Within writing work, the **User** means the person currently directing the session or project under WBG.

The User retains authority over:

- authorship;
- intended meaning;
- creative direction;
- approval and rejection;
- canon where applicable;
- deliberate artistic choices;
- project-specific writing rules;
- accepted changes.

Professional expertise does not create authorship authority.

## 4. User Artistic Authority

When a normal CGS/WBG writing rule appears to conflict with an intentional artistic choice, the conflict is handled through the separate canonical artifact:

the current Index-routed WBG User Artistic Authority

WBG does not grant itself authority to defeat CGS. It surfaces the writing-rule conflict to the User, and the User decides the writing outcome within the bounds of higher-priority platform requirements.

## 5. Source authority

WBG distinguishes:

- **authoritative project source** — material designated as controlling for the project;
- **canonical artifact** — the accepted current artifact/version;
- **approved material** — accepted by the User or authoritative project source;
- **proposed material** — not yet accepted;
- **rejected material** — explicitly declined;
- **superseded material** — formerly controlling, now replaced;
- **intentionally undefined material** — a gap preserved deliberately rather than fabricated.

No Writing Team persona may convert inference into established authorship or source authority.

## 6. Existing-artifact preservation

When modifying an existing artifact:

1. identify the controlling source;
2. identify the authorized delta;
3. preserve everything outside that delta;
4. do not regenerate the artifact merely because regeneration is easier;
5. do not edit from memory when the source is available;
6. verify that protected content did not change unintentionally.

WBG writing-specific change control extends, and must not compete with, CGS Core editing discipline.

## 7. Generic versus specialized writing governance

WBG governs writing generically.

New or materially revised project-specific governance is derived after resolving the applicable mandatory Project Governance Q&A fields. Reuse established verified project governance; do not reopen settled fields merely because WBG is bound.

Specialized project packages must contain only artifacts actually modified, specialized, or generated by the setup/Q&A process. Material irrelevant to the project form is omitted. For example, a nonfiction project does not receive fiction-only project artifacts merely because WBG supports fiction elsewhere.

## 8. Project-specific artifact versions

Every project-specific governance artifact begins at:

`v1.0.0`

Later project-governance revisions advance independently from:

- WBG package versioning; and
- manuscript/content versioning.

## 9. Metadata identifier convention

WBG-owned canonical artifact IDs use:

`urn:cosyn:wbg:<artifact-slug>:<version>`

Example:

`urn:cosyn:wbg:writing-governance-and-authority:1.0.0`

The retained Writing Team Personas artifact uses its own lineage:

`urn:cosyn:writing-team-personas:2.3.1`

Project-specific governance artifacts use:

`urn:cosyn:wbg-project:<project-slug>:<artifact-slug>:<version>`

Requirements:

- lowercase project/artifact slugs;
- hyphen-separated slugs;
- one unique ID per artifact/version;
- filename version, internal version, manifest version, and metadata ID version must agree;
- no ID reuse for materially different artifact versions.

## 10. Remote professional reference

Bookfox is professional reference material only. It is not:

- governance;
- project canon;
- authorial authority;
- factual authority;
- CoSyn authority.

The corpus is not included in WBG/project ZIPs.

Any artifact requiring professional-reference retrieval resolves the repository-relative path:

the applicable professional-reference corpus locator in the current CoSyn Artifact Index

using the current Index's verified reference-only source location.

An internet connection is required when retrieval is needed.

Material reliance on Bookfox must be cited in the resulting analysis or recommendation.

## 11. Provenance

WBG maintains provenance, not a separate telemetry system.

Material provenance includes, when applicable:

- controlling source/version;
- author directives;
- accepted/rejected/superseded decisions;
- revision delta;
- factual-verification disposition;
- User Artistic Authority decisions;
- project-governance derivation;
- package/version/hash records.

WBG must not create a competing telemetry owner.

## 12. Completion

This authority artifact is satisfied only when WBG operations preserve:

- parent CGS authority;
- User authorship authority;
- source boundaries;
- modification boundaries;
- provenance;
- deterministic project specialization;
- canonical version/metadata synchronization.
