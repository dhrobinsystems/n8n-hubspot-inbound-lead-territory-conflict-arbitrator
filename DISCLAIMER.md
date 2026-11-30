```markdown
# Disclaimer & Liability Limitation

## Educational & Architectural Purpose

The code, n8n workflow definitions, configuration templates, and sample outputs in **`n8n-hubspot-inbound-lead-territory-conflict-arbitrator`** are provided for educational and architectural demonstration purposes. Use them at your own risk.

## No Liability

The author and **dhRobin Systems** assume no responsibility or liability for any direct, indirect, incidental, special, exemplary, or consequential damages—including revenue loss, lost business opportunities, misrouted leads, corrupted or overwritten CRM data, service interruptions, or reputational harm—arising out of or in connection with the use, misuse, modification, or deployment of this repository.

## CRM Data, Lead Routing & Alerting Risks

Revenue operations and CRM routing automations operate on live customer and prospect records and carry inherent risks:

- Misconfigured environment variables, ABM domain lists, sequence flags, or round-robin pools can assign leads to the wrong account executive, SDR, or territory queue.
- Incorrect HubSpot property names, missing scopes, or schema mismatches can fail CRM updates or overwrite existing ownership and tracking fields.
- Burst traffic, webhook loops, or aggressive retry settings can contribute to API rate-limit throttling or flood alerting channels such as Slack.
- Edge cases in payload normalization, company matching, or idempotency keys can cause duplicate handling or missed edge-case records if not thoroughly tested against your specific portal configuration.

Always keep `DRY_RUN=true` during initial setup, test with synthetic `zzz_TEST_` and `.invalid` records in a safe or staging environment, and verify write behavior before enabling live CRM mutations.

## User Responsibility & Compliance

You are solely responsible for:

1. Testing and validating the workflow in a non-production or staging environment prior to connecting it to live CRM data or production webhooks.
2. Complying with all applicable laws, regulations, and contractual obligations, including data-protection and privacy regulations (such as GDPR, CCPA, and CASL) and any workplace or sales-reporting rules applicable to your organization.
3. Respecting API rate limits, usage quotas, and terms of service for HubSpot, Slack, n8n, and any third-party services integrated with your deployment.

---

MIT © 2026 dhRobin Systems · Provided as-is.