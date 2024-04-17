# Objective
Acquaa production is hosted in AWS us-east-2 region. In case of a failure (if one of the AWS services used by Acquaa in us-east-2 goes down), we need a way to minimize the downtime and switch the workload to another region.

# Recovery Time Objective & Recovery Point Objective
## RTO
| Component  | Outage | Notes |
| ------------- | ------------- | ------------- |
| Application/Services (Active-Active) | Minimal outage | We mandate that a certain number of servers must be active. If the count of active servers drops below a threshold, we automatically spin up new servers. |
| Databases  |  1-2 hours | The standby replica database is automatically promoted to become the new primary database. This process may take some time, depending on the size of the database and the replication lag. In case of data center failure, this will take longer.  |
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
Based on the RTO/RPO requirements of Acquaa, we are going with Pilot Light strategy for disaster recovery. We will be running the replica of databases in us-west-2 region. There can be a few minutes delay in the replication between the regions.

# Recovery Process
