# Infrastructure as Code (IaC)

This section covers Infrastructure as Code concepts, tools, design patterns, and real-world failure modes commonly discussed in senior DevOps interviews.

---

## What is Infrastructure as Code (IaC), and why is it important?

Infrastructure as Code is the practice of managing and provisioning infrastructure through version-controlled, declarative definitions instead of manual processes.

IaC is important because it:

- Prevents configuration drift
- Enables peer review and auditability
- Makes environments reproducible
- Improves disaster recovery and rollback
- Reduces human error

If infrastructure is not defined in code, it cannot be reliably reviewed, tested, or reproduced.

---

## Terraform vs CloudFormation — when would you use each?

**Terraform**:
- Vendor-agnostic and multi-cloud
- Large provider ecosystem
- Strong module and reuse support

**CloudFormation**:
- AWS-native
- Deep integration with IAM and AWS services
- Strong governance and compliance features

The choice depends on organizational constraints, cloud strategy, and compliance requirements.

---

## How do you structure Terraform code for large teams?

For large teams, Terraform code should be structured using:

- Reusable, well-documented modules
- Separate state files per environment or component
- Remote state backends with locking enabled
- Clear ownership boundaries between teams

This structure minimizes blast radius and allows teams to work in parallel safely.

---

## How do you manage Terraform state safely?

Terraform state must be treated as critical infrastructure:

- Store state in a remote backend
- Enable state locking to prevent concurrent writes
- Restrict access using least privilege
- Avoid manual state edits whenever possible
- Back up state regularly

State corruption or loss can severely impact infrastructure stability.

---

## What are common Terraform failure modes?

Common Terraform failure modes include:

- State drift caused by manual changes outside Terraform
- Large, difficult-to-review plans
- Implicit or hidden dependencies between resources
- Provider or API inconsistencies
- Long-lived state files with excessive blast radius

Mitigation strategies include smaller changes, explicit dependencies, and mandatory plan reviews.

---

## How do you approach CloudFormation stack updates?

CloudFormation updates should be handled carefully:

- Use change sets to preview modifications
- Apply small, incremental updates
- Avoid destructive updates during peak traffic
- Use stack policies to protect critical resources

All risky updates should be tested in lower environments first.

---

## How do you integrate IaC with CI/CD pipelines?

A typical CI/CD integration includes:

- Syntax validation and linting
- Generating plans during CI runs
- Requiring human approval for production changes
- Applying only reviewed and approved plans

This ensures that what is reviewed in CI is exactly what is deployed.

---

## How do you handle secrets in Infrastructure as Code?

Secrets should never be hard-coded in IaC definitions.

Best practices include:

- Referencing secrets stored in secure secret managers
- Using dynamic credentials where possible
- Restricting access via IAM policies
- Auditing secret access

IaC should define **where** secrets come from, not **what** they are.

---

## When is Terraform not the right tool?

Terraform is not ideal for:

- High-frequency runtime configuration changes
- Procedural workflows or control loops
- Application-level orchestration logic

Terraform is best suited for managing desired state, not continuous operational behavior.

---

## How do you prevent configuration drift?

Drift is prevented by:

- Prohibiting manual changes in production
- Regularly reconciling state
- Using monitoring or drift-detection tooling
- Enforcing IaC usage through policy

Drift is an organizational problem as much as a technical one.

---

## What are common IaC anti-patterns?

Common Infrastructure as Code anti-patterns include:

- Monolithic state files
- Copy-pasted modules
- Environment-specific logic embedded in code
- Manual fixes applied outside IaC
- Lack of code review

These patterns increase risk and reduce confidence in infrastructure changes.

---

## Summary

Infrastructure as Code enables safe, repeatable infrastructure changes through automation and review.

At scale, successful IaC requires not just tools, but discipline, ownership, and strong review processes.

---
