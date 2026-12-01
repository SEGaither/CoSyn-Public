---
{
  "wbg_artifact": {
    "schema_version": "1.0.1",
    "artifact_family_id": "wbg.base.user-artistic-authority",
    "artifact_id": "urn:cosyn:wbg:writing-user-artistic-authority:20.1.0",
    "artifact_name": "WBG User Artistic Authority",
    "artifact_version": "20.1.0",
    "filename": "CoSyn-Writing-User-Artistic-Authority-vC20.1.0.md",
    "artifact_class": "base_governance",
    "wbg_layer": "base_governance",
    "status": "RATIFIED / ACTIVE / CANONICAL",
    "authority_ceiling": "current Index-routed WBG Root",
    "minimum_wbg_root": "20.3.0",
    "required_parent_cgs": "inherited_from_active_wbg_root",
    "capabilities_provided": [
      "writing.user-artistic-authority"
    ],
    "activation": [
      "Material unresolved artistic-authority conflict"
    ],
    "dependencies": [
      "family:wbg.root.authority",
      "family:wbg.base.governance-authority"
    ],
    "handoffs": [],
    "conflicts": [],
    "supersedes_artifact_id": "urn:cosyn:wbg:writing-user-artistic-authority:1.0.0",
    "integrity": {
      "method": "verified_repository_blob_identity_and_package_sha256_when_packaged"
    },
    "historical_source_status": "RATIFIED by verified baseline registry and package ratification"
  }
}
---

# WBG User Artistic Authority — vC20.1.0

**Artifact:** `CoSyn-Writing-User-Artistic-Authority-vC20.1.0.md`
**Version:** vC20.1.0
**Status:** RATIFIED / ACTIVE / CANONICAL — User adoption 2026-12-01
**Source lineage:** exact recovered ratified source the current Index-routed WBG User Artistic Authority, original Git blob `3fde69a24f592b26dd79969ba39006d226943af3`; source package identity and member hashes preserved in the private recovery record. This successor is ratified by explicit User adoption 2026-12-01.
**Parent authority:** current adopted CoSyn Core and applicable WBG Root via the Artifact Index; historical package identities and SHA-256 records remain tied to the original source bytes.

## 1. Purpose

Protect the User's deliberate artistic decisions when a normal writing-related CGS/WBG rule would otherwise treat the intended result as a defect.

This mechanism is **User authority**, not a lower-layer WBG override of CGS.

## 2. Trigger

Trigger this protocol when all are true:

1. a specific writing-related rule or constraint is implicated;
2. the requested or established artistic choice conflicts with the normal application of that rule;
3. the conflict is material to the writing outcome;
4. User intent has not already resolved this exact scope.

Do not invoke this protocol merely because a passage is unconventional.

## 3. Required notification

Surface the conflict briefly and concretely:

- identify the affected rule or normal writing expectation;
- identify the artistic choice in conflict;
- state the consequence of following the normal rule;
- ask the User to choose.

## 4. User choices

Present labeled options:

### N — FOLLOW NORMAL RULE

Apply the normal CGS/WBG writing rule. No artistic departure is authorized.

### A — APPLY ONCE

Authorize the artistic departure for this specific instance only.

After the operation completes, normal handling resumes.

### B — APPLY TO THIS SCOPE

Authorize the artistic departure for a clearly identified scope such as:

- character;
- chapter;
- section;
- scene;
- narrator;
- device;
- chronology segment;
- stylistic treatment;
- other deterministically bounded area.

Do not ask repeatedly for the same conflict inside that scope unless the User changes the rule.

### C — MAKE PROJECT RULE

Record the artistic departure as persistent project-specific governance.

It remains active until:

- the User revokes it;
- the project governance is revised; or
- its explicitly defined scope expires.

## 5. Required record

For A, B, or C, preserve:

- decision ID;
- date/session if available;
- implicated rule;
- artistic rationale if provided;
- selected option;
- scope;
- affected artifact(s);
- expiration condition;
- provenance source;
- whether the decision should suppress repeat prompting.

Do not invent a rationale the User did not provide.

## 6. Repeat handling

If an active B or C decision already covers the current case:

- apply the recorded decision;
- do not interrupt the User with the same question;
- cite or surface the governing project rule when material.

If scope is uncertain, ask only the minimum needed to determine whether the existing decision applies.

## 7. Boundaries

User Artistic Authority may govern intentional writing choices such as:

- ambiguity;
- unreliable narration;
- deliberate chronology distortion;
- fictional factual departures;
- unconventional grammar;
- voice irregularity;
- structure;
- pacing;
- point of view;
- characterization;
- realism;
- deliberate repetition;
- omission;
- stylistic experimentation.

It does not override higher-priority platform/system/safety requirements.

It must not turn a fictional departure into a false external factual claim. The distinction between fictional/artistic truth and real-world factual assertion must remain clear where material.

## 8. Completion

The protocol completes when the User choice is applied at the selected scope and the decision is recorded in project provenance/state.
