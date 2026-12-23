# Asha's three tools

Each JSON file here defines one request Asha can send to the mock claim system during a call. Paste them into Bolna, the platform she runs on. Start at [README.md](../README.md) for the overview.

| Tool | When she uses it | What she sends | What comes back |
| --- | --- | --- | --- |
| [verify_policy](verify_policy.json) | First, once she has both the policy number and date of birth | `policy_number`, `dob` | Whether the details match (`verified`), if the policy is active (`policy_status`), and any `open_claims` |
| [get_claim_status](get_claim_status.json) | After the check, when the caller asks about an existing claim | `claim_id` | The claim's `policy_number`, status, next step and missing documents. If the policy isn't the caller's, she shares nothing |
| [file_claim](file_claim.json) | After the check, on an active policy, when nobody is hurt and the caller has said a clear yes to the read-back | `policy_number`, `incident_date`, `damage_type`, `description` | `registered: true`, the new claim ID and the next step. The mock system saves nothing |

Dates are sent as YYYY-MM-DD. `damage_type` is one of collision, theft, flood, fire, glass or other. `pre_call_message` is the line she says while the caller waits.

**The key:** every file has `Bearer <CLASS_KEY>` in `api_token`. Replace `<CLASS_KEY>` with the class key, the access key in the domain pack (the assignment's guide to the mock claim system). Do this in Bolna, and never save the real key here.

Handing over to a person uses Bolna's own Transfer Call tool, so it has no file here. Its settings are in the [README](../README.md#how-to-rebuild-her-in-bolna).
