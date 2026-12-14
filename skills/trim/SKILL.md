---
name: trim
description: Trim code and test bloat from a diff without losing correctness. Use when the user says 'trim', 'trim the fat', 'cut the fat', or asks to simplify or shrink a diff.
---

# Trim

Shrink the code and test diff against its base branch (usually `origin/main`) without dropping intended behavior or correctness. Default to subtraction. This is a code and test pass; do not mistake it for shortening a chat reply unless the user explicitly asked for that.

## 1. Inspect the full diff

Run `git diff --stat <base>` and read every changed file in full. Note the starting line count and test-to-production ratio before editing.

## 2. Cut what does not earn its keep

Remove dead branches, unused exports or fields, speculative edge guards, redundant validation, compatibility shims, and unrelated edits outside the goal. Replace hand-rolled wrappers, custom types, or utilities with existing repo patterns, SDKs, or framework primitives where available. Inline single-use helpers or indirection layers that make the code harder to read.

Delete low-value tests that mock the database or libraries to mirror the implementation, re-test domain rules through every caller, or exist only to pad coverage or appease review nits. Strip narrating comments, debug scaffolding, and leftover temporary files.

## 3. Verify and report

Re-run the relevant checks (typecheck, lint, tests) to prove nothing broke. Report the before and after `git diff --shortstat` (including test lines cut) and briefly summarize what was removed or simplified.
