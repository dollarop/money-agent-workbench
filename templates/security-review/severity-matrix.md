# Severity Matrix

This document defines the severity levels used in this security review, based on the **Impact** (how much damage can be done) and **Likelihood** (how easy it is to exploit).

## Severity Levels

| Severity | Description |
|----------|-------------|
| **Critical** | Direct access to sensitive data, complete system compromise, or significant financial loss. Highly likely to be exploited. |
| **High** | Potential for significant data breach or service disruption. Requires some pre-conditions but is relatively easy to exploit. |
| **Medium** | Vulnerability that could lead to unauthorized access or data exposure under specific conditions. |
| **Low** | Minimal impact on security. Often involves minor data leaks or non-critical functionality. |
| **Informational** | Best practices, design improvements, or potential risks that do not have an immediate exploit path. |

## Impact vs. Likelihood Matrix

| Impact \ Likelihood | High | Medium | Low |
|---------------------|------|--------|-----|
| **High** | Critical | High | Medium |
| **Medium** | High | Medium | Low |
| **Low** | Medium | Low | Informational |

### Definitions

- **Impact:**
  - **High:** Complete compromise of confidentiality, integrity, or availability.
  - **Medium:** Partial compromise of confidentiality, integrity, or availability.
  - **Low:** Minimal or no impact on core functions.

- **Likelihood:**
  - **High:** Easily discoverable and exploitable by an automated tool or unskilled attacker.
  - **Medium:** Requires specific conditions, manual effort, or some level of internal knowledge.
  - **Low:** Requires very specific, unlikely conditions or a highly skilled attacker.
