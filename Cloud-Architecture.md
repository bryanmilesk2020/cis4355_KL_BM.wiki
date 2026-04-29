## Architecture Diagram
<img width="813" height="382" alt="cloud_architecture_diagram drawio" src="https://github.com/user-attachments/assets/b6d80437-e284-4826-90d9-668f1de83591" />

## VPC Configuration
* **VPC network ULA internal IPv6 range**: disabled
* **Maximum Transmission Unit**: 1460
* **Subnet creation mode**: Custom subnets
* **Dynamic routing mode**: Regional
* **Best path selection mode**: Legacy
* **Tags**: none

### Subnets
**sn-public-frontend**
* region: us-south1
* primary IPv4 range: 10.0.1.0/24
* gateway: 10.0.1.1
* private google access: Off

**sn-private-backend**
* region: us-south1
* primary IPv4 range: 10.0.2.0/24
* gateway: 10.0.2.1
* private google access: On

**sn-private-db**
* region: us-south1
* primary IPv4 range: 10.0.3.0/24
* gateway: 10.0.3.1
* private google access: On

### VPC Peering for Cloud SQL
* name: servicenetworking-googleapis-com
* VPC network: cis4355-project-vpc
* Peered VPC network: servicenetworking
* custom routes: import & export custom routes

### Firewall Rules
**allow-backend-to-sql-egress**
* priority: 100
* type: egress
* target tags: backend-server
* destination filters: 10.10.1.3/32
* protocols & ports: tcp 3306

**allow-backend-port-5000**
* priority: 1000
* type: ingress
* target tags: backend-server
* source filters: 0.0.0.0/0
* protocols & ports: tcp 5000

**allow-backend-to-sql**
* priority: 1000
* type: ingress
* target tags: none
* source filters: 10.0.2.0/24
* protocols & ports: tcp 3306

**allow-lb-to-flask**
* priority: 1000
* type: ingress
* target tags: none
* source filters: 130.211.0.0/22 & 35.191.0.0/16
* protocols & ports: tcp 5000

**allow-ssh-from-iap**
* priority: 1000
* type: ingress
* target tags: none
* source filter: 35.235.240.0/20
* protocols & ports: tcp 22

**cis4355-allow-internal-traffic**
* priority: 1000
* type: ingress
* target tag: none
* source filters: 10.0.1.0/24, 10.0.2.0/24, 10.0.3.0/24
* protocols & ports: all

**cis4355-project-vpc-allow-custom**
* priority: 65534
* type: ingress
* target tag: none
* source filters: 10.0.1.0/24, 10.0.2.0/24, 10.0.3.0/24
* protocols & ports: all

**cis4355-project-vpc-allow-icmp**
* priority: 65534
* type: ingress
* target tags: none
* source filters: 10.0.1.0/24
* protocols & ports: icmp



