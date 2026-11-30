# Changelog

All notable changes to **`n8n-hubspot-inbound-lead-territory-conflict-arbitrator`** are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-11-30

### Added
- Importable n8n workflow (`workflow.json`) implementing inbound webhook intake, lead/domain/region normalization, and deterministic conflict arbitration across Enterprise ABM accounts (Tier 1), active SDR outbound sequences (Tier 2), and regional round-robin pools (Tier 3).
- Idempotency key generation (`idempotency_key` and `decision_id`) and replay detection to prevent redundant CRM owner updates.
- Safe-by-default `DRY_RUN=true` execution gate and `zzz_TEST_` / `.invalid` synthetic test detection.
- Parallel HubSpot contact and company search nodes and live contact owner `PATCH` node with retry configuration, `continueErrorOutput` handling, and structured audit log reporting.
- Full engineering documentation (`README.md`), liability notice (`DISCLAIMER.md`), MIT `LICENSE`, environment template (`.env.example`), `.gitignore`, and sanitized example outputs (`examples/sample-output.md`).