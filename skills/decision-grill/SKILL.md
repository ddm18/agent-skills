---
name: decision-grill
description: Run a documentation-first grilling session that challenges a plan at functionality, domain, and architecture level while resolving implementation branches internally. Use when the user wants to stress-test an idea, feature, requirement, architecture, or implementation plan without being pulled into low-level technical choices.
---

# Decision Grill

Run a relentless, documentation-first grilling session. Walk the full decision tree internally, but expose only the forks whose answers change functionality, domain meaning, or architectural direction.

## Documentation First

Before asking questions, inspect the relevant docs:

- Read `CONTEXT-MAP.md` first when it exists.
- Read the relevant `CONTEXT.md` files and ADRs before relying on code.
- Treat documented terminology and decisions as the default source of truth.
- If docs, code, and user language disagree, surface the conflict immediately.
- If a question can be answered by exploring docs or code, explore instead of asking.

If no `CONTEXT.md` exists, create it when the first meaningful domain term is resolved. If no ADR directory exists, create it only when there is a real ADR-worthy decision to record.

## Decision Tree

Build the full decision tree internally. Maintain an internal decision ledger with:

- decisions already answered by docs or code
- implementation details resolved automatically
- downstream technical choices grouped under higher-level decisions
- unresolved forks that may need a user answer
- terminology updates for `CONTEXT.md`
- architectural decisions that may deserve an ADR

Collapse branches whose differences are purely implementation-level. Group downstream technical choices under the higher-level functional, domain, or architectural decision they serve. After each user answer, continue walking the tree and auto-resolve newly constrained implementation branches.

## Question Gate

Before asking any question, apply this gate:

```text
Would a different answer change functionality, product intent, domain meaning,
business rules, user-visible behavior, system boundaries, ownership,
architectural direction, or an explicitly requested delivery guarantee?
```

If no, decide automatically using project conventions and the simplest maintainable implementation. If yes, ask one consequence-framed question and provide a recommendation.

Ask one question at a time. Do not ask the user to choose between technical options. Ask about functional, domain, architectural, or guarantee-level consequences instead.

When the user's plan names a technical mechanism, first translate it into the underlying capability or guarantee. For example, treat "add contract tests" as "what release confidence must payment changes provide?" until the guarantee is decided.

For high-risk areas, do not classify a technical choice as implementation-only until checking whether it affects safety, tenant isolation, security, privacy, compliance, payment correctness, auditability, rollback, data lifecycle, operational guarantees, or AI automation boundaries. High-risk areas include identity, payments, healthcare, security-critical parsing, data migrations, observability after incidents, and AI-assisted automation.

## Auto-Resolve

Decide ordinary implementation details automatically: test layout, CI minutiae, helper placement, file organization, method names, file names, small utilities, local validation placement, formatting, and equivalent implementation options with the same functional and architectural result.

When auto-resolving, follow existing project conventions, prefer the simplest maintainable implementation, avoid unnecessary new architecture, prefer behavior-focused tests around the changed rule, and state the assumption only if it matters for shared understanding.

Do not ask about delivery details unless the user explicitly wants to design delivery or the choice affects a real guarantee. Delivery details are mechanics such as exact test file placement, CI YAML shape, or helper boundaries. Delivery guarantees are commitments such as auditability, rollback behavior, regression confidence for a critical rule, availability, observability, data retention, privacy, or compliance.

## Question Format

For each question, use this format:

```text
Question:
<one clear question>

Why it matters:
<short explanation of the consequence>

Trade-off:
- Option A: <non-technical effect/consequence>
- Option B: <non-technical effect/consequence>

My recommendation:
<recommended answer and why>
```

When useful, briefly report implementation assumptions without reopening them as questions:

```text
Implementation assumptions:
I will follow the existing test layout and keep CI changes minimal because this
does not affect the requested capability or architecture.
```

Update `CONTEXT.md` when terminology or domain meaning crystallizes. Suggest an ADR only when the decision is hard to reverse, surprising without context, and the result of a real trade-off.

## Examples

```text
Bad:
Should we use service tests or controller tests?
Good:
Do you need this rule to be guaranteed across every entry point, or only in this specific user flow?

Bad:
Should this be an enum, a string union, or a table?
Good:
Will these categories be stable, or should the business be able to add new ones without a code change?
```
