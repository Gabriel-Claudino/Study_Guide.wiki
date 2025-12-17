# 08 — Shell Scripting (Interview Bank)

This file covers shell scripting fundamentals, production-safe patterns, and real-world troubleshooting scenarios commonly asked in DevOps and Infrastructure interviews.

All content is provided in **Markdown Q&A format** and is ready to commit.

---

## Shell Fundamentals

### Q1. What makes a shell script production-ready?
**Answer:**  
A production-ready shell script includes:
- `set -euo pipefail` for strict error handling
- Explicit input validation
- Clear logging of actions and failures
- Signal handling using `trap`
- Idempotent behavior so it can be safely re-run

Shell scripts should fail fast and clearly.

---

### Q2. What does `set -euo pipefail` do?
**Answer:**  
- `-e`: exit immediately if a command fails  
- `-u`: treat unset variables as errors  
- `-o pipefail`: fail a pipeline if any command fails  

Together, they prevent silent failures.

---

### Q3. Why do shell scripts sometimes fail silently?
**Answer:**  
Common causes include:
- Missing `set -e`
- Pipelines without `pipefail`
- Ignored exit codes
- Commands running in subshells
- Errors redirected to `/dev/null`

Most shell bugs are error-handling bugs.

---

### Q4. What is the difference between `$@` and `$*`?
**Answer:**  
- `"$@"` preserves argument boundaries (almost always correct)  
- `"$*"` concatenates all arguments into a single string  

Using `"$@"` avoids subtle bugs.

---

## Process Control & Signals

### Q5. How do you handle signals in shell scripts?
**Answer:**  
Use `trap` to handle signals such as `INT`, `TERM`, and `EXIT`:
```bash
trap cleanup EXIT INT TERM
```
This ensures resources are cleaned up properly.

---

### Q6. How do you add timeouts to shell commands?
**Answer:**  
Use the `timeout` utility:
```bash
timeout 30s some_command
```
This prevents scripts from hanging indefinitely.

---

## Working with Files and Text

### Q7. How do you safely process files with unknown input?
**Answer:**  
- Quote variables
- Avoid `for file in $(ls ...)`
- Use `while read -r`
- Validate input paths
- Handle spaces and special characters correctly

---

### Q8. How do you parse logs in shell to find the top IPs hitting an endpoint?
**Answer:**  
```bash
grep "/login" access.log | awk '{print $1}' | sort | uniq -c | sort -nr | head
```
This tests familiarity with pipelines and text-processing tools.

---

### Q9. How do you search recursively for a string in files?
**Answer:**  
```bash
grep -R "pattern" /path
```

---

### Q10. How do you find large files on a system?
**Answer:**  
```bash
find / -type f -size +1G 2>/dev/null
```

---

## Parallelism & Remote Execution

### Q11. How do you run a command on hundreds of servers safely?
**Answer:**  
Safe execution requires:
- Bounded parallelism
- Timeouts per host
- Retries with limits
- Per-host logging
- Clear summary exit codes

Common tools include `xargs -P`, SSH loops, and GNU `parallel`.

---

### Q12. What is the danger of unbounded parallelism?
**Answer:**  
Unbounded parallelism can:
- Exhaust system resources
- Overload networks
- Amplify failures quickly

Always cap concurrency.

---

## Debugging Shell Scripts

### Q13. How do you debug a shell script?
**Answer:**  
- Enable tracing with `set -x`
- Print variables explicitly
- Isolate failing commands
- Run scripts with `bash -x script.sh`

---

### Q14. A shell script hangs indefinitely. How do you debug it?
**Answer:**  
- Identify blocking commands
- Add timeouts
- Inspect child processes
- Ensure proper signal handling
- Check for waiting on input or locks

---

## Real-World Incident Scenarios

### Q15. A production host reports 100% disk usage. How do you respond using shell tools?
**Answer:**  
```bash
df -h
df -i
du -xh / | sort -h | tail
```
Then safely clean up logs, temp files, or artifacts and implement prevention.

---

### Q16. A cron job silently stopped working. How do you troubleshoot?
**Answer:**  
- Check cron logs
- Verify environment variables
- Capture stdout/stderr
- Test commands manually
- Ensure paths are absolute

Cron failures often come from environment differences.

---

### Q17. How do you make shell scripts idempotent?
**Answer:**  
- Check state before acting
- Use lock files
- Avoid destructive operations
- Design scripts to be safely re-runnable

Idempotency reduces risk in automation.

---

## Best Practices & Anti-Patterns

### Q18. What are common shell scripting anti-patterns?
**Answer:**  
- Parsing `ls` output
- Unquoted variables
- Ignoring exit codes
- Hardcoded paths
- Lack of logging

These issues often cause production incidents.

---

### Q19. When should you avoid shell scripting?
**Answer:**  
Avoid shell when:
- Logic becomes complex
- Error handling is intricate
- You need strong typing or testing

In those cases, Python or Go is a better choice.

---

## Summary

Shell scripting is powerful but dangerous without discipline.

Senior engineers write shell scripts that are defensive, observable, and easy to reason about.

---
