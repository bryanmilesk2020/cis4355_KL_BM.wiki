1. ## **VPC**

**What is it?** Virtual version of a physical network implemented on Google's infrastructure.

**Purpose in project:** Provides connectivity for VM instance and helps distribute traffic from the external load balancer to the 
backend.

2. ## **Cloud Load Balancing**

**What is it?** Distributes traffic between instances to prevent performance issues.

**Purpose in project:** Distributes traffic between the VM instance, the database instance, and the bucket.

3. ## **Cloud Armor**

**What is it?** Security policies that protect Google Cloud Deployments from web attacks.

**Purpose in project:** Used it to configure a security policy, cis4355-waf-policy, to defend against, to an extent, some OWASP top 10 attacks such as broken access control, SQL injections, and SSRFs.

4. ## **Compute Engine**

**What is it?** IaaS that offers self-managed VM instances.

**Purpose in project:** Used it to configure a VM instance that hosts backend code that handles some user requests.

5. ## **Cloud Storage**

**What is it?** Storage service that lets you store data as objects in containers called buckets.

**Purpose in project:** Set up a bucket, cis4355-frontend-assets, to store static data that doesn't involve any manipulation,
such as a CSS file and a PNG image of a UIW logo.

6. ## **Cloud SQL**

**What is it?** Service that offers relational databases in the clouds. Includes MySQL, PostgreSQL, and SQL Server database engines.

**Purpose in project:** In a typical web application, the database instance being set up with Cloud SQL would store any kind of information, but in our project it only has a table of recording verified connections to the database. The database instance is just there for the purpose of having a data-tier in our multi-tier web application, and as a component in trying to set up connectivity between the VM instance and database instance.

7. ## **Cloud IAM**

**What is it?** Service that lets you control who does what.

**Purpose in project:** This service was used to grant specific roles to the service account attached to the VM instance that gave it
the ability to interact with other components of the project. For example, the VM instance in the project was given the role of "Secret Manager Secret Accesor" to have access to Secret Manager to fetch the database identifier, password, and user at runtime. The VM instance was also given "Cloud SQL Client" to connect to the database instance, "Logs Writer" to write logs to Cloud Logging dashboard, "Storage Object Viewer" to view objects stored in the bucket, and "Compute Network Viewer" to read networking resources.

8. ## **Secret Manager**

**What is it?** Stores and encrypts sensitive information such as passwords or keys.

**Purpose in project:** Used it to store and encrypt the database identifier, password, and user, rather than hardcode it into the
backend code on the VM instance to harden the cloud environment.

9. ## **Cloud Logging**

**What is it?** Service that allows you to store, search, analyze, monitor, and alert on logging data and events from Google Cloud.

**Purpose in project:** Have an audit trail concerning user requests the VM instance is handling.

10. ## **CDN (unsuccessful)**

**What is it?** Caches external http(s) content close to users instead of requesting it from a remote server.

**Purpose in project:** Store commonly request pages. However, we weren't able to configure it on our project, because GCP requires you to have a global external load balancer, but we had a regional external load balancer.
