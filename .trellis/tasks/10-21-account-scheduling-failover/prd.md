# Improve account scheduling and failure avoidance

## Goal

Distribute inference requests predictably across eligible accounts and avoid repeatedly selecting an account after an upstream failure, while preserving routing restrictions and bounded replay behavior.

## Background and Evidence

- The user reports that many credentials are configured, yet requests appear to repeatedly use one problematic account without switching routes. The user approved creating this task and entering planning with "continue" on 2026-10-21.
- The exact failure in the user's deployment is not yet known: no deployment settings or failed-request audit record has been supplied. Findings below describe the repository's behavior rather than a confirmed live incident.
- Candidate ordering prioritizes zero-rate models and then the exact soonest credit-expiry timestamp. Round-robin selection includes only accounts whose expiry rank exactly matches the first account (`converter.py:943`, `converter.py:1086`, `converter.py:1135`). `tests/test_credits.py:377` explicitly expects all requests to select the earliest-expiring account.
- Session affinity is renewed on each eligible selection; it expires after 30 minutes of inactivity (`converter.py:417`, `converter.py:1077`, `converter.py:1140`).
- Same-request credential replay defaults to disabled: `failover_max=0` (`app/settings.py:104`, `converter.py:3750`). An explicit nonzero budget already enables bounded pre-response failover for both streaming and non-streaming requests (`converter.py:3754`, `converter.py:3801`).
- Authentication failures 401/403 cause credential-wide cooldown, and 429 causes account/model cooldown. Ordinary 502/503/504 responses and transport exceptions do not produce equivalent pool avoidance records (`converter.py:1219`, `converter.py:3408`, `converter.py:3416`).

## Requirements

### R1. Preserve eligibility and cost boundaries

Selection and replacement accounts must satisfy the request's region/product/account bindings, account-specific catalog and balance requirements, explicit enablement, model backoff, capability checks, and capacity limits. Keep the preference for eligible zero-rate models.

### R2. Make healthy-account distribution intentional

The user selected option A on 2026-10-21: retain zero-rate preference and rotate healthy eligible accounts on normal requests, including successive requests in the same conversation. Credit-expiry ranking and session affinity must no longer restrict rotation to a single account. This deliberately changes the existing expiry-first/session-affinity policy; reduced prefix-cache affinity and less strict consumption of expiring credits were disclosed with the choice.

### R3. Avoid repeating a failing route

For failures covered by the agreed avoidance policy, subsequent selections must be able to use another eligible account even when replay of the current request is disabled. Avoidance must expire or recover predictably; it must not permanently disable an account after a transient upstream fault. Keep authentication, quota, unsupported-model and transient failures distinguishable.

### R4. Keep failover bounded and preserve response integrity

Any same-request account switching must remain bounded, exclude already attempted accounts, preserve canonical request constraints and stop after downstream output begins. Preserve the original upstream failure when no replacement is eligible. Keep content-filter responses and deterministic request errors out of automatic failover. Changes to defaults and ambiguous replay cases require an explicit planning decision.

### R5. Validate behavior across supported protocols

Cover Chat Completions, Responses and Messages, including streaming and non-streaming requests. Verify that failures on one account do not unintentionally prevent healthy eligible alternatives from serving requests. Existing authentication/quota persistence, credential-generation protection and lease release behavior must remain correct.

## Acceptance Criteria

- [ ] AC1 / R1: Ineligible, disabled, cooling-down, already attempted or incompatible accounts are never selected as replacements.
- [ ] AC2 / R2: At equal eligibility and zero-rate preference, sequential requests rotate across healthy eligible accounts even when credit-expiry timestamps differ or requests belong to the same conversation. Paid accounts do not displace an eligible zero-rate candidate solely to balance request counts.
- [ ] AC3 / R3: A covered failure followed by a new request selects a healthy alternative; avoidance also works with `failover_max=0`.
- [ ] AC4 / R3: Temporary failure avoidance is bounded and recoverable, does not suppress unrelated models or identities, and does not clear authentication/quota restrictions.
- [ ] AC5 / R4: Enabled pre-response failover can recover using another eligible account within its budget; exhaustion returns the last attempted upstream failure without an extra replay.
- [ ] AC6 / R4: Partial responses, content-filter refusals and deterministic input errors do not cause account replay. No single failover sequence retries an already attempted credential.
- [ ] AC7 / R5: Focused regression tests pass for all three protocols and both response modes; existing routing, cooldown and resource-lifecycle checks remain green.

## Out of Scope

- Automatically borrowing accounts outside explicit bindings or outside their catalog/balance eligibility.
- Changing model-provider identity, login/refresh protocols, automated account rewards, or API response schemas.
- Live modification of an external deployment without deployment context or access.

## Open Decisions

1. Same-request automatic failover defaults and failure coverage: the user's original symptom includes failure without route switching. Recommend enabling up to two automatic account switches for authentication/quota rejections, service-unavailable responses and pre-send connection failures, while leaving potentially processed 502/504 failures and write/read timeouts out of default replay. A more aggressive policy can include upstream 502/504 responses but may duplicate processing or billing. This risk decision remains pending.

## Artifact Status

- Planning only. Product code is not changed.
- `research/routing-findings.md` records the source evidence and validation prerequisites.
- `design.md`, `implement.md` and curated sub-agent context will be completed after the user-owned decisions converge.
