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


### Firewall Rules