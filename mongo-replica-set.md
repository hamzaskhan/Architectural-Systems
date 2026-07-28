# Mongo Replica Set

```mermaid
flowchart TB
  App --> Primary
  App -.-> Secondary1
  App -.-> Secondary2
  Primary -->|replicate| Secondary1
  Primary -->|replicate| Secondary2
```

Notes: read-your-writes, elections during deploys.
