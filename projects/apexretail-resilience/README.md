# ApexRetail: database resilience and duplicate-order protection

**Status:** Multi-AZ failover and duplicate-message handling documented in lab evidence, December 2026.

## Architecture

```mermaid
flowchart TD
  subgraph Database continuity
  E[EC2 / TLS client] --> R[Stable RDS endpoint]
  R --> A[MySQL primary]
  A -. synchronous standby .-> B[MySQL standby in second AZ]
  end
  subgraph Asynchronous order processing
  Q[Encrypted SQS FIFO] --> L[Lambda order validator]
  L -->|Conditional put by order ID| D[DynamoDB]
  Q -->|Repeated failure| DLQ[Dead-letter queue]
  L --> C[CloudWatch logs]
  end
```

## Database failover
The team configured a private MySQL RDS instance across two availability zones, with ingress restricted to the EC2 security group. Five synthetic order rows were committed. After a requested failover, the database became available in the alternate zone and the same endpoint was used to reconnect over TLS.

| Check | Before | After |
|---|---:|---:|
| Committed sample orders | 5 | 5 |
| Synthetic order total | $1,063.73 | $1,063.73 |

The test did not measure outage duration or establish a general RPO/RTO guarantee.

## Duplicate processing
The lab used a FIFO queue, Lambda, and a DynamoDB partition key based on order ID. A conditional write rejects an already-recorded order ID, independently of the queue's deduplication window. Duplicate messages were submitted using different queue deduplication IDs to exercise this application-layer check.

- Two unique orders remained in DynamoDB after duplicate testing.
- An invalid negative-amount order generated validation failures and eventually reached the DLQ.
- No invalid order was written to the table.
- Logs showed processed and duplicate-skipped outcomes.

## Lessons and next steps
FIFO ordering alone is insufficient for durable idempotency. Keep the conditional write atomic, use least-privilege roles, monitor DLQ depth and document replay behavior. A future reproducible implementation should cover concurrent deliveries, retention windows, retries and deletion of sandbox resources.
