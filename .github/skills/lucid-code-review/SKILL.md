---
name: lucid-code-review
description: Review code with visual maps, plain-English explanations, and evidence-linked findings.
---

# Lucid Code Review

Understand AI-generated or unfamiliar code fast—without trusting explanations blindly.

```text
CODE CHANGE
    │
    ▼
🗺️ MAP IT          What changed?
    │
    ▼
🎬 WALK IT         What happens in an example?
    │
    ▼
⚠️ CHALLENGE IT    What can go wrong?
    │
    ▼
🔎 VERIFY IT       What does the code actually prove?
```

## When to Use

- A user asks to review code, a diff, a commit, a branch, or a pull request.
- The code is unfamiliar, AI-generated, verbose, or difficult to understand by syntax alone.
- The user wants simple explanations first and deeper detail on demand.
- The review needs clear findings for bugs, behavior changes, security, and maintainability.

## How to Run

1. Determine the review scope:
   - No arguments: review unstaged and staged changes, plus untracked files.
   - Commit hash: review that commit.
   - Branch name: compare the branch to the current branch.
   - Pull request URL or number: gather PR context and the PR diff.
2. Gather context before judging code:
   - Read the full diff and the complete modified files.
   - Read relevant callers, tests, configuration, types, and existing conventions.
   - Do not review pre-existing code that was not changed.
   - Use `read_file`, `search_files`, `terminal`, `delegate_task`, and available documentation to verify uncertain behavior.
3. Build a plain-English mental model before reporting findings.
4. Challenge the model with normal, boundary, failure, partial-success, concurrency, and invalid-input scenarios.
5. Report only conclusions supported by the code or clearly marked as uncertain.

## Quick Reference

```text
👁️  Overview     → 3-sentence summary
🗺️  Map          → responsibilities and data flow
🎬  Walkthrough  → concrete execution example
🧩  Logic        → branches and state changes
📖  Syntax       → explain unfamiliar constructs
🔎  Evidence     → exact lines, tests, or traces
⚡  Challenge    → realistic failure scenarios
```

## Default Output

```text
📌 THE CHANGE
   What:  __________________
   Why:   __________________
   User impact: __________________

🗺️ FLOW
   Input → Decision → Action → Result
              ↓
           Failure → ?

⚠️ FINDINGS
   🔴 High    ...
   🟡 Medium  ...
   🔵 Low     ...

✂️ SIMPLIFY
   Before: ...
   After: ...
   Tradeoff / uncertainty: ...

❓ UNKNOWN
   ...
```

Every finding should link to a relevant file and line or line range.

## Procedure

### 1. Map the change

Use a short summary:

- **What changed:** one sentence.
- **Why:** intended purpose, when established by requirements or context.
- **Where:** entry points, modified functions, and dependencies.
- **Impact:** observable behavior or side effects.

Draw a small flow when it improves clarity:

```text
Input
  → Validate
  → Decide
  → Action
  → Result
       └─ Failure / partial success
```

### 2. Walk through behavior

Choose one or two concrete scenarios. Include:

- Normal input.
- Empty, invalid, or boundary input.
- A failure or partial-success case.
- The state or side effect that changes.

For unfamiliar syntax, explain both meaning and caveat:

```text
Plain English: What this construct does in context.
Semantic detail: Exceptions, mutation, concurrency, or framework behavior.
Exact evidence: file and line range.
```

### 3. Challenge the implementation

Inspect for:

- Wrong conditions or off-by-one errors.
- Missing guards and unreachable branches.
- Null, empty, undefined, timeout, retry, and partial-failure cases.
- Race conditions and state inconsistencies.
- Security, authorization, injection, data exposure, and validation gaps.
- Swallowed errors or unexpected exceptions.
- Behavior changes that appear unintended.
- Obvious performance problems such as hot-path blocking work or N+1 access.
- Excessive nesting or changes inconsistent with established patterns.

Do not treat implausible edge cases as bugs. State the realistic input, state, or sequence required for the problem to occur.

### 4. Separate confidence levels

Use explicit labels:

```text
OBSERVED  Directly visible in code, tests, or runtime evidence.
INFERRED  A plausible interpretation needing confirmation.
UNKNOWN   Missing context or behavior that cannot be established.
VERIFIED  Supported by an executable test or trace, with limits stated.
```

Never convert an inference into a confirmed finding.

### 5. Report findings

A finding must contain:

1. Severity.
2. The exact scenario that triggers it.
3. What goes wrong.
4. Why the code causes it.
5. File and line reference.
6. A concrete fix or verification question.

Example:

```text
🔴 Medium — A timed-out charge may be retried without deduplication

Scenario: The payment provider charges the card, but the response times out.
Behavior: payments.js:42 starts the charge and payments.js:58 retries the request.
Risk: Without an idempotency key, a second request may create a second charge.
Check: Verify the provider contract and whether the existing request ID is reused.
```

Keep findings short and actionable. Separate bugs from optional simplification suggestions.

## Progressive Depth

Expand only the selected area:

```text
Overview     → short summary
Walkthrough  → concrete examples
Logic        → branches, state, assumptions
Syntax       → unfamiliar constructs with exact meaning
Evidence     → source, tests, traces, or documentation
Challenge    → realistic failure and counterexample scenarios
```

Do not produce every depth by default. The reader can ask:

- “Show the exact flow.”
- “What happens if this fails halfway?”
- “Explain unfamiliar syntax.”
- “Which requirement is missing?”
- “Challenge this conclusion.”
- “What evidence supports this finding?”
- “Give me the smallest counterexample.”

## Example

```text
📌 CHANGE
   Failed payments are now retried.

🗺️ FLOW
   Charge card
       │
       ├─ Success → Save order
       │
       └─ Timeout → Retry charge
                       │
                       └─ Could customer be charged twice?

❓ UNKNOWN
   Does the payment provider deduplicate retries?

🔎 CHECK
   Payment request: payments.js:42
   Retry logic:     payments.js:58
```

## Pitfalls

- Do not accept a plausible summary as proof.
- Do not rewrite pseudocode so it hides async, mutation, exceptions, or framework semantics.
- Do not report style preferences as bugs.
- Do not invent requirements outside the provided context.
- Do not claim a test proves behavior until the test’s intent and scope are clear.
- Do not change code unless the user asks.
- Do not include long prose when a table, block, or diagram is faster.

## Verification

A review is complete when the reader can state:

```text
NORMAL:       What happens for a normal input?
BOUNDARY:     What happens at limits or empty values?
FAILURE:      Which operation can fail, and what follows?
PARTIAL:      What if an earlier side effect succeeds but a later step fails?
STATE:        Which values or records change?
GUARANTEE:    What is proven by code or tests?
ASSUMPTION:   What is merely inferred?
```

Prefer executable tests or runtime traces for verified claims. If no verification is possible, label the result `UNKNOWN` rather than overstating certainty.

**Core principle:** 🗺️ **Simple map first** → 🔎 **evidence on demand**.
