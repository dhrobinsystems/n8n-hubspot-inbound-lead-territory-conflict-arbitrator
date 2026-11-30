# n8n HubSpot Inbound Lead Territory Conflict Arbitrator

An n8n workflow and operational reference kit that resolves routing collisions when an inbound lead belongs to a named Enterprise ABM account, an active SDR outbound sequence, and a regional round-robin pool simultaneously, applying deterministic precedence rules and structured audit logs.

## Contents

- [Why This Design](#why-this-design)
- [Architecture & Node Breakdown](#architecture--node-breakdown)
- [Prerequisites & Required Scopes / Credentials](#prerequisites--required-scopes--credentials)
- [Quick Start & Staged Go-Live Steps](#quick-start--staged-go-live-steps)
- [Configuration / Environment Variables & Parameters](#configuration--environment-variables--parameters)
- [Data / Payload / Field / Assertion Reference](#data--payload--field--assertion-reference)
- [Error Handling, Rate Limits & Edge Cases](#error-handling-rate-limits--edge-cases)
- [Troubleshooting](#troubleshooting)
- [Repository Layout](#repository-layout)
- [Author](#author)
- [Disclaimer & Liability Limitation](#disclaimer--liability-limitation)
- [License](#license)

## Why This Design

Inbound lead routing often breaks down when multiple revenue motions overlap on the same prospect or account. A high-intent form fill from a strategic target account can collide with an SDR outbound sequence or a regional round-robin queue, creating race conditions, duplicate CRM updates, or unexpected ownership flips.

| Design Dimension | Problem | Solution |
| --- | --- | --- |
| **Reliability** | Concurrent webhook events or transient HubSpot search errors can drop or misroute inbound leads. | Queries contact and company records in parallel and feeds a single deterministic arbitrator with node retries and `continueErrorOutput` paths. |
| **Idempotency** | Retried webhook deliveries or duplicate submissions can repeatedly mutate CRM properties and trigger downstream noise. | Computes a deterministic `idempotency_key` and checks `arbitration_last_idempotency_key` before writing ownership updates. |
| **Safety Gates** | Unvetted CRM writes can reassign live leads or pollute rep queues during testing. | Defaults to `DRY_RUN=true` and flags synthetic `zzz_TEST_` prefixes and `.invalid` domains. |
| **Observability** | Sales and RevOps teams need to know why a specific owner won and which competing rules were overridden. | Builds a structured `audit_log` with `decision_id`, winning tier/rule, overridden signals, previous/new owner, and action status. |
| **Schema & Data Integrity** | Mixed email casing, trailing slashes on domains, or missing regions can break lookups and pool selection. | Normalizes emails, domains, and regions up front and validates required lead identifiers before calling HubSpot. |
| **Failure Modes** | Missing CRM records, `429`/`5xx` responses, or unmapped regions can interrupt routing mid-flight. | Retries transient HTTP failures, guards live writes behind `matchedContact.id`, and falls back safely to default region/owner settings. |

## Architecture & Node Breakdown

![Workflow Overview](./assets/workflow-overview.png)

### ASCII Flow Diagram

```text
[Inbound Lead Webhook]
       |
       v
[Normalize Lead & Config]
       |
       +--> [HubSpot Search Contact] --+
       |                               +--> [Arbitrate Territory Precedence]
       +--> [HubSpot Search Company] --+              |
                                                      v
                                            [Is Live Write Required?]
                                             +-- true --> [HubSpot Patch Contact Owner] --> [Finalize Live Audit] --+
                                             +-- false ---------------------------------> [Finalize Dry-Run Audit] -+--> [Build Final Audit Report] --> [Respond With Audit Log]
```

### Mermaid Flow Diagram

```mermaid
flowchart LR
  A["Inbound Lead Webhook"] --> B["Normalize Lead and Config"]
  B --> C["HubSpot Search Contact"]
  B --> D["HubSpot Search Company"]
  C --> E["Arbitrate Territory Precedence"]
  D --> E
  E --> F{"Is Live Write Required"}
  F -- "Yes" --> G["HubSpot Patch Contact Owner"]
  F -- "No" --> H["Finalize Dry-Run or No-Op Audit"]
  G --> I["Finalize Live Write Audit"]
  H --> J["Build Final Audit Report"]
  I --> J
  J --> K["Respond With Audit Log"]
```

### Node & Stage Breakdown

1. **Inbound Lead Webhook (`n8n-nodes-base.webhook`)**: Receives `POST` events on `/webhook/inbound-lead-territory-arbitrator` and waits for the response node (`responseMode: "responseNode"`).
2. **Normalize Lead & Config (`n8n-nodes-base.code`)**: Extracts the payload, enforces `DRY_RUN=true` by default, normalizes `email`, `domain`, and `region`, validates that `email` or `domain` is present, parses `ABM_OWNER_MAP_JSON` and `ROUND_ROBIN_POOLS_JSON`, flags `zzz_TEST_` / `.invalid` test records, and generates `idempotency_key`.
3. **HubSpot Search Contact & HubSpot Search Company (`n8n-nodes-base.httpRequest`)**: Searches `/crm/v3/objects/contacts/search` by email and `/crm/v3/objects/companies/search` by domain in parallel using `YOUR_HUBSPOT_CREDENTIAL`, with retries enabled and `continueErrorOutput` configured.
4. **Arbitrate Territory Precedence (`n8n-nodes-base.code`)**: Evaluates competing signals in strict order:
   - **Tier 1 (`ENTERPRISE_ABM_ACCOUNT`)**: Triggered when the matched HubSpot company has `is_enterprise_abm=true` or non-empty `abm_tier`, or when `domain` is in `ABM_ACCOUNT_DOMAINS`.
   - **Tier 2 (`ACTIVE_SDR_OUTBOUND_SEQUENCE`)**: Triggered when the payload indicates an active SDR sequence or when the matched contact shows `hs_sequences_is_enrolled=true` or non-empty `hs_sequences_enrolled_ids`.
   - **Tier 3 (`REGIONAL_ROUND_ROBIN_POOL`)**: Always evaluated as the fallback pool for the resolved region, deterministically selecting a rep from `ROUND_ROBIN_POOLS_JSON[region]` via an `idempotency_key` hash.
   - Records `winning_rule`, `winning_tier`, `winning_owner_id`, `overridden_rules`, `previous_owner_id`, `already_applied_same_key`, and `ownership_change_required`.
5. **Is Live Write Required? (`n8n-nodes-base.if`)**: Allows live mutation only when `!dry_run && ownership_change_required && matchedContact.id` is true.
6. **HubSpot Patch Contact Owner (`n8n-nodes-base.httpRequest`)**: Sends `PATCH /crm/v3/objects/contacts/{contactId}` with `hubspot_owner_id` and `arbitration_last_*` audit properties when live writes are enabled.
7. **Finalize Live Write Audit & Finalize Dry-Run / No-Op Audit (`n8n-nodes-base.code`)**: Records `hubspot_patch_status` and updates `action_taken` (`LIVE_CRM_PATCH_APPLIED`, `LIVE_CRM_PATCH_FAILED`, `DRY_RUN_SIMULATED_NO_WRITE`, or `NOOP_ALREADY_ALIGNED`).
8. **Build Final Audit Report & Respond With Audit Log (`n8n-nodes-base.code`, `n8n-nodes-base.respondToWebhook`)**: Compiles the final JSON report and summary text (`slack_alert_text`) and returns HTTP `200`.

## Prerequisites & Required Scopes / Credentials

- **n8n Setup**: n8n instance supporting `executionOrder: "v1"` and HTTP Request node `typeVersion: 4.2`.
- **HubSpot Credential**: Private App / App Token credential in n8n using placeholder `YOUR_HUBSPOT_CREDENTIAL` (`YOUR_HUBSPOT_CREDENTIAL_ID`).
- **Required HubSpot Scopes**:
  - `crm.objects.contacts.read`
  - `crm.objects.contacts.write` (required only when `DRY_RUN=false`)
  - `crm.objects.companies.read`
- **Recommended HubSpot Properties**:
  - Contact: `arbitration_last_decision_id`, `arbitration_last_winning_rule`, `arbitration_last_idempotency_key`, `arbitration_last_evaluated_at`
  - Company (optional): `is_enterprise_abm`, `abm_tier`, `target_region`

## Quick Start & Staged Go-Live Steps

1. **Import & Wire Credentials**: Import `workflow.json` into n8n and attach `YOUR_HUBSPOT_CREDENTIAL` to the HubSpot search and patch nodes.
2. **Configure Safe Defaults**: Load environment variables from `.env.example` with `DRY_RUN=true`.
3. **Run a Dry-Run Collision Test**: Send a synthetic payload matching ABM, active SDR sequence, and regional round-robin:

```bash
curl -s -X POST "https://your-n8n-instance.example/webhook/inbound-lead-territory-arbitrator" \
  -H "Content-Type: application/json" \
  -d '{
    "email": "zzz_TEST_lead@abm-target-alpha.example.invalid",
    "first_name": "zzz_TEST_Jordan",
    "last_name": "Taylor",
    "company_name": "zzz_TEST_Alpha Enterprise Corp",
    "company_domain": "abm-target-alpha.example.invalid",
    "region": "NORTH_AMERICA",
    "source": "demo_request_form",
    "active_sdr_sequence": true,
    "sequence_id": "SEQ_OUTBOUND_Q4_ENTERPRISE",
    "sdr_owner_id": "SDR_REP_OUTBOUND_01",
    "event_timestamp": "2026-11-30T15:00:00Z",
    "dry_run": true
  }'
```

4. **Verify Dry-Run Output**: Confirm `dry_run` is `true`, `action_taken` is `"DRY_RUN_SIMULATED_NO_WRITE"`, `winning_rule` is `"ENTERPRISE_ABM_ACCOUNT"`, and `overridden_rules` contains lower-tier signals.
5. **Verify Replay Idempotency**: Re-send the same payload with the same `event_timestamp` and verify `idempotency_key` and `decision_id` remain identical.
6. **Staged Live Cutover**: Clean up `zzz_TEST_` records, set `DRY_RUN=false` in a staging/low-volume environment first, verify `LIVE_CRM_PATCH_APPLIED` and `hubspot_patch_status: "SUCCESS"`, and then roll out to remaining territories.

## Configuration / Environment Variables & Parameters

| Variable / Parameter | Type | Default | Behavior |
| --- | --- | --- | --- |
| `DRY_RUN` | boolean / string | `"true"` | Skips HubSpot `PATCH` calls when `"true"`; can also be passed via payload `dry_run`. |
| `DEFAULT_REGION` | string | `"NORTH_AMERICA"` | Fallback region when omitted on both payload and matched company. |
| `DEFAULT_FALLBACK_OWNER_ID` | string | `"FALLBACK_QUEUE_OWNER"` | Fallback owner/queue ID when no specific owner is resolved. |
| `ABM_ACCOUNT_DOMAINS` | string (CSV) | `"abm-target-alpha.example.invalid,abm-target-beta.example.invalid"` | Comma-separated ABM domains for Tier 1 matching. |
| `ABM_OWNER_MAP_JSON` | JSON string | `'{"abm-target-alpha.example.invalid":"ABM_OWNER_PLACEHOLDER_1","abm-target-beta.example.invalid":"ABM_OWNER_PLACEHOLDER_2"}'` | Maps ABM domains to owner IDs when company `hubspot_owner_id` is empty. |
| `ROUND_ROBIN_POOLS_JSON` | JSON string | `'{"NORTH_AMERICA":["RR_REP_NA_1","RR_REP_NA_2"],"EMEA":["RR_REP_EMEA_1","RR_REP_EMEA_2"],"APAC":["RR_REP_APAC_1"],"LATAM":["RR_REP_LATAM_1"]}'` | Maps region codes to owner ID arrays for Tier 3 fallback. |
| `HUBSPOT_MAX_RETRIES` | integer | `3` | Retry count setting in normalized config. |
| `HUBSPOT_RETRY_BASE_DELAY_MS` | integer | `500` | Base retry delay in ms in normalized config. |
| `ENABLE_SLACK_ALERTS` | boolean / string | `"false"` | Alert flag stored in normalized config. |
| `SLACK_CHANNEL_NAME` | string | `"YOUR_SLACK_CHANNEL_NAME"` | Placeholder alert channel name in normalized config. |

## Data / Payload / Field / Assertion Reference

### Sample Inbound Payload

```json
{
  "email": "zzz_TEST_prospect@abm-target-alpha.example.invalid",
  "first_name": "zzz_TEST_Alex",
  "last_name": "Rivera",
  "company_name": "zzz_TEST_Alpha Enterprise Corp",
  "company_domain": "abm-target-alpha.example.invalid",
  "region": "NORTH_AMERICA",
  "source": "inbound_webhook",
  "active_sdr_sequence": true,
  "sequence_id": "SEQ_OUTBOUND_01",
  "sdr_owner_id": "SDR_OWNER_PLACEHOLDER_1",
  "event_timestamp": "2026-11-30T15:00:00Z",
  "dry_run": true
}
```

### Precedence & Output Reference

- **Tier 1 (`ENTERPRISE_ABM_ACCOUNT`)**: Company `is_enterprise_abm=true` or non-empty `abm_tier`, or domain in `ABM_ACCOUNT_DOMAINS`. Resolves owner from company `hubspot_owner_id`, then `ABM_OWNER_MAP_JSON[domain]`, then `DEFAULT_FALLBACK_OWNER_ID`.
- **Tier 2 (`ACTIVE_SDR_OUTBOUND_SEQUENCE`)**: Payload sequence flag/status active, or contact `hs_sequences_is_enrolled=true` / non-empty `hs_sequences_enrolled_ids`. Resolves owner from payload `sdr_owner_id`/`sequence_owner_id`, then contact `hubspot_owner_id`, then `DEFAULT_FALLBACK_OWNER_ID`.
- **Tier 3 (`REGIONAL_ROUND_ROBIN_POOL`)**: Selects an owner from `ROUND_ROBIN_POOLS_JSON[region]` deterministically using `idempotency_key` (falling back to `NORTH_AMERICA` or `DEFAULT_FALLBACK_OWNER_ID`).
- **Key Audit Fields**: `decision_id` (`ARB-...`), `idempotency_key`, `winning_rule`, `winning_tier`, `winning_owner_id`, `overridden_rules`, `previous_owner_id`, `already_applied_same_key`, `ownership_change_required`, and `action_taken`.

## Error Handling, Rate Limits & Edge Cases

- **Missing Identifiers**: Throws `VALIDATION_ERROR` in `Normalize Lead & Config` when both `email` and `domain` are empty.
- **Invalid JSON Env Maps**: Throws `CONFIG_ERROR` in `Normalize Lead & Config` if `ABM_OWNER_MAP_JSON` or `ROUND_ROBIN_POOLS_JSON` fails `JSON.parse`.
- **Retries & Error Continuation**: HubSpot search and patch nodes enable retries (`maxTries: 3`, `waitBetweenTries: 1000` ms) and use `onError: "continueErrorOutput"` so errors surface in `audit_log` rather than dropping the webhook response.
- **No Matched Contact**: Sets `should_write_live` to `false` when no contact ID is found, preventing invalid `PATCH` requests.
- **Replayed Payloads**: Matching `arbitration_last_idempotency_key` marks `already_applied_same_key: true` and avoids duplicate owner updates.
- **Unmapped Regions**: Falls back safely to `ROUND_ROBIN_POOLS_JSON.NORTH_AMERICA` or `DEFAULT_FALLBACK_OWNER_ID`.

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| `CONFIG_ERROR` on start | Malformed JSON in `ABM_OWNER_MAP_JSON` or `ROUND_ROBIN_POOLS_JSON`. | Validate JSON syntax and quote escaping in environment variables. |
| `VALIDATION_ERROR` on webhook | Neither `email` nor `company_domain` was provided. | Pass at least one valid `email` or `company_domain` in the request body. |
| Expected ABM or sequence rule did not win | Domain mismatch, missing ABM flag/tier, or missing sequence flag/enrollment field. | Verify `lead.domain`, `ABM_ACCOUNT_DOMAINS`, and sequence fields on payload/contact. |
| `NOOP_ALREADY_ALIGNED` when `DRY_RUN=false` | Contact owner already matches `winning_owner_id` or `idempotency_key` was already applied. | Check `previous_owner_id`, `winning_owner_id`, and `already_applied_same_key` in `audit_log`. |
| `400` or `403` on HubSpot `PATCH` | Missing `crm.objects.contacts.write` scope or missing `arbitration_last_*` properties. | Grant the write scope and create the custom contact properties in HubSpot. |

## Repository Layout

```text
n8n-hubspot-inbound-lead-territory-conflict-arbitrator/
├── workflow.json
├── README.md
├── DISCLAIMER.md
├── LICENSE
├── CHANGELOG.md
├── .env.example
├── .gitignore
└── examples/
    └── sample-output.md
```

## Author

**DH Robin Systems**  
- Website: [https://dhrobinsystems.com](https://dhrobinsystems.com)  
- GitHub: [https://github.com/dhrobinsystems](https://github.com/dhrobinsystems)  
- LinkedIn: [https://linkedin.com/in/dhrobin](https://linkedin.com/in/dhrobin)  
- Portfolio: [https://behance.net/dhrobinsystems](https://behance.net/dhrobinsystems)  
- Contact: [robin@dhrobinsystems.com](mailto:robin@dhrobinsystems.com)

## ⚠️ Disclaimer & Liability Limitation

Use at your own risk. The code, workflows, and scripts provided in this repository (`n8n-hubspot-inbound-lead-territory-conflict-arbitrator`) are for educational and architectural demonstration purposes.

- **No Liability:** The author and dhRobin Systems assume no responsibility or liability for any direct, indirect, incidental, or consequential damages resulting from the use, misuse, or deployment of these scripts and workflows.
- **CRM Data, Lead Routing & Alerting Risks:** CRM automation carries inherent risks. Misconfigured filters, incorrect property mappings, bad API calls, or aggressive polling can produce wrong SLA alerts, reassign lead ownership to the wrong people, overwrite CRM data, exhaust API rate limits, flood Slack channels, or cause leads to be missed or mis-routed. Always verify write/mutation behavior and test safely before running against live records.
- **User Responsibility:** You are solely responsible for compliance with applicable laws, regulations, and contracts, including data-protection and privacy rules (such as GDPR, CCPA, and CASL), employment and workplace-monitoring rules that may apply to rep-level performance reporting, API rate limits, and the terms of service of HubSpot, Slack, n8n, and any other provider you connect. You are also solely responsible for proper testing in a safe/staging environment before connecting any scripts to production environments, live CRM data, or live notification channels.

Full text: [DISCLAIMER.md](DISCLAIMER.md) · Licensed under the MIT License.

## License

MIT © 2026 dhRobin Systems · Provided as-is, see the disclaimer.
