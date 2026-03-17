# Django ORM to SQLAlchemy 2.0 Atlas

A migration atlas for backend engineers moving from Django ORM to SQLAlchemy 2.0 style. It covers models, querying, relationships, session lifecycle, eager loading, transactions, and migrations.

The tricky part is not syntax. The tricky part is learning the unit-of-work model, explicit sessions, and query composition without assuming Django's defaults.

## Best use

- rewriting Django data access into SQLAlchemy 2.0 style queries
- teaching teams how sessions change transaction thinking
- mapping relationship loading strategies and query composition
- planning an Alembic migration workflow after leaving Django migrations

## Core topics

- models and metadata instead of `models.Model` inheritance expectations
- explicit sessions and unit-of-work lifecycle
- select-based query construction instead of queryset chains
- relationships, eager loading, and transaction boundaries
- Alembic migration flow and schema ownership

## Questions this pack should answer well

- What replaces a Django queryset chain in SQLAlchemy 2.0?
- How should I think about sessions compared to Django's request lifecycle?
- What is the SQLAlchemy equivalent of `select_related` or `prefetch_related`?
- How do migrations work when Django is gone and Alembic takes over?

## When not to use this pack

- full Django replacement strategy outside the ORM layer
- database administration or query planner internals
- raw SQL-only shops that do not want ORM patterns at all

## Agent formats

- Codex and generic portable guide: `AGENTS.md`
- Copilot repo instructions: `.github/copilot-instructions.md`
- Copilot skill: `.github/skills/django-sqlalchemy-2-atlas/`
- Cursor rule: `.cursor/rules/django-sqlalchemy-2-atlas.mdc`
- Antigravity-style rule: `.agent/rules/django-sqlalchemy-2-atlas.md`
- Antigravity-style skill: `.agent/skills/django-sqlalchemy-2-atlas/`

## Source policy

- Prefer official framework and library docs first.
- Prefer official GitHub org repos second.
- Re-check official docs when framework behavior may have changed.
