# FastAPI Authentication

```mermaid
sequenceDiagram
  participant C as Client
  participant API as FastAPI
  participant Auth as Auth dependency
  participant DB as User store

  C->>API: Bearer access_jwt
  API->>Auth: extract principal
  Auth->>Auth: verify signature + exp
  Auth->>DB: load user / roles if needed
  Auth-->>API: Principal
  API-->>C: 200 or 401/403
```

Notes: clock skew, refresh revoke, trusting unverified claims.
