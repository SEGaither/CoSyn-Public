# CoSyn Artifact Index — v20.9.7

**Artifact:** `CoSyn-Artifact-Index-v20.9.7.md`  
**Filename version:** v20.9.7 (User-designated major generation 20; AI counter advanced 8 to 9; author counter remains 7)  
**Status:** PREPARED SUCCESSOR — USER-AUTHORIZED POPULATION AND REMEDIATION; ADOPTION PENDING  
**Date:** 2026-12-01  
**Migration parent:** `SEGaither/CoSyn-Governance-System:CoSyn-Artifact-Index-vC19.8.7.md`, commit `601c68acb779e47e6293e479fe6d70a3da3a8c16`, blob `d78c5e84c9a6ed4c179e074ad922a9f4e41255fd`. Source status was RATIFIED / ACTIVE / CANONICAL. The source remains controlling until separately superseded by explicit User adoption.  
**Prepared public repository:** https://github.com/SEGaither/CoSyn-Public  
**Prepared private repository:** https://github.com/SEGaither/CoSyn-Private  
**Purpose:** Identify the minimum applicable source files for the current task after the User explicitly adopts the CoSyn 20 successor. This is a routing directory, not a repository-maintenance ledger.

This Index is the sole prepared CoSyn 20 routing directory in the public root. Its installation does not itself establish canonical adoption, bind success, runtime activation, or ratification of source proposals. Historical source ratifications remain evidence; the original CoSyn 19 repositories remain unchanged.

## 1. Binding and tolerant routing rules

1. **Bootstrap:** Discover the repository root and read the current repository-installed Index. Establish required Core and applicable persona sources from their real contents before claiming a complete bind.
2. **Choose by task, not presence:** After explicit CoSyn 20 adoption, read applicable `BOUND-BASELINE` records once per session, then `CONDITIONAL` records whose triggers materially match, and `ON-REQUEST` records only on request or direct need. `NEVER-NORMAL` records are excluded unless their content is directly relevant. Read exact required dependencies, not unrelated directories. A cache designation does not create applicability.
3. **Minor drift is nonfatal:** Extra, newly added, renamed, or modified repository files do not themselves invalidate a bind. Do not scan or read every file to reconcile inventory. For a selected file with a stale path, search the relevant repository directory for its logical identity, then inspect the narrow candidate source for status and authority. A changed Git blob or filename alone does not establish supersession, but also does not automatically block binding.
4. **Authority and conflict:** The repository is the source authority for repository-controlled artifacts. If multiple candidates disagree about required authority, do not guess or silently elevate the newest name. Report the *specific unresolved required dependency*. Continue using independently established required sources when safe; mark full binding incomplete only if the unresolved source is necessary to that binding. Unindexed files are not automatically active. An explicitly user-supplied ratified local successor can govern its stated session scope but is not represented as already installed in GitHub.
5. **Retrieval failure:** A failed request to one path or endpoint proves only that attempt failed. Rediscover the actual path and use another supported method when useful. Do not repeatedly retry an unchanged failure, treat an unsupported directory response as missing files, or fill gaps with memory.
6. **Cache policy:** Apply only *after* applicability is established. `PROJECT-CACHE`: use an unchanged project-source copy only when its canonical identity and fidelity are verified against the current Index; otherwise fetch the canonical file and preserve a copy only if supported. `SESSION-ONLY`: reuse within session, no routine project persistence. `NO-CACHE`: retrieve when directly needed, no routine project persistence. Project copies never supersede the repository.
7. **State discipline:** Separate *repository reachable*, *artifact located*, *retrieved*, *read*, *applicable*, *instantiated*, and *bind complete*. Claim only demonstrated states. Reuse established session state unless changed authority, applicability, contradiction, reset, or cache validity materially requires refresh.

### Private artifact access

Default to public-only retrieval unless the User has given applicable explicit or standing authorization for private governance and the host has actual GitHub permission. Both are required. A private artifact must not be retrieved, read, loaded or instantiated without that authority. Repository access by itself is not authorization. Do not require or expose an embedded access code. When authority or access is absent, continue unaffected public work and identify a specific unresolved private dependency only if material; request authorization or access only when essential.

## 2. Routing directory — prepared successor sources

Public paths are relative to `SEGaither/CoSyn-Public`. Paths prefixed `SEGaither/CoSyn-Private:` are private and subject to the authorization boundary above. Load and cache classes apply only after the User explicitly adopts this successor, except when inspecting the prepared release under specific review authority. Source proposals and historical evidence do not become active through a route. `—` means no additional direct dependency is established here.

| Artifact / exact repository path | Load | Cache | Task trigger | Direct known dependencies |
|---|---|---|---|---|
| `Core/CoSyn-Constitution-v20.2.2.md` | BOUND-BASELINE | PROJECT-CACHE | CoSyn constitutional baseline; objective continuity §5.6 | — |
| `Core/CoSyn-Governor-v20.1.2.md` | BOUND-BASELINE | PROJECT-CACHE | Persona governance baseline | Current Constitution (Core route) |
| `Core/CoSyn-Architect-v20.1.2.md` | BOUND-BASELINE | PROJECT-CACHE | Stack/authority and routing baseline | Current Constitution and Governor (Core routes) |
| `Tier 2 General/CoSyn-Guppi-v20.2.2.md` | CONDITIONAL | PROJECT-CACHE | Guppi is User-selected lead, or default when no other lead designated; preserve approved persona rebind | Current Constitution §5.6; Work Session Management §13.1 when applicable |
| `SEGaither/CoSyn-Private:Tier 2 Personal/CoSyn-Personal-Response-Instructions-v20.1.1.md` | BOUND-BASELINE | PROJECT-CACHE | Cross-project response rules | — |
| `Tier 2 General/CoSyn-Zero-v20.4.1.md` | CONDITIONAL | PROJECT-CACHE | Zero is User-designated lead; engineering scope and objective-based reasoning §5.1; identical private mirror at `SEGaither/CoSyn-Private:Tier 2 Personal/CoSyn-Zero-v20.4.1.md` | Current Constitution §5.6; Work Session Management §13.1 when applicable |
| `SEGaither/CoSyn-Private:Tier 2 Personal/CoSyn-Ziggy-v20.1.1.md` | CONDITIONAL | PROJECT-CACHE | Ziggy requested; reflective reasoning, personal judgment, continuity-aware self-improvement | — |
| `Tier 2 General/CoSyn-Tier-2-Authority-Routing-Gate-v20.1.1.md` | CONDITIONAL | PROJECT-CACHE | Substantive request requiring Tier 2 authority identification and resolution | — |
| `Tier 2 General/CoSyn-Tier-2-Refinement-Protocol-v20.1.1.md` | CONDITIONAL | PROJECT-CACHE | User requests Tier 2 governance refinement, promotion, or ratification review | — |
| `Tier 2 General/CoSyn-Review-and-Edit-to-Diminishing-Returns-v20.2.0.md` | CONDITIONAL | PROJECT-CACHE | User or approved workflow requests artifact review/review-and-edit to diminishing returns, no gain, or convergence | Editing Preferences when editing authorized; specialized review controls when applicable |
| `Tier 2 General/CoSyn-Provenance-Workflow-v20.1.1.md` | CONDITIONAL | PROJECT-CACHE | Generic provenance creation or maintenance, except functions governed by consolidated Checkpoint | — |
| `Tier 2 General/CoSyn-Checkpoint-v20.2.1.md` | CONDITIONAL | PROJECT-CACHE | `checkpoint` invocation; provenance checkpoints, living verbatim session records, end-session continuation packages, and related continuity management | Current Constitution; File Versioning Instructions when applicable |
| `Tier 2 General/CoSyn-Work-Session-Management-v20.2.2.md` | CONDITIONAL | PROJECT-CACHE | Consequential or continuity-sensitive work; the User-designated lead coordinates; Guppi is default only | Current Constitution; applicable lead persona; Git Repository Change Safety Protocol when relevant |
| `Tier 2 General/CoSyn-Git-Repository-Change-Safety-Protocol-v20.1.1.md` | CONDITIONAL | SESSION-ONLY | Git inspection or mutation, commits, branches, history, reset/push | — |
| `Tier 2 General/CoSyn-File-Versioning-Instructions-v20.2.1.md` | CONDITIONAL | PROJECT-CACHE | Creating or revising versioned files; canonical designation, lineage, version indexes, provenance | — |
| `Tier 2 General/CoSyn-GPT-Compute-Conservation-v20.1.1.md` | CONDITIONAL | PROJECT-CACHE | Execute an already approved/established plan in ChatGPT | — |
| `Tier 2 General/CoSyn-CCT-Prompt-Building-Directions-v20.1.1.md` | CONDITIONAL | SESSION-ONLY | Claude Code TUI prompt design, refinement, debugging, or execution-prompt preparation | — |
| `Tier 2 General/CoSyn-PowerShell-Script-Writing-Instructions-v20.1.1.md` | CONDITIONAL | SESSION-ONLY | Writing executable PowerShell scripts for user | — |
| `SEGaither/CoSyn-Private:prompts/CoSyn-PowerShell-Script-Development-Prompt-v20.1.1.md` | ON-REQUEST | SESSION-ONLY | User invokes the PowerShell Script Development Prompt or requests its guided script-development workflow | Tier 2 General PowerShell Script-Writing Instructions (applicable) |
| `Tier 2 General/CoSyn-Lock-v20.1.1.md` | ON-REQUEST | SESSION-ONLY | User invokes `Lock` | — |
| `SEGaither/CoSyn-Private:Tier 2 Personal/CoSyn-Editing-Preferences-v20.1.1.md` | CONDITIONAL | PROJECT-CACHE | Editing existing user artifacts with preservation/version instructions | — |
| `SEGaither/CoSyn-Private:Tier 2 Personal/CoSyn-User-Cognitive-and-Working-Profile-v20.1.1.md` | CONDITIONAL | PROJECT-CACHE | User-specific cognitive/working-style adaptation when material to task or collaboration | — |
| `SEGaither/CoSyn-Private:Tier 2 Personal/CoSyn-User-Voice-and-Style-Reference-v20.1.1.md` | CONDITIONAL | PROJECT-CACHE | Draft/revise writing in user's voice | — |
| `WBG General/CoSyn-Anti-AI-Prose-Signature-Gate-v20.1.1.md` | CONDITIONAL | PROJECT-CACHE | Explicit synthetic-prose/Anti-AI audit or correction | — |
| `WBG General/CoSyn-Writing-Team-Personas-v20.1.1.md` | CONDITIONAL | PROJECT-CACHE | Manuscript professional-team/persona and editing stages | — |
| `WBG General/CoSyn-Fiction-Drill-Review-Profile-v20.1.1.md` | CONDITIONAL | PROJECT-CACHE | Explicit general-fiction Drill review | — |
| `SEGaither/CoSyn-Private:WBG Personal/CoSyn-WBG-Personal-Project-Package-Creation-v20.1.1.md` | CONDITIONAL | PROJECT-CACHE | Personal WBG packaging; dependency and compatibility verification required before activation | Legacy package workflow evidence route below; exact compatible WBG package bind required (not established for CoSyn 20) |
| `SEGaither/CoSyn-Private:WBG Personal/CoSyn-WBG-Personal-Root-Profile-v20.1.1.md` | CONDITIONAL | PROJECT-CACHE | WBG Personal writing workflow requiring root profile | Applicable WBG parent authority; legacy personal refinement evidence when needed; package compatibility must be separately established |
| `SEGaither/CoSyn-Private:WBG Personal/CoSyn-WBG-Personal-Readme-v20.1.1.md` | ON-REQUEST | NO-CACHE | WBG Personal package guidance/README | — |
| `SEGaither/CoSyn-Private:Historical/WBG Personal/CoSyn-WBG-Personal-Validation-Report-v19.0.1.md` | ON-REQUEST | NO-CACHE | Historical source evidence only; not current governance or validation | — |
| `SEGaither/CoSyn-Private:Historical/WBG Personal/CoSyn-WBG-Personal-Provenance-v19.0.1.md` | ON-REQUEST | NO-CACHE | Historical source evidence only; not current governance or validation | — |
| `Candidates/WBG General/CoSyn-Writing-Project-Workbook-Template-v20.1.1.md` | ON-REQUEST | SESSION-ONLY | Explicit template review or use within authorized scope; CANDIDATE, not ratified governance | — |
| `SEGaither/CoSyn-Private:Tier 3 Personal/ATTAS/CoSyn-ATTAS-Drill-Review-Profile-v20.1.1.md` | CONDITIONAL | PROJECT-CACHE | Explicit ATTAS Drill; Bookfox overlay only if explicitly requested | — |
| `SEGaither/CoSyn-Private:Tier 2 Personal/CoSyn-TVA-Gmail-Retrieval-Prompt-v20.1.1.md` | ON-REQUEST | SESSION-ONLY | User requests this TVA email consolidation workflow | — |
| `Historical/WBG General/cgs-v17.0.0-wbg-general-project-package-creation-workflow-v1.0.0.md` | CONDITIONAL | NO-CACHE | WBG package creation: inspect exact historically ratified parent; evidence and compatibility resolution only, not automatic activation | `Historical/WBG General/cgs-v17.0.0-wbg-general-root-authority-v1.2.0.md`; legacy registration/sync contract, hierarchical bind profile, base registry, compatibility profile and dependency lock in `Historical/WBG General/`; verify exact required package sources |
| `SEGaither/CoSyn-Private:Historical/WBG Personal/cgs-v17.0.0-wbg-personal-refinement-and-promotion-protocol-v1.3.0.md` | ON-REQUEST | NO-CACHE | WBG Personal refinement lineage and dependency resolution; historical source evidence, not automatic activation | Current applicable WBG Personal root and verified parent compatibility |

## 3. Available but not automatically authoritative

- Guppi and Zero have intentionally identical public and private copies; use the applicable public route, not both copies as competing persona authority. Do not activate Guppi in place of a different User-designated lead. Retain the ratified preventive persona-rebind controls; no runtime benefit/cost determination was made.
- Superseded Index and Zero source files are preserved privately under `Historical/Superseded Artifact Index/`, `Historical/Source Baselines/` and `Historical/Superseded Personas/`. Their original version and ratification labels are historical, not current.
- The consolidated Checkpoint artifact governs the former provenance/verbatim and end-session package functions. Do not reactivate superseded workflows. Generic Provenance Workflow retains its distinct scope.
- ATTAS canon: `SEGaither/CoSyn-Private:Tier 3 Personal/ATTAS/CoSyn-ATTAS-Canon-v20.1.1.md` preserves the original ratified v1.1.2 source. A reported locally ratified v1.1.3 has not been established in the inspected repositories. Resolve the exact controlling source for ATTAS canon work; do not infer story changes or promote the older record.
- `Candidates/` in either repository holds inherited unratified or unresolved controls and templates. Presence, version numbers and migration do not authorize their activation. The unindexed Universal Project Instructions and response-behavior profile are preserved as candidate references, not promoted.
- Legacy WBG package sources in `Historical/WBG General/` are exact source evidence. The parent capability and actual dependency paths are now discoverable; their original package hashes, legacy compatibility constraints and ratification history remain unchanged. CoSyn 20 compatibility and exact complete legacy package binding are not established. Hold affected package construction until the required sources and applicable compatibility are verified. Do not convert the older compatibility profile into a blanket v20 exemption or promote unratified WBG candidates.
- The original personal validation report and provenance are historical evidence for their dated source configuration, not current runtime certification.
- Reference-only knowledge base: `knowledge-base/Guppi-CoSyn-Intro-v1.1.0.md` is available locally. The original LLM manual, large writing-reference corpus and original corpus index remain in the unchanged pinned public source repository at commit `601c68acb779e47e6293e479fe6d70a3da3a8c16`, under `CoSyn-18-core-trinity/knowledge-base/` and `CoSyn-18-core-trinity/WBG General/`. Retrieve relevant reference material only as needed; do not preload or claim it was duplicated.

## 4. Minimal exception and maintenance policy

- If a required current route fails, correct its path/identity through focused discovery; continue unaffected routing. Full binding fails only when a genuinely required source cannot be established or a required authority conflict remains unresolved.
- If a relevant file is missing from this directory, inspect the pertinent directory listing and at most the source candidates needed to resolve that task. Do not conduct routine repository-wide semantic scans.
- On an authorized canonical transition, reconcile the successor, predecessor status, directly affected dependencies and Index together; verify affected paths and stop. Use dynamic references to current authority for operating instructions and exact versions for historical provenance, integrity or genuine compatibility requirements. Retain historical and review evidence outside the routine route directory.
- The v19 Index lineage and prior ratification records are preserved unchanged in the pinned migration parent and private historical copies. This preparation does not supersede that Index without the User's separate adoption.
