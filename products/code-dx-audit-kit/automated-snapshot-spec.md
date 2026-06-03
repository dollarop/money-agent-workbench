# Specification: Code/DX Snapshot (Tier 1)

**Price Target**: $3 - $5
**Turnaround**: Under 2 hours (Automated)

## Overview
The Code/DX Snapshot is a high-speed, automated assessment designed to give a developer immediate, actionable feedback on their project's "first impression" and basic hygiene.

## Input Requirements
- A public URL (GitHub, GitLab, Documentation site, or API Landing Page).

## Automated Checklist
1. **Repository Hygiene**:
   - Presence of README, LICENSE, and CONTRIBUTING files.
   - Basic CI/CD status (passing/failing badges).
   - Issue template presence.
2. **Documentation Quick-Scan**:
   - Link health (broken link check).
   - "Getting Started" clarity (first 3 steps).
   - Code snippet validity (syntax check).
3. **Static Analysis (Light)**:
   - Run standard linters for the primary language.
   - Check for common "low-hanging fruit" anti-patterns.

## Delivery Format
A concise Markdown summary (usually 1 page) delivered via the marketplace or platform.

### Sample Snapshot Structure
- **Overall Score**: (e.g., 7/10)
- **The "Quick Wins"**: Top 3 things to fix in under 15 minutes.
- **Missing Essentials**: List of standard files or docs that are absent.
- **API/Doc Health**: Brief note on accessibility and clarity.
- **Upsell**: Recommendation for the $20 Audit Express for deeper logic review.
