---
name: django-sqlalchemy-2-atlas
description: A migration atlas for backend engineers moving from Django ORM to SQLAlchemy 2.0 style. It covers models, querying, relationships, session lifecycle, eager loading, transactions, and migrations. Use when an agent needs a concise reference, migration guide, or side-by-side pattern library for this topic.
---

# Django ORM to SQLAlchemy 2.0

Use this skill to answer the practical question, "what is the target-platform way to do the thing I already know?"

## Quick Start

- Read `references/concepts.md` for conceptual mapping and mindset shifts.
- Read `references/patterns.md` for concrete rewrite or debugging patterns.
- Read `references/official-links.md` when official docs or source repos are needed.

## Workflow

1. Identify the source-side habit or failure mode.
2. Translate the mental model before changing code.
3. Prefer native target-platform patterns.
4. Show a small example or checklist instead of a giant transliteration.
5. Call out the main watchouts clearly.

## Output

- Start with the target-side equivalent in one sentence.
- Explain the mental shift in plain language.
- Show a concise mapping, snippet, or checklist.
- Mention 1-3 watchouts.
- Add official links only when useful.

## Guardrails

- Keep session scope explicit.
- Prefer SQLAlchemy 2.0 `select()` style over legacy query APIs.
- Choose loading strategies deliberately instead of depending on defaults.
- Treat migrations as first-class operational code, not an afterthought.

## Extended references

- Read `references/decision-guide.md` when the user needs a migration path or sequence.
- Read `references/worked-example.md` when a concrete example would help.
- Read `references/review-checklist.md` when reviewing an implementation or plan.
