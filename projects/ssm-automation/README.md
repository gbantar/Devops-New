# Systems Manager: operational automation

**Status:** Learning track and evidence collection in progress.

Focus areas: SSM documents, Run Command, Automation, Parameter Store, IAM and Session Manager. The intended exercise is to replace manual instance configuration with a repeatable, least-privilege process.

```mermaid
flowchart LR
    O[Operator or scheduled action] --> A[SSM Automation or Run Command]
    A --> I[Managed EC2 instance]
    P[Parameter Store] --> A
    A --> C[Execution status and logs]
```

## Planned validation
Use a sandbox managed instance, verify its role and connectivity, run a harmless configuration check, record success and failure outputs without secret values, and document cleanup. Test that an unauthorized role cannot run the command. Include version-controlled original documents and example parameters only after validation.
