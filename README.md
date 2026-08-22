# Giugiu

## AI can say “done.” I build tools that ask: “show me.”

AI coding tools are fast, but their answers can sound more certain than the work really is. When an AI says it finished something, you still need to know what it changed, what it checked, and what a person should review.

I build small open-source tools that make that easier.

## [DoneProof](https://github.com/giugiu-a11y/doneproof) — No proof, no done

[![Release](https://img.shields.io/github/v/release/giugiu-a11y/doneproof)](https://github.com/giugiu-a11y/doneproof/releases)
[![CI](https://github.com/giugiu-a11y/doneproof/actions/workflows/ci.yml/badge.svg)](https://github.com/giugiu-a11y/doneproof/actions/workflows/ci.yml)
[![Security](https://github.com/giugiu-a11y/doneproof/actions/workflows/security.yml/badge.svg)](https://github.com/giugiu-a11y/doneproof/actions/workflows/security.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](https://github.com/giugiu-a11y/doneproof/blob/main/LICENSE)

DoneProof gives every AI coding job a receipt:

- what changed;
- what was checked;
- what proof was saved;
- what could still go wrong;
- whether a person has reviewed it.

| The agent says | The reviewer gets |
|---|---|
| “Done” | “Ready for a person to review” |
| “Tests passed” | Which checks were reported and what proof was left |
| “I changed a few files” | The actual file list |
| “Looks safe” | The remaining risks, written down |

It does not magically prove that the code is right. It makes vague AI promises easier to check.

Try the [60-second quick start](https://github.com/giugiu-a11y/doneproof#quick-start), watch the [demo](https://github.com/giugiu-a11y/doneproof/blob/main/docs/DEMO.md), choose an [agent integration](https://github.com/giugiu-a11y/doneproof/blob/main/docs/INTEGRATIONS.md), or inspect the [latest release](https://github.com/giugiu-a11y/doneproof/releases/latest).

## I also fix tools I use

One example is [this fix for Hermes Agent](https://github.com/NousResearch/hermes-agent/pull/15408), which handles a startup problem more cleanly.

## Start here

Try DoneProof on one change made by an AI:

1. follow the [60-second quick start](https://github.com/giugiu-a11y/doneproof#quick-start);
2. inspect the passing and failing [receipt examples](https://github.com/giugiu-a11y/doneproof/tree/main/examples/receipts);
3. add the [GitHub Action](https://github.com/giugiu-a11y/doneproof/blob/main/docs/GITHUB_ACTION.md) when you want the same rule in pull requests.

The current public release is [v0.5.0](https://github.com/giugiu-a11y/doneproof/releases/tag/v0.5.0).

## The feedback that matters

Stars are nice, but a real test is more useful. Try it once and [tell me](https://github.com/giugiu-a11y/doneproof/issues/new/choose) what helped, what confused you, or where it got in the way. Please remove private information before sharing a receipt.
