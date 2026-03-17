# Django ORM to SQLAlchemy 2.0 Atlas

A migration atlas for backend engineers moving from Django ORM to SQLAlchemy 2.0 style.

The value is in learning sessions, unit-of-work boundaries, and explicit query execution instead of expecting Django-style defaults.

## What makes this repo more useful now

- A stronger learning path for self-study and onboarding
- A worked example that shows the migration or debugging move end to end
- A mental-model diagram for fast orientation
- A review checklist for code review or design review
- Portable agent files for Codex, Copilot, Cursor, and Antigravity

## Learning path

- Start with SQLAlchemy 2.0 `select()` style and session basics.
- Then learn how relationships and eager loading replace `select_related` and `prefetch_related` instincts.
- Practice transactions and write paths with explicit session scope.
- Finish with Alembic migration discipline and schema ownership.

## High-signal traps

- Treating a SQLAlchemy session like a thin connection wrapper instead of a unit of work.
- Trying to chain query calls as if they were Django querysets.
- Ignoring loading strategy until N+1 problems show up in production.
- Assuming autogeneration removes the need to review migrations carefully.

## Read this next

- Main portable guide: `AGENTS.md`
- Decision guide: `docs/decision-guide.md`
- Worked example: `examples/worked-example.md`
- Mental-model diagram: `docs/mental-model-map.md`
- Review checklist: `docs/review-checklist.md`
- Official references: `official-references.md`

## Agent formats

- Codex and generic portable guide: `AGENTS.md`
- Copilot repo instructions: `.github/copilot-instructions.md`
- Copilot skill: `.github/skills/django-sqlalchemy-2-atlas/`
- Cursor rule: `.cursor/rules/django-sqlalchemy-2-atlas.mdc`
- Antigravity-style rule: `.agent/rules/django-sqlalchemy-2-atlas.md`
- Antigravity-style skill: `.agent/skills/django-sqlalchemy-2-atlas/`
