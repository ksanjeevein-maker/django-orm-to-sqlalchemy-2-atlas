# Django ORM to SQLAlchemy 2.0 Atlas Review Checklist

Use this checklist during code review, design review, or migration planning.

- Is session scope explicit and short-lived enough?
- Are `select()` statements and result handling clear?
- Did relationship loading strategy get chosen on purpose?
- Are transaction boundaries visible in the code?
- Would the migration plan be safe to review and run with Alembic?
