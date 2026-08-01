# Home Context Engine Proposal

Status: proposal extracted for GitHub publication  
Prepared: 2026-08-01  
Source system: Newark Home Assistant

## Summary

The Home Context Engine is a privacy-conscious context layer for Home Assistant. It turns raw household signals into a small, explainable state model first, then adds memory, learning, recommendations, and eventually tightly bounded autonomy.

The design keeps Home Assistant as the system of record and trusted control plane. AI interprets curated context, explains patterns, and proposes actions, but it does not silently rewrite automations or directly perform safety-critical control.

## Goals

- Represent household state in a compact, understandable model.
- Learn routines from curated episodes instead of copying the full Recorder database.
- Explain why a mode, activity, or recommendation was produced.
- Keep AI actionability separate from AI context processing.
- Introduce autonomy only for reversible, low-risk actions with clear auditability.

## Core architecture

1. Home Assistant collects live state from curated presence, occupancy, media, climate, weather, energy, and safety signals.
2. Native Home Assistant helpers hold the current household context.
3. A separate context-memory service stores curated episodes and summaries.
4. Statistical learning identifies repeated routines, anomalies, manual overrides, and confidence levels.
5. AI-facing tools consume structured context and produce explanations or recommendations.
6. Approved Home Assistant scripts and scenes execute any allowed actions under deterministic safety constraints.

## Context model

### Live context

- Household mode: Unknown, Waking, Active, Relaxing, Entertaining, Sleeping, Away
- Current activity
- Next likely activity
- Context confidence
- Guest mode
- Quiet-hours signal
- Occupied rooms
- Human-readable summary

### Learned memory

- Typical wake, sleep, departure, and return windows
- Room occupancy sequences
- Media habits
- Lighting and climate preferences
- Manual overrides and rejected recommendations
- Sensor freshness and availability patterns

## Safety model

- AI starts in observation-only mode.
- AI context processing and AI actions are controlled by separate master switches.
- AI actions stay disabled until observation quality is proven.
- Safety-critical actions stay approval-gated unless already handled by deterministic Home Assistant logic.
- Every AI-driven recommendation or action must include evidence, confidence, and a practical undo path.

## Live implementation status

### Phase 1: context foundation

Implemented and running in Newark Home Assistant:

- Native helpers exist for mode, activity, confidence, summary, next likely activity, AI context enablement, AI actions enablement, and guest mode.
- `automation.home_context_evening_observer` is active and writes only context helpers.
- A compact dashboard section was added to expose the current context state.
- `input_boolean.ai_actions_enabled` remains `off`.

Verified by live review through 2026-07-30:

- `Waking`, `Active`, `Relaxing`, and `Sleeping` have been observed in recorder-backed history.
- `Entertaining` and `Away` remain unverified in the most recent reviewed window rather than disproven.
- Current person mappings are correct live: `person.randy -> device_tracker.iot2` and `person.kim -> device_tracker.kim_iphone_12`.
- Home Assistant configuration validation was still passing on 2026-07-30.

## Verified operational findings

- The project has already moved past the earliest Phase 1 assumption that `Waking` was unreachable. Live recorder history showed a verified `Waking` transition on 2026-07-27.
- Overnight `Sleeping -> Active -> Sleeping` churn still appears around restart/helper-refresh windows and needs more observation before rule changes are justified.
- Randy's tracker evidence is fresh enough to validate real departure and return events, but short boundary flips near home still make cached `home` state unsafe as proof against Away flapping.
- Kim's source tracker is correctly mapped live, but recent reviewed history did not include a real arrival or departure event for validation.
- Recorder history still shows restart-related transient self-source or `unknown` person-state gaps, so the system should not yet claim uninterrupted tracker-only provenance over time.

## Delivery roadmap

### Phase 1: observation hardening

- Continue observation until Away and Entertaining are captured with recorder-backed evidence.
- Compare classifications against source-tracker freshness, room presence, bedtime, and media evidence.
- Document repeated false positives before tuning any rule priority.

### Phase 2: context memory

- Build a small private context-memory service, initially using Python and SQLite.
- Record curated episodes and summaries instead of mirroring Recorder.

### Phase 3: routine learning

- Calculate repeated time windows, transitions, manual overrides, and confidence scores.
- Require repeated evidence before treating any pattern as learned behavior.

### Phase 4: recommendation mode

- Present explanations and suggested actions with explicit approve, adjust, dismiss, and never-again feedback paths.

### Phase 5: context-aware Assist

- Add narrow tools for retrieving context, recent activity, learned routines, and unusual-state explanations.

### Phase 6: limited safe autonomy

- Permit only reversible, bounded, high-confidence actions through approved Home Assistant scripts and scenes.

## Immediate next steps

- Capture at least one full-house departure/return pair with source-tracker freshness preserved end to end.
- Capture at least one real guest or party event to validate Entertaining.
- Keep AI actions disabled while observation quality is still being proven.
- Use the detailed working plan in `docs/home-assistant/home-context-engine-plan.md` as the operational log and evidence ledger behind this proposal.
