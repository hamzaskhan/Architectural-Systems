# SQS Pipeline

```mermaid
flowchart LR
  Producer --> SQS[(SQS)]
  SQS --> Worker
  Worker --> Downstream
  Worker --> DLQ[(DLQ)]
```

Notes: at-least-once delivery; need idempotency.
