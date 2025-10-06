# Technical Debt & Enhancement Log

## Purpose
This document tracks code that doesn't fully adhere to SOLID principles and design patterns. It's maintained by the solid-reviewer agent after each commit to help prioritize refactoring efforts.

## How to Use This Log
- **Review regularly** to plan refactoring sprints
- **Prioritize by severity** (Critical > High > Medium > Low)
- **Link to commits** that introduced or identified the debt
- **Mark as resolved** when refactored (move to Resolved section)

---

## Active Tech Debt

### Critical Severity
> Issues that significantly violate SOLID principles or will cause major problems if left unaddressed

<!-- solid-reviewer will add entries here -->

### High Severity
> Clear SOLID violations that should be addressed soon

<!-- solid-reviewer will add entries here -->

### Medium Severity
> Code that works but could be significantly improved with refactoring

<!-- solid-reviewer will add entries here -->

### Low Severity
> Minor improvements and optimizations

<!-- solid-reviewer will add entries here -->

---

## Resolved Tech Debt

### Recently Resolved (Last 30 Days)
> Moved here when refactored - helps track improvement velocity

<!-- solid-reviewer will move resolved entries here -->

---

## Template for New Entries

When adding new tech debt, use this format:

```markdown
#### [Issue Title] - [File:Line]
**Identified:** YYYY-MM-DD
**Commit:** [commit-hash]
**Violated Principle(s):** SRP | OCP | LSP | ISP | DIP
**Description:** Brief explanation of the violation
**Impact:** What problems this causes or will cause
**Suggested Fix:** High-level approach to resolve
**Effort Estimate:** Small | Medium | Large
```

---

## Statistics

**Last Updated:** <!-- solid-reviewer updates this -->
**Total Active Issues:** <!-- solid-reviewer updates count -->
- Critical: 0
- High: 0
- Medium: 0
- Low: 0

**Resolved This Month:** 0
