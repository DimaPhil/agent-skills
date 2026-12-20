---
name: determinism-techniques
description: Catalog of techniques that move agent judgment into deterministic code (codebase shape, static analysis, testing, formal methods, runtime checks, feedback loops), used to research and explain a technique or to audit which ones a repository uses and which to add next. Use when asked how to make agent output more predictable through code rather than prompts, or about any technique in the list.
disable-model-invocation: true
---

# Determinism techniques

Most techniques below push agent judgment into determinism: results become more predictable and cheaper in tokens as the codebase governs itself, and the code stays yours rather than a vendor product. Only a sliver needs agent judgment in rules, skills or prompts, and that sliver needs evals that confirm it improves outcomes.

## Step 1: pick the mode

Unless the request already says, ask both in one round, through the runtime's question tool when it has one, with the recommended option first and marked as recommended:

- **Mode.** Explain (research techniques and explain them) or Audit (map which techniques this repository uses and recommend what to add). Recommend Explain when the user named a technique, otherwise Audit.
- **Scope.** For Audit, recommend the whole list. For Explain, recommend the named techniques, else the layer with the biggest gap in this repository.

## Explain

For each technique: what it is, which class of bug it rules out, what it costs to adopt, the established tools for this stack (checked against current documentation, not memory), and a small example written against real code in this repository.

## Audit

For each layer: what is in place (file paths, configs, CI jobs), what is missing, and whether it matters for this codebase. Skip techniques that do not fit, such as formal methods for simple CRUD. End with the top 3 additions ranked by bugs prevented against effort, each with its first concrete step.

## The list

1. Codebase shape (the right thing is the easy thing)

• Type systems, making illegal states unrepresentable, refinement types
• Refactoring, deep modules, clear module boundaries
• Codemods for repo-wide changes, done with tools that edit the syntax tree instead of find-and-replace
• Deleting dead code and legacy APIs so agents can't copy the wrong pattern

2. Static analysis (catches problems before anything runs)

• Type checking, custom lint rules, formatters
• Architecture and import-boundary checks, dependency rules
• Dead code and unused-export detection

3. Testing (checks behavior on examples)

• Integration, and end-to-end tests (less unit tests)
• Snapshot/expect and golden tests
• Property-based testing, fuzzing
• Model-based testing, differential testing (comparing two implementations), contract tests
• Mutation testing, which checks whether your tests would actually catch a bug

4. Formal methods (proves behavior on all inputs)

• Model checking with TLA+
• Proof assistants like Lean or Coq
• SMT solvers like Z3, design by contract

5. Runtime (checks what actually happens in production)

• Runtime verification, assertions, invariants
• Deterministic simulation testing (FoundationDB and Antithesis do this), record and replay
• Observability and tracing, feature flags, canary releases

6. The feedback loop (what makes all of the above usable by agents)

• CI gates, hermetic and reproducible builds, sandboxed environments
• Fast test loops, evals

7. Agent judgment

• Rules, skills, prompts, and code review, only for things no tool above can decide

Talk: https://www.youtube.com/watch?v=O_zcc6Xl12g
