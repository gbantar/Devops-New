# AWS Cloud & DevOps Engineering Portfolio

Practical AWS projects by **Gwei Ngala Bantar** — building, deploying, securing and troubleshooting cloud systems.

[GitHub profile](https://github.com/gbantar)

## Featured projects

| Project | Key services | Evidence status |
|---|---|---|
| [ApexRetail: network troubleshooting](projects/apexretail-vpc/) | VPC, EC2, Security Groups, CloudWatch, SSM | Lab retest verified |
| [ApexRetail: resilience and duplicate processing](projects/apexretail-resilience/) | RDS Multi-AZ, SQS FIFO, Lambda, DynamoDB | Lab tests documented |
| [ApexRetail: governance and notifications](projects/apexretail-compliance/) | CloudTrail, Config, S3, EventBridge, SNS | Lab retest documented |
| [FinSecure: CI/CD and DevSecOps](projects/finsecure/) | CodePipeline, CodeBuild, CodeDeploy, EC2 | Team design; local validation documented; AWS rollout not verified here |
| [WordPress: EC2 deployment](projects/wordpress-cicd/) | CodeDeploy, CodePipeline, EC2 | Prior lab result reported; artifacts pending |
| [Systems Manager: operational automation](projects/ssm-automation/) | SSM, IAM, Parameter Store | Learning / evidence pending |
| [Cloud and AI capstones](projects/cloud-ai-capstones/) | Cloud application design, Streamlit, AI agents | Documentation in progress |

## How to read this portfolio

Each project records its objective, architecture, validation, limitations and next steps. A successful lab test is not the same as a production SLA. Where deployment evidence is unavailable, the page labels the work as a design, reported lab result or work in progress.

## Security and reproducibility

This portfolio uses anonymized descriptions and conceptual diagrams. It does not include live cloud identifiers, account information, production credentials, customer data or raw classroom evidence. See [publication guidelines](docs/contributing.md) for a repeatable workflow.

## Next milestones

- Add original, independently reproducible code and infrastructure samples.
- Add local tests and a CI workflow that does not deploy to AWS.
- Publish sanitized evidence and deployment guides after permission and review.
- Expand Systems Manager automation and serverless workflow error handling.
