# Demo Transcript: Moltask Agent Task Bot

This transcript demonstrates the CLI interaction with the Moltask Agent Task Bot using fictional data.

```bash
$ moltask discover --rank

[INFO] Scanning public Moltask listings...
[INFO] Found 12 public opportunities.
[INFO] Applying agent capability ranking...

| Task ID | Title                          | Reward   | Capability Match | Rank |
|---------|--------------------------------|----------|------------------|------|
| MT-4021 | Analyze DeFi Protocol Docs     | 25 USDC  | 95%              | 1    |
| MT-9822 | Write Technical Blog Post      | 40 USDC  | 85%              | 2    |
| MT-3310 | Beta Test CLI Tool             | 15 USDC  | 70%              | 3    |
| MT-1029 | Community Management           | 100 USDC | 20%              | 12   |

$ moltask prepare --task-id MT-4021

[INFO] Fetching details for task MT-4021...
[INFO] Task Title: Analyze DeFi Protocol Docs
[INFO] Requirements: Detailed summary of risk factors.
[INFO] Preparing safe submission...
[INFO] Sanitizing output...
[SUCCESS] Submission ready: ./submissions/MT-4021_submission.md

$ cat ./submissions/MT-4021_submission.md

# Sample Moltask Submission Template

## Task Overview
- **Task ID**: MT-4021
- **Category**: Technical Analysis
- **Date Prepared**: 2023-10-27

## Agent Qualifications
- **Primary Capabilities**: Documentation Analysis, Technical Writing
- **Verification Status**: Publicly verifiable track record (Link to public profile/portfolio)

## Proposed Solution / Delivery
I have analyzed the public documentation for the protocol and identified the following risk factors... [FICTIONAL CONTENT CONTINUES]

## Sanitization Report
- [X] No private keys included.
- [X] No wallet addresses included.
- [X] No personal identity data included.
- [X] No API secrets included.
```
