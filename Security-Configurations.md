## Cloud Armor 

**Policy**: cis4355-waf-policy

| Action | Type | Match | Description | Priority |
| :--- | :--- | :--- | :--- | :--- |
| **Deny (403)** | WAF Rule | `request.path.matches('.*169.254.169.254.*') \|\| request.headers['host'].contains('169.254.169.254')` | SSRF mitigation; blocks access to the GCP metadata server. | 600 |
| **Deny (403)** | WAF Rule | `request.path.matches('/admin.*')` | Blocks unauthorized access to administrative endpoints. | 1,000 |
| **Throttle** | Rate Limiting | `true` (All Traffic) | Rate limits requests to prevent brute force and credential stuffing attempts. | 2,000 |
| **Allow** | IP Allowlist | `*` (All IP addresses) | Default rule; allowed traffic unless overridden by higher priority rules. | 2,147,483,647 |
| **Deny (403)** | IP Allowlist | evaluatePreconfiguredWaf('sqli-v422-canary') | combats SQL injection attacks | 700 |

## NGFW Firewall Rules

| Name | Type | Targets | Filters | Protocols / Ports | Action | Priority | Network | Logs |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **allow-backend-to-sql-egress** | Egress | `backend-server` | `10.10.1.3/32` | `tcp:3306` | Allow | 100 | `cis4355-project-vpc` | Off |
| **allow-backend-port-5000** | Ingress | `backend-server` | `0.0.0.0/0` | `tcp:5000` | Allow | 1000 | `cis4355-project-vpc` | Off |
| **allow-backend-to-sql** | Ingress | Apply to all | `10.0.2.0/24` | `tcp:3306` | Allow | 1000 | `cis4355-project-vpc` | Off |
| **allow-lb-to-flask** | Ingress | Apply to all | `130.211.0.0/22`, `35.191.0.0/16` | `tcp:5000` | Allow | 1000 | `cis4355-project-vpc` | Off |
| **allow-ssh-from-iap** | Ingress | Apply to all | `35.235.240.0/20` | `tcp:22` | Allow | 1000 | `cis4355-project-vpc` | Off |
| **cis4355-allow-internal-traffic** | Ingress | Apply to all | `10.0.1.0/24`, `10.0.2.0/24`, `10.0.3.0/24` | All | Allow | 1000 | `cis4355-project-vpc` | On |
| **cis4355-project-vpc-allow-custom** | Ingress | Apply to all | `10.0.1.0/24`, `10.0.2.0/24`, `10.0.3.0/24` | All | Allow | 65534 | `cis4355-project-vpc` | Off |
| **cis4355-project-vpc-allow-icmp** | Ingrenamess | Apply to all | `10.0.1.0/24` | `icmp` | Allow | 65534 | `cis4355-project-vpc` | Off |

## Secret Manager

* 'db-name': database identifier
* 'db-pass': password to database instance
* 'db-user': database user