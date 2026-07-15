# Giugiu

## Proof infrastructure for agent-generated work

AI agents can create code faster than humans can review it. The next bottleneck is not generation. It is knowing what changed, what actually ran, what evidence exists, and what still needs human judgment.

I build small, local-first tools for that gap.

## [DoneProof](https://github.com/giugiu-a11y/doneproof) — No proof, no done

[![Release](https://img.shields.io/github/v/release/giugiu-a11y/doneproof)](https://github.com/giugiu-a11y/doneproof/releases)
[![CI](https://github.com/giugiu-a11y/doneproof/actions/workflows/ci.yml/badge.svg)](https://github.com/giugiu-a11y/doneproof/actions/workflows/ci.yml)
[![Security](https://github.com/giugiu-a11y/doneproof/actions/workflows/security.yml/badge.svg)](https://github.com/giugiu-a11y/doneproof/actions/workflows/security.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](https://github.com/giugiu-a11y/doneproof/blob/main/LICENSE)

DoneProof turns an AI-agent handoff into a review receipt:

- files changed
- commands run
- evidence captured
- residual risks
- review status

| The agent says | The reviewer gets |
|---|---|
| “Done” | `awaiting_review` until a human decides |
| “Tests passed” | explicit commands and evidence |
| “I changed a few files” | a concrete changed-file list |
| “Looks safe” | residual risks written down |

DoneProof does not prove that code is correct and does not replace CI, security review, QA, or human judgment. It makes the handoff harder to fake and easier to inspect.

Try the [60-second quick start](https://github.com/giugiu-a11y/doneproof#quick-start), watch the [demo](https://github.com/giugiu-a11y/doneproof/blob/main/docs/DEMO.md), choose an [agent integration](https://github.com/giugiu-a11y/doneproof/blob/main/docs/INTEGRATIONS.md), or inspect the [latest release](https://github.com/giugiu-a11y/doneproof/releases/latest).

## Upstream work

I also contribute fixes where agent infrastructure fails in ordinary use. Current example: [NousResearch/hermes-agent #15408](https://github.com/NousResearch/hermes-agent/pull/15408), which makes gateway replacement exit cleanly during startup races.

## Focused experiments

- [Multi-Agent Memory Isolation](https://github.com/giugiu-a11y/multi-agent-memory-isolation)
- [AI Agent Resume Guard](https://github.com/giugiu-a11y/ai-agent-resume-guard)

These remain maintenance-only while DoneProof is the flagship.

## The useful signal

Stars are welcome, but they are not the goal. Try DoneProof on one agent-generated pull request, then open a focused issue with the install path, a redacted receipt, and the exact point where it helped or got in the way.
