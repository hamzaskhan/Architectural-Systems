# Robot Control Loop

```mermaid
flowchart LR
  Sensors --> Estimator
  Estimator --> Planner
  Planner --> Controller
  Controller --> Actuators
  Actuators --> World
  World --> Sensors
```

Notes: acting on stale estimates; safety outside the planner.
