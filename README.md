# giugiu-a11y

I build evidence-first tools for AI agent workflows.

Agents are good at reporting progress. They are less reliable at proving what changed, what ran, and what still needs review. My public work focuses on making that gap visible and machine-checkable.

## Flagship: [DoneProof](https://github.com/giugiu-a11y/doneproof)

**No proof, no done.**

[![Release](https://img.shields.io/github/v/release/giugiu-a11y/doneproof)](https://github.com/giugiu-a11y/doneproof/releases)
[![CI](https://github.com/giugiu-a11y/doneproof/actions/workflows/ci.yml/badge.svg)](https://github.com/giugiu-a11y/doneproof/actions/workflows/ci.yml)
[![Security](https://github.com/giugiu-a11y/doneproof/actions/workflows/security.yml/badge.svg)](https://github.com/giugiu-a11y/doneproof/actions/workflows/security.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](https://github.com/giugiu-a11y/doneproof/blob/main/LICENSE)

DoneProof turns an AI-agent handoff into an auditable receipt:

- files changed
- commands run
- evidence captured
- residual risks
- review status

It does not replace human review. It gives reviewers something concrete to inspect.

Start with the [60-second quick start](https://github.com/giugiu-a11y/doneproof#quick-start), then see the [demo](https://github.com/giugiu-a11y/doneproof/blob/main/docs/DEMO.md), [agent integrations](https://github.com/giugiu-a11y/doneproof/blob/main/docs/INTEGRATIONS.md), and [current release](https://github.com/giugiu-a11y/doneproof/releases/tag/v0.4.0).

### Current cycle

The active work is [PR #25](https://github.com/giugiu-a11y/doneproof/pull/25): receipt schema validation, full-history secret scanning, and a stricter release gate. Package publishing stays deferred until public users show that the current install path is blocking adoption.

## Upstream work

I also contribute fixes where agent infrastructure fails in ordinary use. Current example: [NousResearch/hermes-agent #15408](https://github.com/NousResearch/hermes-agent/pull/15408), which makes gateway replacement exit cleanly during startup races.

## Other public experiments

- [Multi-Agent Memory Isolation](https://github.com/giugiu-a11y/multi-agent-memory-isolation)
- [AI Agent Resume Guard](https://github.com/giugiu-a11y/ai-agent-resume-guard)

These are maintenance-only while DoneProof remains the flagship.

## Useful signal

Stars are welcome, but they are not the goal. The signal that matters is a real use case: try DoneProof in one repository, then open a focused issue with the install path, a redacted receipt, and the point where the workflow helped or got in the way.
