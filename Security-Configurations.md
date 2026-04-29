## Cloud Armor 

**Policy**: cis4355-waf-policy

| Action | Type | Match | Description | Priority |
| :--- | :--- | :--- | :--- | :--- |
| **Deny (403)** | WAF Rule | `request.path.matches('.*169.254.169.254.*') \|\| request.headers['host'].contains('169.254.169.254')` | SSRF mitigation; blocks access to the GCP metadata server. | 600 |
| **Deny (403)** | WAF Rule | `request.path.matches('/admin.*')` | Blocks unauthorized access to administrative endpoints. | 1,000 |
| **Throttle** | Rate Limiting | `true` (All Traffic) | Rate limits requests to prevent brute force and credential stuffing attempts. | 2,000 |
| **Allow** | IP Allowlist | `*` (All IP addresses) | Default rule; allowed traffic unless overridden by higher priority rules. | 2,147,483,647 |

## NGFW Firewall Rules

## Secret Manager