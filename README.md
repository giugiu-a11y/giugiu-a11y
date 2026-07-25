# Giugiu

## Better evidence for AI-assisted code review

AI agents can produce changes quickly. Reviewers still need to know what
actually ran, which Git change the result belonged to, and where human judgment
is still required.

I build small, local-first tools for those specific failure points. Each project
works independently; this is not a suite or a claim of agent autonomy.

## [DoneProof](https://github.com/giugiu-a11y/doneproof)

**Run the check. Get a shareable receipt tied to the current Git change.**

Captured Proof runs one selected command, captures the observed result, sanitizes
the output, and records a digest of the selected Git scope. It gives a reviewer
something concrete to inspect instead of another typed “tests passed” claim.

[Quick start](https://github.com/giugiu-a11y/doneproof#quick-start) ·
[demo](https://github.com/giugiu-a11y/doneproof/blob/main/docs/DEMO.md) ·
[integrations](https://github.com/giugiu-a11y/doneproof/blob/main/docs/INTEGRATIONS.md) ·
[releases](https://github.com/giugiu-a11y/doneproof/releases)

DoneProof records local execution evidence. It does not prove correctness,
security, completeness, independent attestation, or merge safety.

## Two other narrow controls

### [Continuity Loop](https://github.com/giugiu-a11y/continuity-loop)

Resume the right work, from the right session lineage, with a handoff that
cannot silently become a new instruction.

### [Memory Boundary](https://github.com/giugiu-a11y/memory-boundary)

Keep scratch notes private. Promote only evidence-backed state into the next
agent handoff.

## Upstream work

I also contribute focused fixes to agent infrastructure. One example is
[NousResearch/hermes-agent #15408](https://github.com/NousResearch/hermes-agent/pull/15408),
which makes gateway replacement exit cleanly during startup races.

## Useful feedback

Try one tool on a real code change. Then open a focused issue with the install
path, a redacted artifact, where it reduced review work, and where it added
ceremony. Repeat use is more informative than a star.
