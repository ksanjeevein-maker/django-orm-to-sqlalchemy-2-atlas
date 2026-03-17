# Django ORM to SQLAlchemy 2.0 Atlas Decision Guide

Use this when you need to choose the next move instead of reading every reference front to back.

## When to use this guide

- Use it when the user is blocked by one of these traps: Treating a SQLAlchemy session like a thin connection wrapper instead of a unit of work., Trying to chain query calls as if they were Django querysets..
- Use it when you need to decide the order of migration work, not just the target syntax.
- Use it when you need a short review path before shipping or approving code.

## Recommended sequence

### Step 1: Orient

- Focus: Start with SQLAlchemy 2.0 `select()` style and session basics.
- Exit check: Is session scope explicit and short-lived enough?

### Step 2: Translate

- Focus: Then learn how relationships and eager loading replace `select_related` and `prefetch_related` instincts.
- Exit check: Are `select()` statements and result handling clear?

### Step 3: Implement

- Focus: Practice transactions and write paths with explicit session scope.
- Exit check: Did relationship loading strategy get chosen on purpose?

### Step 4: Harden

- Focus: Finish with Alembic migration discipline and schema ownership.
- Exit check: Are transaction boundaries visible in the code?

## If the user is stuck, choose this next move

- If they are porting line by line, redirect to the mental model in `docs/mental-model-map.md` and call out: Assuming autogeneration removes the need to review migrations carefully.
- If they need proof, show `examples/worked-example.md` and explain what changed structurally.
- If they are ready to merge or publish, run the checklist in `docs/review-checklist.md`.

## Escalate when

- The implementation still violates this review check: Would the migration plan be safe to review and run with Alembic?
- The chosen approach depends on preserving a source-side habit that keeps causing trouble: Treating a SQLAlchemy session like a thin connection wrapper instead of a unit of work.
