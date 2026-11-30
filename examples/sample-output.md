# Sample Outputs

Below are sanitized example outputs produced by the webhook response node (`Respond With Audit Log`) using synthetic `zzz_TEST_` and `.invalid` test data.

## Example 1: Triple Collision in Dry-Run Mode (`DRY_RUN=true`)

Inbound lead matches:
- **Tier 1**: Enterprise ABM domain (`abm-target-alpha.example.invalid`)
- **Tier 2**: Active SDR outbound sequence (`active_sdr_sequence: true`)
- **Tier 3**: Regional round-robin pool (`NORTH_AMERICA`)

```json
{
  "status": "ok",
  "decision_id": "ARB-WNH0Z3R0LTFN",
  "idempotency_key": "enp4X1RFU1RfbGVhZEBhYm0tdGFyZ2V0LWFscGhhLmV4YW1wbGUuaW52YWxpZHxhem10Z3RhbHBoYS5leGFtcGxlLmludmFsaWR8MjAyNi0xMS0zMFQxNTowMDowMHpkcnk",
  "dry_run": true,
  "action_taken": "DRY_RUN_SIMULATED_NO_WRITE",
  "winning_rule": "ENTERPRISE_ABM_ACCOUNT",
  "winning_owner_id": "ABM_OWNER_PLACEHOLDER_1",
  "slack_alert_text": "[Territory Arbitrator | ARB-WNH0Z3R0LTFN]\nMode: DRY_RUN (no CRM write) | Action: DRY_RUN_SIMULATED_NO_WRITE\nLead: zzz_TEST_lead@abm-target-alpha.example.invalid | Domain: abm-target-alpha.example.invalid | Region: NORTH_AMERICA\nWinner: ENTERPRISE_ABM_ACCOUNT (Tier 1) -> Owner: ABM_OWNER_PLACEHOLDER_1\nOverridden: ACTIVE_SDR_OUTBOUND_SEQUENCE (SDR_REP_OUTBOUND_01), REGIONAL_ROUND_ROBIN_POOL (RR_REP_NA_1)\nIdempotency Key: enp4X1RFU1RfbGVhZEBhYm0tdGFyZ2V0LWFscGhhLmV4YW1wbGUuaW52YWxpZHxhem10Z3RhbHBoYS5leGFtcGxlLmludmFsaWR8MjAyNi0xMS0zMFQxNTowMDowMHpkcnk",
  "audit_log": {
    "decision_id": "ARB-WNH0Z3R0LTFN",
    "idempotency_key": "enp4X1RFU1RfbGVhZEBhYm0tdGFyZ2V0LWFscGhhLmV4YW1wbGUuaW52YWxpZHxhem10Z3RhbHBoYS5leGFtcGxlLmludmFsaWR8MjAyNi0xMS0zMFQxNTowMDowMHpkcnk",
    "evaluated_at": "2026-11-30T15:00:01.200Z",
    "event_timestamp": "2026-11-30T15:00:00Z",
    "dry_run": true,
    "is_synthetic_test": true,
    "inbound_source": "demo_request_form",
    "lead": {
      "email": "zzz_TEST_lead@abm-target-alpha.example.invalid",
      "first_name": "zzz_TEST_Jordan",
      "last_name": "Taylor",
      "company_name": "zzz_TEST_Alpha Enterprise Corp",
      "domain": "abm-target-alpha.example.invalid",
      "region": "NORTH_AMERICA"
    },
    "lookup_status": {
      "contact_found": false,
      "contact_id": null,
      "contact_search_error": false,
      "company_found": false,
      "company_id": null,
      "company_search_error": false
    },
    "precedence_order": [
      "1_ENTERPRISE_ABM_ACCOUNT",
      "2_ACTIVE_SDR_OUTBOUND_SEQUENCE",
      "3_REGIONAL_ROUND_ROBIN_POOL"
    ],
    "competing_signals": [
      {
        "tier": 1,
        "rule": "ENTERPRISE_ABM_ACCOUNT",
        "candidate_owner_id": "ABM_OWNER_PLACEHOLDER_1",
        "domain": "abm-target-alpha.example.invalid",
        "crm_abm_flag": false,
        "config_abm_match": true
      },
      {
        "tier": 2,
        "rule": "ACTIVE_SDR_OUTBOUND_SEQUENCE",
        "candidate_owner_id": "SDR_REP_OUTBOUND_01",
        "sequence_id": "SEQ_OUTBOUND_Q4_ENTERPRISE"
      },
      {
        "tier": 3,
        "rule": "REGIONAL_ROUND_ROBIN_POOL",
        "candidate_owner_id": "RR_REP_NA_1",
        "region": "NORTH_AMERICA",
        "pool_size": 2
      }
    ],
    "winning_rule": "ENTERPRISE_ABM_ACCOUNT",
    "winning_tier": 1,
    "winning_owner_id": "ABM_OWNER_PLACEHOLDER_1",
    "overridden_rules": [
      {
        "rule": "ACTIVE_SDR_OUTBOUND_SEQUENCE",
        "tier": 2,
        "candidate_owner_id": "SDR_REP_OUTBOUND_01"
      },
      {
        "rule": "REGIONAL_ROUND_ROBIN_POOL",
        "tier": 3,
        "candidate_owner_id": "RR_REP_NA_1"
      }
    ],
    "previous_owner_id": null,
    "already_applied_same_key": false,
    "ownership_change_required": true,
    "action_taken": "DRY_RUN_SIMULATED_NO_WRITE",
    "hubspot_patch_status": "SKIPPED_DRY_RUN_OR_NOOP"
  }
}