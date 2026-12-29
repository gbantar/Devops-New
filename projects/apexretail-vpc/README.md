# ApexRetail: private application network troubleshooting

**Status:** Individual lab test verified in the project evidence, December 2026.

## Objective
Diagnose a failed HTTP connection from a source EC2 instance to a private application, fix only the necessary network rule and prove the result with application output and VPC Flow Logs.

## Architecture

```mermaid
flowchart LR
    S[Source EC2] -->|HTTP TCP 80| G[Application security group]
    G --> P[Private EC2 application]
    V[VPC Flow Logs] --> C[CloudWatch Logs]
    P -. network interface .-> V
    O[Operator] -->|Session Manager| S
```

## Implementation and findings

- Reused a VPC with public and private subnets and created flow logs for all traffic.
- Launched a private EC2 application without a public IPv4 address and with IMDSv2 required.
- From a source EC2 instance reached via Session Manager, attempted HTTP to the private tier. The target security group initially had no inbound rules.
- Located a TCP REJECT record for the failed flow; added a single inbound TCP port 80 rule referencing the source instance's security group, not a public CIDR.
- Repeated the same HTTP test and located matching ACCEPT records.

| Validation | Before | After |
|---|---|---|
| HTTP connection | Timed out | HTTP 200 OK |
| VPC Flow Logs | REJECT | ACCEPT |
| Application ingress | No inbound rule | Source security group only |

## Lessons
A flow log action provides network-level evidence, while an HTTP response verifies the application path. Confirm both after any change. Prefer security-group references and narrowly scoped rules.

## Limitations and next steps
This was a controlled personal AWS lab, not a production incident. Final storage encryption was not independently verified in the evidence. Add reproducible infrastructure, redacted screenshots and a cleanup checklist after review.
