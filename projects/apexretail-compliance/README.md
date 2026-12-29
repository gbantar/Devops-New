# ApexRetail: audit, compliance and automated notifications

**Status:** Team lab evidence documents successful notification retest, December 2026.

## Architecture

```mermaid
flowchart LR
    A[AWS API activity] --> T[CloudTrail]
    T --> S[Audit S3 bucket]
    R[AWS resources] --> C[AWS Config rules]
    C -->|Noncompliant event| E[EventBridge rule]
    E --> N[SNS notification]
```

## Implementation
- Configured multi-region CloudTrail management-event auditing and verified delivery of a compressed audit log to S3.
- Configured AWS Config recording and rules for required tags, IMDSv2, EBS encryption and RDS public access.
- Configured an SNS subscription and confirmed delivery with a manual test.
- Removed a required tag to create a controlled violation. The initial finding generated no email because the EventBridge rule was missing.
- Created a rule matching NON_COMPLIANT evaluation events, restored compliance, recreated the violation and verified the automated alert. Restored the required tag after testing.

## Result
The final retest linked a governance finding to a delivered notification. After the test, configuration recording was stopped and the EventBridge rule was disabled while audit records were retained.

## Lessons and limits
Verify each stage of event delivery, including the actual deployed rule and subscription state. The test demonstrates detection and notification, not automatic remediation or organization-wide compliance. Future work: build a minimal reproducible stack, define event fixtures, and test alert delivery and cost controls.
