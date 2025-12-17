# 10 — Real-World Tradeoffs & Incident Scenarios

This file focuses on real-world engineering judgment, tradeoffs, and incident handling scenarios commonly evaluated in senior DevOps interviews.

---

## Reliability vs Speed

### Q1. How do you balance speed versus stability?
**Answer:**  
By designing systems that support small, reversible changes:
- Incremental deployments
- Strong testing and automation
- Clear SLOs
- Fast rollback mechanisms

Speed without control increases incident frequency.

---

### Q2. When does automation become dangerous?
**Answer:**  
When it lacks:
- Guardrails
- Validation
- Observability
- Clear ownership
- Rollback mechanisms

Automation can amplify failures faster than humans.

---

## Incident Response

### Q3. A deployment increases error rates in production. What do you do first?
**Answer:**  
Stabilize first:
- Pause deployments
- Roll back or disable the change
- Reduce user impact

Root cause analysis comes after stability.

---

### Q4. How do you design systems for safe failure?
**Answer:**  
- Reduce blast radius
- Use timeouts and circuit breakers
- Limit retries
- Implement graceful degradation

Failure should be expected and controlled.

---

### Q5. How do you approach post-incident reviews?
**Answer:**  
- Blameless
- System-focused
- Action-oriented
- Clear follow-ups

The goal is learning and prevention.

---

## Engineering Judgment

### Q6. Build vs buy — how do you decide?
**Answer:**  
Consider:
- Core business value
- Long-term maintenance cost
- Operational risk
- Team expertise

Build only when it provides sustained advantage.

---

### Q7. Tell me about a time automation caused an incident.
**Answer:**  
A strong answer includes:
- Intent of the automation
- Faulty assumptions
- Impact and detection
- Changes made afterward

Interviewers value ownership and learning.

---

### Q8. How do you evaluate operational complexity?
**Answer:**  
Assess:
- Cognitive load
- Failure modes
- On-call impact
- Debuggability

Complexity is a hidden cost.

---

## Summary

Senior engineers are evaluated less on tools and more on judgment, tradeoffs, and how they respond under pressure.

---
