---
name: "🐞 Bug Report"
about: Report a defect, unexpected behavior, or regression
title: "[Component]: [Short description of the issue]"
labels: ["bug"]
assignees: []
---

## 🧩 Context
Describe **where** and **when** the bug occurs.  
Include any relevant environment details (environment, branch, build, or user context).

| Field            | Value                        |
|------------------|------------------------------|
| Environment      | [Production / Staging / Dev] |
| Repository       | [e.g. backend-server]        |
| Version / Commit | [optional]                   |
| Date / Time      | [optional]                   |

---

## 🐛 Description
A clear and concise description of what the bug is.

> Example: The nightly sync from SimWeGo fails with a timeout after 30s.

---

## 🔄 Steps to Reproduce
List the minimal steps required to reproduce the issue.

1. Go to `...`
2. Execute `...`
3. Observe the behavior

---

## ⚙️ Expected Behavior
Describe what **should** have happened.

> Example: The worker should retry the sync three times and log a warning, not fail silently.

---

## 🚨 Actual Behavior
Describe what **actually** happens.

> Example: The job fails immediately and stops processing.

---

## 🧠 Additional Information
Add any logs, screenshots, error messages, or stack traces that may help diagnose the issue.

<details>
<summary>Logs / Stack Trace</summary>
Paste relevant logs or stack traces here.
</details>

---

## 🔗 Related Items
(Optional)
- Parent Epic or Feature: virage/product#000
- Related Issues:
- Related PRs:

---

## 🧾 Checklist
- [ ] Bug reproduced and confirmed
- [ ] Root cause identified
- [ ] Fix implemented and tested
- [ ] QA validated in staging
- [ ] Merged and deployed