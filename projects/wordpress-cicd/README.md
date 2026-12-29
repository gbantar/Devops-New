# WordPress: continuous deployment on EC2

**Status:** Prior hands-on lab result reported; independent artifacts pending.

## Objective
Practice AWS application delivery and troubleshoot a deployed web application's endpoint.

```mermaid
flowchart LR
    S[Source artifact] --> P[CodePipeline]
    P --> D[CodeDeploy]
    D --> E[EC2 web server]
    E --> V[HTTP endpoint verification]
```

A previous lab recorded a successful CodeDeploy deployment and HTTP 200 at the WordPress application path. The root path returned HTTP 403, illustrating why application-level validation should target the intended endpoint rather than assuming the server root is the application.

## Next steps
Recover the original deployment manifest, pipeline configuration and redacted verification logs. Document lifecycle hooks, permissions, rollback and cleanup. Do not expose public endpoints or database credentials in the portfolio. This page is a summary of earlier work, not a runnable deployment.
