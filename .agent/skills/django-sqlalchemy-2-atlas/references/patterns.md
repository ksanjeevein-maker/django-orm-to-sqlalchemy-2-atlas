# Django ORM to SQLAlchemy 2.0 Patterns

## Simple filtered lookup

Django ORM:

```python
user = User.objects.get(email=email)
```

SQLAlchemy 2.0:

```python
stmt = select(User).where(User.email == email)
user = session.scalar(stmt)
```

## Ordered list query

Django ORM:

```python
posts = Post.objects.filter(published=True).order_by("-published_at")
```

SQLAlchemy 2.0:

```python
stmt = select(Post).where(Post.published.is_(True)).order_by(Post.published_at.desc())
posts = session.scalars(stmt).all()
```

## Transactional write

Django ORM:

```python
with transaction.atomic():
    order = Order.objects.create(...)
    audit = AuditLog.objects.create(...)
```

SQLAlchemy 2.0:

```python
with session.begin():
    session.add(Order(...))
    session.add(AuditLog(...))
```
