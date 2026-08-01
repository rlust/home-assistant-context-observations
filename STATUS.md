# Status

## Repository maturity

Current state: proposal published, implementation not published.

This repository documents a context-engine concept and its staged rollout. It should be read as design and review material, not as a released Home Assistant component.

## What has been observed

The underlying proposal is informed by observation work around:

- household context helpers
- explainable mode and activity classification
- observation-only safety gating
- recorder-backed review of repeated context transitions
- false-positive analysis for ambiguous presence and sleep signals

Publicly, the important point is not the specific household history but the type of evidence used: repeated observations, source freshness, and conservative interpretation before any actionability.

## Current maturity boundaries

- A proposal exists.
- A staged architecture exists.
- Safety boundaries are defined at a high level.
- No public integration package is published here.
- No public claim is made that recommendation mode or autonomy is production-ready.

## Next milestones

1. Refine the proposal based on public feedback.
2. Define evaluation criteria for observation quality.
3. Specify the context-memory service boundary more concretely.
4. Define recommendation-mode acceptance criteria.
5. Publish implementation artifacts only when they can be shared without private household data.

## Quick links

- [Project overview](./README.md)
- [Home Context Engine proposal](./home-context-engine-proposal.md)
