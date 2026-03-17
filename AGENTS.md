# Django ORM to SQLAlchemy 2.0 Codex and Agent Guide

Use this repository when a task involves:

- rewriting Django data access into SQLAlchemy 2.0 style queries
- teaching teams how sessions change transaction thinking
- mapping relationship loading strategies and query composition
- planning an Alembic migration workflow after leaving Django migrations

## Preferred workflow

1. Identify the source habit, framework concept, or failure mode first.
2. Translate the mental model before jumping to code.
3. Use the local skill references instead of inventing mappings from memory.
4. Prefer native target-platform patterns over transliteration.
5. Add official links when the user wants citations or deeper study.

## Primary local references

- Skill entrypoint: `.github/skills/django-sqlalchemy-2-atlas/SKILL.md`
- Antigravity-style skill entrypoint: `.agent/skills/django-sqlalchemy-2-atlas/SKILL.md`
- Concept mappings: `.github/skills/django-sqlalchemy-2-atlas/references/concepts.md`
- Rewrite patterns: `.github/skills/django-sqlalchemy-2-atlas/references/patterns.md`
- Official links: `.github/skills/django-sqlalchemy-2-atlas/references/official-links.md`
- Human reference pack: `official-references.md`

## Output shape

- Start with the target-side equivalent in one sentence.
- Explain the mental shift in plain language.
- Show a concise mapping, pattern, or checklist.
- Call out 1-3 practical watchouts.
- Add official links only when useful.

## Guardrails

- Keep session scope explicit.
- Prefer SQLAlchemy 2.0 `select()` style over legacy query APIs.
- Choose loading strategies deliberately instead of depending on defaults.
- Treat migrations as first-class operational code, not an afterthought.

## Source preference

1. Official docs
2. Official organization repos
3. Local reference files in this repository
