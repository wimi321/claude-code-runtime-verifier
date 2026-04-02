# Runtime Verifier

[![Repo](https://img.shields.io/badge/github-runtime-verifier-skill-181717?logo=github)](https://github.com/wimi321/runtime-verifier-skill)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](./LICENSE)
[![Collection](https://img.shields.io/badge/collection-claude--code--skills--extract-blue)](https://github.com/wimi321/claude-code-skills-extract)

Use when a code change must be verified by actually running the app, endpoint, or CLI flow instead of relying only on unit tests.

English | [简体中文](./README.zh-CN.md)

## Why This Skill Exists

Runtime Verifier packages a reusable Claude Code workflow as a standalone public skill repository. It is designed for agent teams that want a well-documented, installable, and maintainable capability rather than an internal prompt fragment.

## Highlights

- Focused, reusable workflow with a clear trigger boundary
- Standalone skill root that works well in agent workspaces
- Agent metadata in `agents/openai.yaml`
- Public provenance back to the extracted Claude Code source
- Bilingual documentation for English and Chinese readers

## What It Is Good At

- Verify changes against running software
- Running the workflow described in `SKILL.md` with explicit boundaries
- Producing repeatable outputs for operators and agent runtimes

## Example Requests

- Actually run the app and prove this change works.
- Verify this endpoint or CLI flow in a live environment.

## Workflow

1. Translate the request into a concrete verification plan.
2. Start the needed app, server, or CLI environment.
3. Execute the runtime checks exactly as planned.
4. Report pass/fail per step with evidence.
5. Clean up any processes or sessions you started.

## Inputs

- Verification target
- Expected runtime behavior
- Environment startup instructions

## Outputs

- Verification plan
- Pass/fail evidence
- Cleanup summary

## Success Criteria

- The behavior was exercised in a live runtime.
- Evidence is explicit.
- Started processes were cleaned up.

## Non-Goals

- Stopping at unit tests only
- Vague confidence statements with no evidence

## Installation

### Use as a standalone skill

Clone this repository and place the repository root in a compatible skill directory.

### Use from a larger collection

This skill is also included in the parent collection:

- [claude-code-skills-extract](https://github.com/wimi321/claude-code-skills-extract)

## Repository Layout

- `SKILL.md`: canonical skill instructions
- `README.md`: English project overview
- `README.zh-CN.md`: Simplified Chinese project overview
- `agents/openai.yaml`: UI-facing metadata for agent runtimes
- `references/`: provenance and support notes
- `LICENSE`: repository license

## Provenance

Derived from `src/skills/bundled/verify.ts`.

## Related Projects

- Parent collection: [claude-code-skills-extract](https://github.com/wimi321/claude-code-skills-extract)
- GitHub repository: [runtime-verifier-skill](https://github.com/wimi321/runtime-verifier-skill)
