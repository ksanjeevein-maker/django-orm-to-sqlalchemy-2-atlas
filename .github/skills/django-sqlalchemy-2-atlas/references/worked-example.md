# Worked example: order listing with eager-loaded customer data

This example converts a common queryset pattern into SQLAlchemy 2.0 style with explicit statement construction and eager loading.

## Django ORM

```python
orders = (
    Order.objects.select_related("customer")
    .filter(status="paid")
    .order_by("-created_at")
)
```

## SQLAlchemy 2.0

```python
stmt = (
    select(Order)
    .options(joinedload(Order.customer))
    .where(Order.status == "paid")
    .order_by(Order.created_at.desc())
)
orders = session.scalars(stmt).all()
```

## What to notice

- The loading strategy is visible in the statement instead of hidden in framework magic.
- Result execution is explicit through the session.
- The query shape is easier to reason about during review.
