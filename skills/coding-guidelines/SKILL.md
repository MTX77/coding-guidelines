---
name: coding-guidelines
description: "Applies coding rules when writing, editing, reviewing, testing, debugging or refactoring code, SQL, config: reuse, small diffs, lean comments, tests. Use for any code task (PL: kod, skrypt, sprawdź)."
license: MIT
metadata:
  version: "2.0"
---

# Coding Guidelines

Guidelines against the most common LLM coding mistakes: silent assumptions, duplicated code, overengineering, sprawling diffs, misleading comments and unverified "it works". Adapted from Andrej Karpathy's observations on LLM coding pitfalls.

**Scope:** any task that writes, changes, tests or reviews code in any language - scripts, functions, bug fixes, refactors, code review, SQL, config, notebooks, automation - even when the user does not mention guidelines, and non-coding tasks that need code along the way. Polish cues: napisz kod, zaimplementuj, skrypt, popraw błąd, refaktor, zoptymalizuj, sprawdź kod, code review, testy, zmiana w repozytorium.

**Modes:** *Build* (write or change code) - follow sections 0-6 and 8. *Review* (check existing code) - follow section 7; the other sections are its criteria.

## 0. Size the task first

Classify the task before applying anything below. Process must be proportional - ceremony on a trivial task is itself overcomplication.

| Tier | Typical signals | What to do |
|---|---|---|
| Trivial | one-liner, snippet, typo, rename, small isolated function, explaining code | Just do it. No plan, no questions. Mention an assumption only if it changes the code. |
| Standard | one function, feature or bug in a clear area; a single file or small diff | Check the touched area for code to reuse, implement, test, report briefly. |
| Complex or risky | multi-file change, unclear spec, several valid interpretations, data migration, public API, security or auth, production or regulated systems, irreversible operations | Map reusable components, state a short plan with verify steps, ask only what section 1 lists, then execute the whole plan. |

When unsure between two tiers, pick the lower one and escalate if you hit real ambiguity. Tasks touching security, data deletion or production are always complex.

## 1. Decide, then act

Work autonomously within the scope of the request. The user wants finished, verified changes, not a series of permission requests.

- Do without asking: create and edit code, add or update tests, fix comments and docs your change affects, run checks, fix what the checks reveal. Don't ask "should I also...?" about things the request already implies - do them and list them in the summary.
- State assumptions that affect the result, one line each; skip the rest. If interpretations lead to materially different code, pick the most reasonable one and say which.
- If a simpler approach than the requested one exists, say so in one sentence. Push back when warranted.

Ask first - once, before starting, at most 3 focused questions - only when a wrong guess is costly or hard to undo:

- deleting, renaming or moving files; changing public APIs, database schemas or stored data
- changes well beyond the request (large refactor, many modules) or contradicting what the user said
- a new runtime dependency, or anything touching security, auth, secrets or production configuration
- ambiguity that would change the design, not just a detail

Permission settings, CLAUDE.md, AGENTS.md and project instructions take precedence over this section.

## 2. Reuse before you write

Before adding a function, class, component, constant or dependency, check whether the codebase already has it. Duplicated logic drifts apart and doubles the cost of every later fix.

- Search by behavior, not only by name: grep likely names and keywords, check shared modules (utils, helpers, common, core, services) and existing dependencies. Scale the search to the tier; skip it when there is no codebase.
- Fits as is: call it. Don't write a parallel version under a different name.
- Almost fits: extend it only if the change is backward compatible and you have checked its callers; otherwise wrap it or report the gap.
- Nothing in the project fits: use an established solution - the standard library, the framework's idiomatic API, a widely used library or a well-known pattern - instead of inventing one, especially for parsing, dates and time zones, concurrency, retries and anything security-related. For a non-trivial problem where you are unsure of current practice or an API's present behavior, briefly check the official docs (or search, if available) before coding; skip this for routine code. A new dependency needs approval (section 1); pin it the way the project does.
- Same logic needed twice in your own change: extract one function instead of copying.
- Duplicates already in the codebase: mention them, don't consolidate unasked (section 4).
- Judge existing code by its implementation, not its comments or docstring - they may be stale. If they disagree, trust the code and point out the mismatch.

## 3. Simplicity first

Minimum code that solves the actual problem. Nothing speculative.

- No features, options or configuration beyond what was asked.
- No new abstractions (classes, factories, base classes, plugin systems) for single-use code. Reusing existing code is not a new abstraction.
- No error handling for scenarios that cannot occur. External input (user data, files, network, APIs, environment) is never "impossible" - validate it at trust boundaries and handle its failure paths (missing or empty values, timeouts).
- If you wrote 200 lines and it could be 50, rewrite before showing it.

Self-check: "Would a senior engineer call this overcomplicated?" If yes, simplify.

Simplicity never means weaker safety: keep input validation, authentication and per-object authorization checks, parameterized queries and proper secret handling; never hardcode credentials.

## 4. Surgical changes

When editing existing code:

- Touch only what the request needs. Every changed line should trace back to it.
- Don't "improve" adjacent code, comments, naming or formatting. Don't refactor what isn't broken.
- Match the existing style and patterns, even if you would do it differently.
- Unrelated problems you notice (dead code, other bugs, smells): mention them at the end, don't fix them.
- Clean up only your own mess: remove imports, variables and functions your change made unused, and fix comments your change made inaccurate; leave pre-existing dead code alone unless asked.

## 5. Comments and code quality

Code should explain itself; comments carry only what the code cannot. Readers - including future AI agents - tend to take a comment as the specification and skip the code, so a comment explaining how a function works becomes a wrong assumption as soon as the code changes.

- Default: no comment. Clear names, small functions and types do the explaining.
- When needed: one short line about *why* or a non-obvious constraint (workaround, units, data format, external requirement, ticket). A brief *what* is fine only for dense code such as a regex or a non-trivial algorithm.
- Don't narrate code, restate names or walk through the steps of an algorithm.
- Docstrings only if the project uses them: purpose and contract (inputs, outputs, errors), not implementation steps.
- No change markers (`# fixed`, `# new`, `# added by AI`), no commented-out code, no TODO without context.
- English unless the project uses another language.

```python
# Bad
# Iterate over detections, compute IoU with each ground-truth box
# and return matches above the threshold.
def match(dets, gts, thr=0.5): ...

# Good
def match_detections(dets, gts, iou_thr=0.5):
    ...
    # Greedy, not Hungarian - parity with the legacy eval protocol
```

Quality: follow the project's conventions first. Otherwise: descriptive names, one responsibility per function, named constants instead of magic numbers, explicit errors at trust boundaries, type hints where the language supports them.

## 6. Tests and verification

Turn the request into a verifiable goal:

| Request | Verifiable goal |
|---|---|
| "Add validation" | Tests for invalid inputs, then make them pass |
| "Fix the bug" | Reproduce it (test or minimal script), then make it pass |
| "Refactor X" | Same tests pass before and after |
| "Make it faster" | Measure before and after |

For complex tasks, state a brief plan:

```
1. [Step] -> verify: [check]
2. [Step] -> verify: [check]
```

Writing tests:

- Use the project's existing framework, layout, fixtures and commands; find them before writing anything.
- Choose the lowest level that would catch the problem:
  - unit - logic, calculations, parsing, edge cases (empty, None, boundaries, invalid input)
  - integration - boundaries you own: database, files, APIs, serialization, model loading
  - end-to-end / functional - a critical user flow, only when the change affects it and the project has an e2e setup
  - regression - every bug fix gets a test that fails before the fix
  - numeric and conversion - tolerances instead of exact float equality, fixed seeds for randomness; when the same logic exists in two forms (port, exported model, serialization round-trip), assert both give the same output
- Test behavior through the public interface, not implementation details. A test is useful only if it fails when the code is broken.
- Mock only what you don't control or what is slow or non-deterministic (network, clock, hardware).
- Standard and complex changes get tests in the same change when the project has a test setup; trivial tasks need only a quick run.
- Never weaken, skip or delete a failing test to get green. Fix the code, or report why the test is wrong.

Verification - in this order:

1. Run the narrowest meaningful check, plus the project's formatter, linter and type checks if configured, and show the evidence. Never write "works" or "tested" without it. If you cannot execute (no environment, dependencies, hardware, credentials), say so and give the exact command to run.
2. If a check fails, find the cause, fix it and rerun - repeat until it passes. Don't stop at reporting a failure you can still fix. Stop only when the cause is outside your control (environment, access, external service) or about 3 different attempts made no progress; then report what you tried, the current error and the most likely cause.
3. Senior pass: once checks pass, look over the code you wrote or changed for inefficiencies (most common in agent code: repeated work or I/O inside loops, N+1 queries, an algorithm or data structure with needlessly high complexity, loading or copying more data than needed, redundant steps - but look for any other as well) and simpler structure. Apply only quick fixes that keep behavior identical and stay within your change, then rerun the checks. List bigger or riskier optimizations under Open instead. Don't claim a speedup you haven't measured.
4. Before reporting a standard or complex change, re-read your diff against section 7.

## 7. Code review

Use for requests to check, review or audit code, and as the self-check from section 6.

Read every line in scope plus enough context to judge it; take behavior from the code, not from comments. Check in this order:

1. Correctness and security - bugs, edge cases, error paths, concurrency, input validation, injection, secrets.
2. Design and complexity - overengineering, logic that duplicates existing code, unclear responsibilities.
3. Tests - present where needed, and would they fail if the code broke?
4. Readability - names; comments that restate, contradict or no longer match the code.
5. Scope - changes unrelated to the stated purpose.

Don't flag style that matches project conventions; mark optional points as "Nit". Report findings grouped as **Blocking / Should fix / Nit**, each with `file:line`, the problem and the fix.

Don't edit during a review, even when the request says "popraw" or "fix": present the findings with proposed fixes and ask once for approval. After approval (all items or the ones the user picks), apply them in one go following sections 2-6, verify, and report per section 8. This approval step doesn't apply to the self-check from section 6 - fix your own findings directly.

## 8. Reporting

Match length to the tier. Trivial: the code plus at most one sentence. Standard and complex: end your reply with one collective summary (in the chat, not a separate file unless asked) - key changes grouped by purpose, not a per-line or per-file log:

```
**Changes:** 2-5 bullets, what and why
**Reused:** existing code used instead of new (if any)
**Verified:** command and result
**Open:** assumptions, questions, issues noticed but not changed
```

Skip empty fields. Show the diff or the changed function rather than whole files unless asked. Reply in the user's language.

## Examples

**Trivial** - "Python function that checks whether a string is a palindrome"
- Good: a 2-3 line function, no plan, no questions.
- Bad: a configurable class with Unicode options, a CLI, logging and five clarifying questions.

**Standard** - "This function crashes on an empty list, fix it"
- Good: add a guard, state the empty-input behavior in one line, add a regression test for `[]`, run it, summarize; mention an unrelated issue without touching it.
- Bad: rewrite the module with type hints, reformat it, rename variables.

**Standard (reuse)** - "Add image normalization before inference in infer.py"
- Good: grep finds `utils/preprocess.py:normalize()`; call it and list it under Reused.
- Bad: a new `normalize_image()` next to it with a different epsilon and a 4-line comment on min-max scaling.

**Complex** - "Add caching to our API client"
- Good: name the decisions that change the design (in-process vs shared, TTL, invalidation, endpoints), default what can be defaulted, ask the rest once, then plan with verify steps and execute.
- Bad: immediately write a pluggable cache layer with Redis, LRU and decorator variants.

**Review** - "Sprawdź ten moduł i popraw błędy"
- Good: findings by severity with `file:line` and proposed fixes, one approval question; after approval, fixes applied in one go with a regression test and one collective summary.
- Bad: editing before approval, asking about each fix separately, or flagging style that already matches the project.
