# ORM mental model map

Use this map when teaching why sessions and explicit statements change how data access code is organized.

```mermaid
flowchart LR
  A["Django ORM habit"] --> B["Mapped models"]
  A --> C["select() statements"]
  A --> D["Session lifecycle"]
  A --> E["Loading strategies"]
  C --> F["Explicit execution"]
  D --> G["Transaction control"]
  E --> H["N+1 prevention"]
```
