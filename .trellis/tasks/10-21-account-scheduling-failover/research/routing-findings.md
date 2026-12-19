# Account Scheduling and Failure Avoidance Findings

## Confirmed request flow

1. `_route_chat` derives capability requirements from canonical input and asks `_cred_for` for a credential lease (`converter.py:2076`).
2. `_cred_for` derives the session key, applies the model-policy sticky scope, and delegates to `CredentialPool.headers_for` (`converter.py:2023`).
3. `CredentialPool.pick` filters eligibility, then zero-rate preference, capability and capacity constraints, then the exact credit-expiry rank. Session affinity and round-robin selection apply only inside the resulting top group (`converter.py:1086`, `converter.py:1110`).
4. `headers_for` refreshes/rechecks the selected identity and reserves account capacity using generation-scoped leases (`converter.py:1153`, `app/inference_resources.py:66`).
5. HTTP rejection is recorded through `_check_upstream_status` and `_note_cred_status`; transport errors are observed without an equivalent account/model avoidance state (`converter.py:2129`, `converter.py:3408`, `converter.py:3416`).
6. `_stream_plan` and `_routed_fetch` perform bounded pre-response rerouting only when `failover_max` is positive. Tried managers are excluded and failed leases are released before replacement (`converter.py:3754`, `converter.py:3801`).

## Why a large pool can still select one account

- `CredentialPool._expiry_rank` returns the exact expiry timestamp rather than an expiry bucket (`converter.py:943`).
- `_candidates` sorts eligible accounts by zero rate and that timestamp (`converter.py:1086`).
- `pick` only rotates candidates whose rank exactly equals the best rank (`converter.py:1135`). Distinct expiry timestamps can therefore reduce the round-robin group to one account even for different conversations.
- An eligible sticky session is returned before the round-robin counter advances (`converter.py:1140`). Active conversations can retain affinity indefinitely because each selection refreshes the last-use timestamp.
- `tests/test_credits.py:377` explicitly tests the earliest-expiry concentration. This is an intentional policy change to discuss, not an accidental counter failure.
- `tests/test_region_routing.py:354` explicitly checks repeated-payload account and conversation affinity.

## Why failures can select the same route again

- 401/403 call credential-wide cooldown; 429 records a per-account, per-upstream-model cooldown (`converter.py:1219`).
- Unsupported-model responses already have independent model/back-end blocking and should retain their existing scope.
- 502/503/504 have no equivalent `note_status` branch, and transport failures do not call this method. A following request can therefore reuse the affinity or earliest-expiry winner.
- Enabling existing failover changes the current request only. A separate pool-level avoidance mechanism is required to make future selections avoid a failing account even when replay is disabled.
- Connection errors may affect a shared endpoint. Avoidance must be bounded and should not claim that the credential itself is invalid.

## Existing replay contract

- Default budget: zero (`app/settings.py:104`, `.env.example:76`).
- Allowed upstream HTTP statuses with explicit budget: 401, 403, 429, 502, 503, 504 (`converter.py:3608`).
- ConnectError/ConnectTimeout can participate in pre-response failover; existing transport-level connection retry remains separate.
- WriteTimeout requires `retry_write_timeout`. Read timeouts, protocol errors, incomplete upstream responses and filter refusals are excluded (`converter.py:3626`).
- 502/504 and opted-in write-timeout replays can follow upstream processing; existing logging labels possible duplicate billing (`docs/advanced.zh-CN.md:295`).
- Never change these defaults merely by replacing a zero budget with a nonzero fallback expression.

## Reusable mechanisms and likely affected files

- `app/inference_resources.py`: existing account in-flight counters and idempotent credential lease release can support balanced selection; avoid introducing a second competing request counter.
- `converter.py`: scheduler, session affinity, generation-scoped error recording and shared stream/non-stream failover helpers.
- `app/credential_cooldowns.py`: existing persisted auth/quota state; decide whether transient avoidance belongs in separate runtime state rather than adding unneeded durable writes.
- `app/settings.py`, `.env.example`, `docs/advanced.md`, `docs/advanced.zh-CN.md`: update only for accepted public policy/default changes; preserve existing settings validation and hot application.
- Regression suites: `tests/test_credential_runtime.py`, `tests/test_credential_cooldowns.py`, `tests/test_credits.py`, `tests/test_region_routing.py`, `tests/test_stream_failover.py`, `tests/test_api_flow.py`, `tests/test_inference_resources.py`, `tests/test_request_context.py`.

## Local validation prerequisites

- System Python is 3.13.3. `httpx`, `pytest` and `python-dotenv` are not installed in this interpreter; `uv` is not on PATH.
- No application tests have been executed yet. Set up an isolated environment from the repository's pinned dependencies before implementation validation; avoid changing global packages.
- No live credential values, deployment settings or user prompt content have been inspected. Existing test fixtures use temporary synthetic credentials and `httpx.MockTransport`.
