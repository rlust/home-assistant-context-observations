# Home Assistant Context Observations

This repository publishes a proposal for a Home Assistant context layer that turns curated household signals into a small, explainable state model before introducing memory, learning, recommendations, or tightly bounded autonomy.

## Current status

This repository is proposal-only.

It does not contain:

- a packaged Home Assistant integration
- a production deployment
- installable automation bundles
- live configuration exports
- private household history or raw telemetry

It currently contains a written proposal, a public status summary, and a feature/activation plan so the concept, safety posture, and next milestones can be reviewed in isolation.

## Project purpose

The project explores how Home Assistant can remain the trusted control plane while a separate context layer:

- summarizes live context in understandable terms
- records curated episodes instead of cloning full Recorder history
- learns patterns cautiously from repeated evidence
- explains why it inferred a mode or recommendation
- keeps any future autonomy limited, reversible, and safety-bounded

## Safety posture

The design is intentionally conservative:

- observation comes before action
- AI context processing and AI actions are separate controls
- safety-sensitive actions are excluded from autonomous execution
- evidence and confidence are required for recommendations
- any future action path is expected to be auditable and reversible

## What is included

- [Proposal](./home-context-engine-proposal.md): the primary design document
- [Status](./STATUS.md): a concise maturity snapshot and next milestones
- [Features and activation plan](./FEATURES_AND_ACTIVATION_PLAN.md): a redacted reference model for explainable suggestions and staged, bounded activation

## Intended architecture

The proposal describes a staged architecture:

1. Home Assistant exposes curated live signals.
2. Native helpers hold a compact current-context model.
3. A separate memory service stores curated episodes and summaries.
4. Statistical learning identifies repeated routines and anomalies.
5. AI-facing tools produce explanations and recommendations.
6. Approved Home Assistant scripts or scenes execute only bounded, safe actions.

## What is not included

This repository deliberately avoids publishing:

- private addresses, occupancy logs, or household-identifying details
- raw recorder dumps
- camera or microphone data
- credentials, tokens, or environment secrets
- claims that a finished product already exists

## Feedback and contribution

Feedback is welcome, especially on:

- the safety model
- context-state vocabulary
- memory boundaries
- evidence and confidence design
- proposal structure and rollout sequencing

Useful contribution styles for now:

- open an issue describing risks, gaps, or alternative designs
- suggest edits that make the proposal clearer or more conservative
- propose validation criteria for moving from observation to recommendation mode

Until an implementation is published, contributions should focus on design review, threat modeling, observability, and evaluation criteria rather than feature claims.
