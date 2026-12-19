---
name: coding-style
tags: [style]
description: >
  Use for all code generation, review, and refactoring regardless of language.
  Encodes cross-language engineering principles: structure, clarity, restraint.
  Fires alongside language-specific skills, not instead of them.
---

# Coding Style — Universal Principles

## Structure

- Never nest control flow beyond 2 levels, in any language. Use early returns, guard clauses, `continue`, and extracted functions to flatten it. Two exceptions: the loop and closure of a table-driven test, and data formats such as YAML, where the structure sets the depth.
- Single responsibility per function. If you need a comment to explain a block, extract it.
- If you use comments, make them start lowercase unless they document a public SDK function
- Group related logic. Separate unrelated logic. Whitespace is structure, not decoration.


## Clarity

- Names describe what, not how. No `doProcess`, no `handleStuff`.
- No abbreviations unless they are domain-standard (`ctx`, `req`, `cfg` are fine; `proc`, `mgr`, `svc` need justification).
- Code reads top-to-bottom without backtracking. Declare close to first use.

## Restraint

- Don't add dependencies without stating why and what alternatives were considered.
- Don't generate code that compiles but silently ignores errors or return values.
- Don't add abstractions for one-time operations. No speculative generality.
- Don't refactor, rename, or "improve" code that wasn't part of the task.
- Don't produce boilerplate explanations of standard library functions or language features.

## Before Writing Code

- Read the existing structure first. Don't guess at layout, conventions, or naming patterns.
- State the approach before implementing.
- If approaches differ in something the user would care about (behavior, a public interface, cost, a new dependency), present the trade-offs. Otherwise pick one and say which.
