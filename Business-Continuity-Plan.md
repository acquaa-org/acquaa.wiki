To minimize service interruption due to hardware failure, natural disaster or other catastrophes, Acquaa has implemented a disaster recovery program at its data centres. This program includes multiple components to minimize the risk of any single point of failure, including the following: 
- **Data replication and backup:** Acquaa application data is replicated to systems within a data centre and to the Disaster Recovery (DR) site which is in another region to mitigate issues in a location. 
- **Location Diversity**: Acquaa operates across geographically distributed set of data centres that are designed to maintain service continuity in the event of a disaster or other incident in a single region. High-speed connections between the data centres help support swift failover. Management of the data centres is also distributed across the United States and India to provide location-independent, round-the-clock coverage and system administration . 

In addition to the redundancy of data, and regionally disparate data centres, Acquaa also has a business continuity plan for its headquarters in Chantilly, VA. This plan accounts for major disasters, such as a seismic event or a public health crisis, and it assumes services may be unavailable for up to 30 days. This plan is designed to enable continued operations of our services for our customers.

# Recovery Time Objective & Recovery Point Objective
## RTO
| Component  | Outage | Notes |
| ------------- | ------------- | ------------- |
| Application/Services (Active-Active) | Minimal outage | We mandate that a certain number of servers must be active. If the count of active servers drops below a threshold, we automatically spin up new servers. |
| Databases  |  1-2 hours | The standby replica database is automatically promoted to become the new primary database. This process may take some time, depending on the size of the database and the replication lag. In case of data centre failure, this will take longer.  |
| Data Centre  | 4-6 hours | This is the time taken to switch to the DR data centre and spin up services and the database from the last replica snapshot. |

**Note:** The time stated here is from the point in time when recovery actions are initiated in the primary server until service is resumed in the alternate server.

**Recovery Time Objective** – Worst Case (Including DB restoration from backups): 8-12 hours.

## RPO
Data is mirrored to an alternate availability zone and the Disaster Recovery environment. In most failure cases there will be minimal (< 5mins) to no data loss.

In the unlikely scenario that data in the production environment is corrupted, this corruption may also be replicated to the Disaster Recovery environment.
In such worst case scenarios, it may be necessary to restore data from backup files which are taken every five minutes.

# Typical DR strategies
**Backup & Restore (RPO in hours, RTO in 24 hours or less):** Back up your data and applications in the DR. Region Restore this data when needed to recover from a disaster.

**Pilot Light (RPO in minutes, RTO in hours):** Keep a minimal version of an environment by always running the most critical core elements of your system in the DR. region At the time of performing the recovery, you can quickly provision a full-scale production environment that includes that critical core.

**Warm Standby (RPO in seconds, RTO in minutes):** Keep a reduced version of a fully functional environment always running in the DR region. Business critical systems are fully duplicated and are always on, but with a reduced fleet. When the time comes for recovery, the system scales quickly to process the production load.

**Active-Active (RPO is none or possibly seconds, RTO in seconds):** Your workload is deployed and actively serves traffic from multiple AWS regions. This strategy requires you to synchronize users and data between the regions you’re using. When recovery time comes, use services such as Amazon Route 53 or AWS Global Accelerator to route user traffic to the entire workload location.

# Acquaa Strategy
Based on the RTO/RPO requirements of Acquaa, we are going with Pilot Light strategy for disaster recovery. We will be running the replica of the primary database in a different availability zone in the us-east-2 region and another in the us-west-2 (DR) region. There can be a few minutes delay in the replication between the regions.

# Recovery Process
Our environments (QA/UAT/PROD) are templated using Terraform, so we can quickly spin up the infrastructure in any AWS region.
The DR region is us-west-2(Oregon) while the primary region is us-east-2(Ohio).
Broadly, the following steps will be taken to recover from a disaster in the primary region:

### Steps
- Spin up a new RDS instance in the DR region with a snapshot from the prod replica (also in the DR region).
- Set up replication in another availability zone in the DR region.
- Update service configs if required and spin up the ECS cluster.
- Switch the traffic to the DR region using Route 53, remap elasic IPs.

### DR Excercises
Acquaa plans to conduct regular testing of its Disaster Recovery Plan. For example, during such tests, a disaster in a geographic location or region is simulated by taking IT systems, business and operational processes in that location off-line, and allowing such systems and processes to transfer to fail-over locations designated by the Disaster Recovery Plan. During the course of the test, it is verified that business and operations functions can operate at the fail-over location, and hidden or unknown dependencies at the off-line location are identified and logged for later remediation.

**Note:** We will also be available to support customers' DR exercises, provided sufficient notice is given.

# Revisions
| Date | Author | Description | Version |
| ------------- | ------------- | ------------- | ------------- |
| Apr 17, 2024  | Rajiv Nair  | Draft for review  | 0.2  |
| Jul 14, 2023  | Varun Subramanian  | First Draft  | 0.1  |