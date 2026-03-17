# Django ORM to SQLAlchemy 2.0 Concepts

## Models and metadata

- Django habit: define a model class and let the framework own the surrounding metadata story.
- SQLAlchemy equivalent: define mapped classes and explicit metadata through a declarative base.
- Mental shift: the ORM layer is a toolkit, not an all-in-one framework contract.
- Watchouts:
  - Naming, metadata ownership, and migration flow are more explicit.
  - Keep domain rules separate from persistence details when possible.

## Query construction

- Django habit: chain queryset methods and evaluate lazily.
- SQLAlchemy equivalent: build `select()` statements and execute them through a session.
- Mental shift: query objects and result execution are distinct steps.
- Watchouts:
  - Do not assume queryset-like mutation semantics.
  - `scalars()` and `execute()` return different shapes.

## Session lifecycle

- Django habit: treat the ORM as request-scoped infrastructure the framework mostly hides.
- SQLAlchemy equivalent: create, manage, and close sessions deliberately.
- Mental shift: sessions represent a unit of work and identity map, not just a connection.
- Watchouts:
  - Holding sessions too long can create stale identity state.
  - Session scope and transaction scope are related but not identical.
