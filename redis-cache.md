# Redis Cache

```mermaid
flowchart LR
  Client --> API
  API --> Redis[(Redis)]
  Redis -->|miss| Mongo[(Mongo)]
  Mongo --> Redis
  Writer --> Mongo
  Writer -->|invalidate| Redis
```

Notes: stale data when nobody owns invalidation.
