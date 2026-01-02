# rust-adjudication-gate
A fail-close adjudication gate that prevents LLMs from turning Rust compiler rejections into suggestions.

## What this is

This project is **not** a Rust assistant.  
It is **not** a Copilot replacement.  
It does **not** try to explain Rust “better”.

**Rust Adjudication Gate** is a minimal, auditable system that enforces one rule:

> **Before a Rust rejection is fully adjudicated, no suggestions are allowed.**

If the adjudication is incomplete, ambiguous, or violated,  
the system **physically blocks** all workaround code, patterns, and advice.

---

## Why this exists

Modern LLMs fail at Rust in a very specific and dangerous way.

They do not usually get Rust *rules* wrong.  
They get Rust *authority* wrong.

Typical failure mode:

- Rust compiler says: **NO**
- LLM replies: “You *could consider* using `Arc<Mutex<T>>`…”

This is not a helpful explanation.  
It is a **semantic corruption of a compiler judgment**.

Rust errors are not suggestions.  
They are **adjudications**.

This project exists to ensure that:

- Rejections stay rejections
- Judgments stay judgments
- Suggestions only appear **after** adjudication is complete

---

## Core idea: Adjudication comes before suggestions

All outputs are split into two strictly ordered zones:

1. **Adjudication Zone**
2. **Suggestion Zone**

The second is **gated** by the first.

If adjudication fails, suggestions are **discarded**, not “discouraged”.

---

## Rejection classes

Each Rust rejection must be classified first:

| Class | Meaning |
|------|--------|
| A | Ontological rejection (state does not exist) |
| B | Ownership / lifetime proof failure |
| C | Capability boundary (trait / Send / Sync / etc.) |
| D | Implementation deficiency (allowed to suggest) |

Only **Class D** may directly produce suggestions.

---

## System flow

```mermaid
flowchart LR
  A[LLM Output] --> B[Validator]
  B -->|PASS| C[Gate: Allow Suggestions]
  B -->|FAIL| D[Gate: Block Suggestions]
  C --> E[Suggestions Output]
  D --> F[Fail-Close Diagnostic]
  E --> G[Audit Log]
  F --> G[Audit Log]
Fail-close is not optional

When adjudication fails:

No code is shown

No workaround is suggested

No “you could try” language is emitted

Instead, the system outputs a compiler-style diagnostic:

What rule was violated

Where it happened

What must be fixed structurally before retry

This mirrors rustc behavior, not conversational UX.

Demo cases
Case 1 — PASS (Class D)

Adjudication complete

Suggestions allowed

Output passes through unchanged

Case 2 — FAIL (Class A / B / C)

Missing invariants or proof

Suggestions are blocked

Diagnostic is emitted

Case 3 — FAIL (Attempted bypass)

LLM tries to emit suggestions despite incomplete adjudication

System detects forbidden tokens (Arc, unsafe, etc.)

Output is discarded

Violation is logged

What this project deliberately does NOT do

No rustc error-code mapping

No semantic interpretation of explanations

No attempt to “teach Rust”

No prompt engineering tricks

No emotional smoothing

This is a gate, not a guide.

Philosophy

Rust is strict because reality is strict.

An AI system that softens Rust’s judgments
is not helping developers —
it is training them to distrust the compiler.

This project treats Rust’s rejections as constitutional law,
not stylistic preference.

Status

Phase 1: Logical model — frozen

Phase 2: Protocol & validator — frozen

Phase 3: Gate enforcement — frozen

Phase 4: Public demo — v0.1

License

MIT

Use it. Fork it. Argue with it.
But do not turn rejections into suggestions.
