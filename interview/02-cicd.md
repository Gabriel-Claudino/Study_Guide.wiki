# CI/CD – Tools & Practices

This section covers continuous integration and continuous delivery concepts, tools, and real-world practices commonly discussed in senior DevOps interviews.

---

## What CI/CD tools have you used, and how do you choose one?

Common CI/CD tools include:

- GitHub Actions
- GitLab CI
- Jenkins
- CircleCI
- Argo CD (for GitOps-based delivery)

Tool selection depends less on popularity and more on:

- Integration with source control
- Security and permission model
- Scalability and execution environment
- Operational and maintenance overhead

At a senior level, the best CI/CD tool is one that teams can operate reliably and securely at scale.

---

## Describe a typical CI/CD pipeline from commit to production

A typical CI/CD pipeline includes the following stages:

1. A code commit triggers the pipeline
2. Automated tests and static analysis are executed
3. Artifacts are built and versioned
4. Deployment is performed through automation
5. Monitoring and alerts validate deployment success

Every stage should be automated, reproducible, and provide fast feedback to developers.

---

## How do you prevent broken or unsafe code from reaching production?

Prevention relies on layered defenses:

- Mandatory code reviews
- Automated unit, integration, and regression tests
- Static analysis and linting
- Deployment gates or approvals
- Canary or staged rollouts

CI/CD pipelines are designed primarily to **reduce risk**, not just to increase deployment speed.

---

## How do you secure CI/CD pipelines?

CI/CD systems must be treated as production systems. Security measures include:

- Least-privilege access for pipelines and runners
- Using secret managers instead of hardcoded secrets
- Short-lived credentials and token rotation
- Artifact signing and verification
- Auditing and logging of pipeline actions

A compromised CI/CD pipeline can lead directly to a production breach.

---

## What is GitOps, and how does it relate to CI/CD?

GitOps is an operational model where Git is the single source of truth for system state.

Changes are made through pull requests, reviewed, and merged. Automated controllers continuously reconcile the running system with the declared state in Git.

GitOps improves:

- Auditability
- Rollback safety
- Deployment consistency
- Separation of duties

---

## How do you handle rollbacks in CI/CD pipelines?

Effective rollback strategies include:

- Immutable artifacts with versioned releases
- Automated rollback triggers based on health metrics
- Blue/green and canary deployment strategies
- Fast Git reverts in GitOps workflows

Rollback should be automated, fast, and low risk.

---

## What are common CI/CD anti-patterns?

Common CI/CD anti-patterns include:

- Manual steps in critical deployment paths
- Long-running, monolithic pipelines
- Embedding environment-specific logic in pipelines
- Lack of visibility into failures
- Pipelines that are difficult to reproduce locally

These patterns reduce confidence in the delivery process and increase operational risk.

---

## How do you design CI/CD pipelines for multiple environments?

Best practices include:

- Promoting the same artifact across environments
- Using environment-specific configuration, not builds
- Clear separation between build and deploy stages
- Environment-level approvals for production

This approach prevents environment drift and ensures consistency.

---

## How do you test infrastructure changes in CI/CD?

Infrastructure changes should be tested by:

- Validating syntax and formatting
- Generating and reviewing plans (Terraform, CloudFormation)
- Running policy checks
- Applying changes in lower environments first

What is reviewed in CI should be exactly what is applied in production.

---

## How do you measure CI/CD effectiveness?

Common indicators include:

- Deployment frequency
- Lead time for changes
- Change failure rate
- Mean time to recovery (MTTR)

These metrics reflect both delivery speed and system stability.

---

## Summary

CI/CD is not just about automation; it is about building trust in the delivery process.

Well-designed pipelines allow teams to deploy frequently, recover quickly, and operate systems safely at scale.

---
