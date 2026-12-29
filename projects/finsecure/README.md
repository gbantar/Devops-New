# FinSecure: secure CI/CD for a simulated fintech API

**Status:** Team training project. Deployment package documents local validation; end-to-end AWS execution has not been independently verified for this portfolio.

## Objective
Design a release process for a small Flask API that accepts synthetic transaction amounts and references only. Prevent untested or unapproved changes from reaching the production-like training environment.

```mermaid
flowchart TD
    G[GitHub pull request and main] --> P[CodePipeline]
    P --> B[CodeBuild: tests and scans]
    B -->|Pass| S[CodeDeploy: staging EC2]
    B -->|Fail| X[Stop and fix]
    S --> H[Health check]
    H -->|Pass| M[Manual approval]
    H -->|Fail| R[Rollback]
    M --> D[CodeDeploy: production-like EC2]
    D --> CW[CloudWatch]
```

## Design choices
- Use immutable source revisions and a single approved build artifact.
- Validate with pytest, Bandit and dependency auditing before deployment.
- Stage first; use a service health check and manual approval before promotion.
- Scope deployment roles, separate configurations from code and monitor deployments with logs and alarms.

The deployment package records three local unit tests and local security/dependency scanning. It also describes an intentionally broken deployment scenario involving mismatched instance tags, service startup ordering and network access; the runbook proposes targeted corrections.

## Evidence and boundaries
This is a classroom simulation, not a payment processing system or a real production financial deployment. No customer or financial data is used. Team implementation files are not published here. Next: confirm individual contribution and permission, retrieve the approved original artifacts, rerun local tests and document actual AWS delivery and rollback evidence.
