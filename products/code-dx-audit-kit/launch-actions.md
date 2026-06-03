# Launch Actions & Playbooks

## First-Buyer Playbook: "The Zero-to-One Delivery"
1. **Target Validation**: Confirm the target URL is public or you have platform-authorized access.
2. **Minimal Intake**: Collect only the target URL and primary focus area.
3. **Evidence-First Audit**: For every finding, ensure there is a direct link or code snippet as evidence.
4. **Speedy Turnaround**: Aim for <12h for Express audits to build early trust.
5. **Concise Delivery**: Use the `audit-report-template.md` to keep it professional and scannable.

## Scale Playbook: "Turning One-Offs into a Product Line"
1. **Sanitize Everything**: Before using any past audit as a sample, strip all PII, real names, and non-public data.
2. **Extract Repeatable Checks**: If you find the same "Missing README section" in 5 audits, add it to the Tier 1 Snapshot checklist.
3. **Automate the Snapshot**: Use AI agents to run the checklist in `automated-snapshot-spec.md` to keep costs low.
4. **The $20 Upsell**: Always include a "Recommended Next Step" in a Snapshot delivery that points to the $20 Audit Express.
5. **Quality over Quantity**: As you scale, maintain the "Actionable Findings" rule. Don't fluff the report with filler.

## Operational Safety
- **Public-Safe Only**: Never store client secrets or private code on unencrypted or shared environments.
- **AI Disclosure**: Always include the AI-assisted disclosure in the report footer.
- **No Over-Promising**: Be clear that this is a *review*, not a *guarantee* of bug-free code.
