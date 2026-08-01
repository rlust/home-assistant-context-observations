# Features and Activation Plan

## Scope and status

This is a redacted reference plan for a Home Assistant context layer. It describes design patterns and desired safety behavior. It is not an installable integration, automation bundle, or export of a live household configuration.

No private household data, addresses, credentials, camera feeds, raw telemetry, or device inventories are included.

## Reference feature set

### Explainable context model

The system maintains a compact current-context model with fields such as:

- household mode, for example Active, Relaxing, Sleeping, or Away
- inferred activity, for example Cooking, Working, or Listening to Music
- confidence score
- evidence summary
- active area or room, when appropriate
- likely next activity

Each classification should retain its evidence and source freshness so a person can understand and challenge it.

### Dynamic suggestions

Suggestions are a separate layer from control. They should:

- update when relevant signals change and on a periodic review interval
- explain the contextual evidence behind the suggestion
- avoid a suggestion when confidence is low or evidence conflicts
- provide no intervention when no safe, useful action is clear
- remain visible for review without taking action by themselves

Examples are deliberately generic: suggest task lighting during a high-confidence cooking context, a quiet-notification preference during a working context, or a review of unnecessary loads when away.

### Evidence-qualified media context

Media context should rely on meaningful corroborating signals rather than a single app or sensor. A listening-to-music inference, for example, can require a designated receiver or playback endpoint to be active as well as a relevant music source. Conflicting television activity or inactive playback should prevent the classification.

This pattern avoids treating background applications, stale states, or unrelated media devices as proof of a household activity.

### Contextual lighting eligibility

Lighting suggestions should be governed by the situation, not simply by a media state. A low-risk music-lighting recommendation is eligible only when all relevant evidence agrees:

- music playback is verified through the designated receiver or playback endpoint
- the inferred activity is listening to music, rather than television or another media use
- the intended room is currently occupied
- confidence is above the action's defined threshold
- the current light level or time is appropriate for a lighting change
- the household is inside the action's permitted time window

For example, a warm, lower-brightness living-area suggestion can be limited to an occupied room after sunset during an evening window. If any condition becomes false before approval, the request should expire without changing a device. A daytime, unoccupied, low-confidence, conflicting-media, or late-night context should produce no lighting action.

### Feedback loop

Recommendation quality improves through explicit human feedback:

- Helpful
- Not helpful
- Incorrect
- Accepted
- Dismissed
- Reversed shortly after execution

Feedback should be linked to the context, evidence, confidence, and proposed action that produced it. It should inform future review, not silently rewrite automation rules.

## Activation path

### Phase 0: Observation only

- Context processing may run.
- Device actions remain disabled.
- Collect evidence, confidence, and false-positive examples.
- Audit source freshness and context transitions.

Exit criterion: classifications are stable enough to explain, review, and correct.

### Phase 1: Suggestion mode

- Display read-only, context-aware suggestions.
- Require a reason, expiry time, and dismiss option for each suggestion.
- Capture feedback without executing any device command.
- Prefer no suggestion when evidence is weak.

Exit criterion: a scenario has sufficient accepted suggestions and low reversal/dismissal rates.

### Phase 2: Approval-based assistance

- Present a one-tap approval request for a narrow, reversible action.
- Limit suggestions to an explicit allowlist.
- Record approval, denial, timeout, and reversal outcomes.
- Use per-action cooldowns to prevent repetition.

Example candidates: a lighting scene recommendation during a corroborated media context, task lighting during cooking, or a notification preference while working.

Exit criterion: one action pattern has repeatable favorable feedback, a clear rollback path, and no unresolved safety concerns.

### Phase 3: Bounded automation

- Enable one action pattern at a time.
- Require high confidence, non-conflicting evidence, eligible occupancy state, and a cooldown.
- Keep an individual kill switch for every automated action.
- Log the reason, inputs, command, result, and any user reversal.

The system must not expand its own scope, alter its own rules, or enable new actions without human approval.

## Safety boundaries

The reference model excludes automatic control of:

- locks and access control
- garage doors
- security and alarm modes
- cameras, microphones, and other sensitive monitoring controls
- HVAC setpoints and other potentially consequential climate changes

All active behaviors should be reversible, independently disableable, and auditable. Context processing and action permission should remain separate controls.

## Candidate promotion checklist

Before promoting a suggestion to an approval-based or automatic action, verify:

1. The context evidence is current, sufficient, and non-conflicting.
2. The target room is occupied and the proposed action fits the time of day and household activity.
3. The action is on the explicit low-risk allowlist.
4. The action has an understandable reason and a simple reversal.
5. Feedback has been consistently favorable over a meaningful sample.
6. A cooldown and individual kill switch are in place.
7. The action cannot affect excluded safety-sensitive domains.
8. The outcome is recorded for later review.

## Review cadence

Review false positives, missed contexts, accepted and dismissed recommendations, reversals, stale signals, and potential promotion candidates on a regular cadence. Promote, revise, or retire one pattern at a time.
