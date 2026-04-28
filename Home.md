Welcome to the cis4355_KL_BM wiki!

### Project Overview
**Statement:** This project is a cloud-hosted, multi-tier web application. It includes a public-facing load balancer protected by a Cloud Armor Policy that addresses some patterns associated with a few OWASP top 10 web attacks such as Broken Access Control, SQL injections, & Server-Side Forgery Requests. The VPC hosts a VM instance (application tier) and SQL database instance (data tier), both in private subnets, as well as a bucket (static tier). Added security features such as VPC firewall rules and Secret Manager secrets, have been implemented as a measure to harden the cloud environment.

### Architecture Diagram
<img width="813" height="382" alt="cloud_architecture_diagram drawio" src="https://github.com/user-attachments/assets/1625def4-d7f1-449e-a1ef-4a85d078d6de" />


### Wiki Table of Contents

[[Cloud Architecture]]

[[GCP Services]]

[[Security Configurations]]

[[Deployment Guide]]

[[Final Report]]

### GCP Services Used

1. Compute Engine
2. Cloud Armor
3. VPC
4. Cloud Load Balancing
5. Cloud Storage 
6. Cloud SQL 
7. Cloud IAM
8. Secret Manager
9. Cloud Logging
10. CDN (unsuccessful)


