# 09 — Python for DevOps & AWS Integration

This file covers Python usage in infrastructure automation, AWS integration, and real-world DevOps scenarios commonly asked in senior interviews.

All content is written in **Markdown Q&A format** and is ready to commit.

---

## Python in DevOps

### Q1. Why is Python commonly used in DevOps?
**Answer:**  
Python is widely used because it is readable, expressive, and has a rich ecosystem of libraries.

It is especially well suited for:
- Infrastructure automation
- API interactions
- Orchestration logic
- Glue code between systems

Python enables maintainable automation that can be tested and evolved.

---

### Q2. What are best practices for writing production Python automation?
**Answer:**  
- Use virtual environments
- Apply linting and formatting
- Write unit tests
- Use structured logging
- Handle errors explicitly
- Make scripts idempotent

Production automation should be treated like application code.

---

## Python + AWS

### Q3. How do you integrate Python securely with AWS services?
**Answer:**  
Best practices include:
- IAM roles instead of long-lived access keys
- STS AssumeRole for cross-account access
- boto3 with explicit retries and timeouts
- IAM Roles for Service Accounts (IRSA) on EKS

Security and least privilege are critical.

---

### Q4. How do you handle AWS API throttling in Python?
**Answer:**  
- Exponential backoff with jitter
- Limiting concurrency
- Using botocore retry configuration
- Retrying only idempotent operations

Improper retries can amplify failures.

---

### Q5. How do you design a Python tool to inventory AWS resources?
**Answer:**  
A robust design includes:
- Account discovery via AssumeRole
- Region enumeration
- boto3 paginators
- Bounded concurrency
- Graceful handling of partial failures
- Structured output (JSON/CSV)

The tool must be safe to re-run.

---

### Q6. How do you implement secret rotation using Python?
**Answer:**  
Prefer native AWS Secrets Manager rotation.

If custom logic is required:
- Generate new secret
- Store as a new version
- Update consumers
- Validate correctness
- Promote or roll back

Secrets must never be logged.

---

### Q7. How do you build event-driven automation with Python on AWS?
**Answer:**  
A common pattern:
- EventBridge emits an event
- Lambda or container runs Python code
- Code performs remediation, enrichment, or notification

Handlers must be idempotent due to retries.

---

### Q8. How do you test Python infrastructure code?
**Answer:**  
- Unit tests with mocked boto3
- Linting and static analysis
- Dry-run modes
- Integration tests in isolated environments

Infrastructure code should meet the same quality bar as application code.

---

## Real-World Scenarios

### Q9. A Python automation script caused an outage. What do you do?
**Answer:**  
- Stop or disable the automation
- Restore system stability
- Identify faulty assumptions
- Add guardrails, validation, and rollback
- Write a blameless postmortem

Learning and prevention matter more than blame.

---

### Q10. When should you avoid Python for automation?
**Answer:**  
Avoid Python when:
- Startup latency matters (use Go)
- Runtime environment is extremely constrained
- Logic is trivial and shell is sufficient

Tool choice should match the problem.

---
