# NestJS Modules

```mermaid
flowchart TB
  AuthModule --> UsersModule
  UsersModule --> DatabaseModule
  OrdersModule --> UsersModule
  OrdersModule --> EventsModule
```

Notes: circular imports; auth logic leaking into features.
