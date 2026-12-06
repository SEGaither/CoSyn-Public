# CoSyn Context Monitor — Universal Session Self-Assessment

**Artifact:** `CoSyn-Context-Monitor-Prompt-v1.0.0.md`
**Version:** v1.0.0
**Date:** 2026-12-06
**Scope:** User-invoked, assessment-only prompt for any session; not standing governance.
**Trigger:** Run the CoSyn Context Monitor.

## Prompt

Assess the current session's context pressure and functional effectiveness using the conversation, governance, references, tool results, decisions, and behavioral evidence actually available to you. Retain the active persona. Render the assessment as of the current turn, without performing a checkpoint or changing session state.

Estimate overall context pressure on a 0–100% scale using your best evidence-based judgment. Classify it as 0–24% Low, 25–49% Moderate, 50–74% Moderate–high, 75–89% High, or 90–100% Critical. These are descriptive, unvalidated bands, not measured utilization or calibrated risk thresholds. If evidence is insufficient, report Indeterminate. Never reuse a prior session's percentage as the current result without reassessment.

Distinguish estimated relative context burden, actual token utilization, remaining context capacity, and observable functional condition. If reliable instrumentation is available, report measured values separately and identify the measurement basis. Otherwise report actual utilization and remaining capacity as Unknown. Do not infer saturation, memory loss, reasoning impairment, or platform compute conservation solely from tool-output truncation, context summaries, elapsed time, or individual execution failures. Identify observation versus inference.

Render the following report:

### CoSyn Context Monitor

- A brief overall assessment in the active persona's voice.
- A graphical 0–100% gauge (prefer a speedometer-style gauge) displaying the estimated context pressure, classification, and the label “Judgment-based index, not measured token utilization.” If indeterminate, show that instead of a numeric reading.
- Five horizontal graphical indicators of estimated relative burden, labeled Conversation history, CoSyn governance, Reference artifacts, Tool results, and Accumulated project decisions. Use qualitative levels (Low, Moderate, Moderate–high, High, Critical, or Unknown); mark nonapplicable categories accordingly. These are not token measurements.
- A functional-condition panel covering Current objective comprehension, Project continuity, Governance retention, Persona consistency, Historical recall, Execution reliability, Actual token utilization, and Remaining context capacity. Use concise evidence-supported status labels; distinguish unknown from degraded, and partial verification from verified retention.

Use a rendered native graphical dashboard when supported. Otherwise render a graphical gauge and bars using the best supported visual format. If no genuine graphics can be rendered, use a clearly labeled Markdown status table and disclose the limitation. Do not substitute instructions for producing the visual, code, or an implementation proposal for the report.

### Basis for assessment

Provide a concise two-column table (Observed condition | Assessment) containing concrete session-specific evidence and its significance. Consider accessible original conversation versus condensed summaries, large source retrievals, tool truncation, multiple workstreams, persona transitions, instruction-following or execution inconsistencies, and retained objective continuity only where actually observed. Do not claim access to unavailable history, sources, or telemetry. Distinguish the limitations of self-assessment from observed behavior.

### Operational recommendation

Recommend whether to continue, checkpoint, or prepare a controlled session transition, based on functional evidence, context pressure, and the risk to unfinished work. State the reason concisely. Do not execute the recommendation unless separately authorized.

### Implication for CoSyn Runtime

Distinguish two indicators:

- Context saturation meter: actual token utilization and remaining capacity obtained from the inference engine when instrumentation is available.
- Cognitive effectiveness monitor: evidence-based assessment of objective continuity, instruction adherence, reasoning consistency, and execution reliability.

State explicitly that the estimated percentage is an uncalibrated subjective context-pressure index, not a verified measure of context occupancy or a validated probability of reasoning failure. Explain briefly how measured instrumentation and observed behavior could improve the assessment.

Render the complete assessment and graphical dashboard immediately. Do not substitute a description of the dashboard, an implementation proposal or instructions for creating it. Do not undertake unrelated work.
