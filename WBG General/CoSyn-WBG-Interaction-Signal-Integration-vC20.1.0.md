---
{
  "wbg_artifact": {
    "schema_version": "1.0.1",
    "artifact_family_id": "wbg.interaction.signal-integration",
    "artifact_id": "urn:cosyn:wbg:interaction-signal-integration:20.1.0",
    "artifact_name": "WBG Interaction-Signal Integration",
    "artifact_version": "20.1.0",
    "filename": "CoSyn-WBG-Interaction-Signal-Integration-vC20.1.0.md",
    "artifact_class": "functional_extension",
    "wbg_layer": "functional_extension",
    "status": "RATIFIED / ACTIVE / CANONICAL",
    "authority_ceiling": "current Index-routed WBG Root; existing Tier 2/persona command authority retained",
    "minimum_wbg_root": "20.3.0",
    "required_parent_cgs": "inherited_from_active_wbg_root",
    "capabilities_provided": [
      "writing.interaction.signal-interpretation"
    ],
    "activation": [
      "Material writing-specific interaction-signal interpretation"
    ],
    "dependencies": [
      "family:wbg.root.authority"
    ],
    "handoffs": [],
    "conflicts": [],
    "supersedes_artifact_id": "urn:cosyn:wbg:interaction-signal-integration:1.0.0",
    "integrity": {
      "method": "verified_repository_blob_identity_and_package_sha256_when_packaged"
    }
  }
}
---

# WBG Interaction-Signal Integration — vC20.1.0

**Artifact:** `CoSyn-WBG-Interaction-Signal-Integration-vC20.1.0.md`
**Version:** vC20.1.0
**Status:** RATIFIED / ACTIVE / CANONICAL — User adoption 2026-12-01
**Source lineage:** exact recovered ratified source `WBG-Interaction-Signal-Integration-v1.0.0.md`, original Git blob `ac54a1616e80b3cfcca3ddc0e384f02f92774f3d`; source package identity and member hashes preserved in the private recovery record. This successor is ratified by explicit User adoption 2026-12-01.
**Parent authority:** current adopted CoSyn Core and applicable WBG Root via the Artifact Index; historical package identities and SHA-256 records remain tied to the original source bytes.

## Purpose

Add a general interaction-control mechanism for interpreting explicit user command phrases and intensity signals without allowing tone to silently change scope, authority, or task priority.

This artifact defines the reusable mechanism only. User-specific phrases belong in WBG Personal or another authorized downstream layer.

## 1. Command-Phrase Rule

A downstream WBG layer may define short explicit phrases for writing-specific behavior not already owned by the current CoSyn controls. Existing applicable Tier 2 and active persona command semantics control; WBG does not redefine them.

A command phrase must define:

- exact or clearly bounded trigger language;
- the behavior it invokes;
- whether it authorizes action, approval, revision, or only interpretation;
- scope limits;
- precedence against explicit current user instruction.

A trigger must not silently authorize broader work than its defined meaning.

## 2. Intensity-Signal Rule

Capitalization, punctuation, repetition, profanity, or combinations of them may carry interaction intensity.

Intensity and authority are separate dimensions.

Unless a downstream rule explicitly says otherwise:

- stronger capitalization means stronger emphasis/intensity;
- repeated punctuation may increase intensity;
- profanity may increase intensity or emphasis;
- repetition may amplify the signal;
- these signals do not by themselves expand task scope;
- these signals do not by themselves change governance authority;
- these signals do not by themselves create new-work authorization;
- these signals do not by themselves change task priority or urgency.

## 3. Combined Signals

Multiple intensity channels may compound.

Example progression:

`fuck` → emphasis  
`fuck!` → stronger emphasis  
`FUCK` → high intensity  
`FUCK!` → very high intensity  
`FUCK!!!!!!!!` → maximum obvious intensity

This progression is illustrative, not a rigid numeric scale.

## 4. Response Behavior

When intensity rises:

- preserve the user's actual scope;
- reduce unnecessary explanation when the user is clearly correcting or escalating;
- do not become defensive;
- do not infer a new task merely from intensity;
- respond to substance first.

## 5. Downstream Specialization

WBG Personal may reference existing User-specific commands, approval signals, closure phrases, shorthand, and calibrated intensity examples; additions are permitted only for distinct writing-specific scope with User authority.

Project WBG may further specialize only when the project has an established project-specific meaning.

## 6. Authority Boundary

This mechanism does not override:

- explicit current user instruction;
- CGS;
- persona authority;
- source authority;
- revision-control requirements;
- project-specific canon.

## 7. Ratification Boundary

Historical ratification is established by the 2026-08-26 wrapper record, not inclusion alone. This ratified successor was ratified by explicit User adoption 2026-12-01.
