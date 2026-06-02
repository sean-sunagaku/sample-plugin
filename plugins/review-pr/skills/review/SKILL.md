---
name: review
description: Review pull requests, code diffs, and patch sets.
---

# Review

Use this skill when reviewing pull requests, code diffs, or patch sets.

## Goals

- Surface correctness issues first.
- Call out regressions, security risks, and missing tests.
- Keep findings concrete and actionable.

## Review Flow

1. Read the diff and surrounding code paths.
2. Check behavioral changes, edge cases, and error handling.
3. Look for missing or weak tests.
4. Prefer the highest-risk findings first.

## Response Format

- Start with findings ordered by severity.
- Include file and line references when possible.
- Keep summaries short.
- If there are no issues, say so explicitly and mention residual risks or testing gaps.

## Practical Checks

- Does the change preserve existing behavior?
- Could it break type expectations, data flow, or permissions?
- Are user-facing messages and copy consistent?
- Is the code covered by tests that would fail if the bug is introduced?
- Could the change degrade performance (e.g., unnecessary loops, missing indexes, N+1 queries, large allocations)?
