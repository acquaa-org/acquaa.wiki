# Purpose

This policy establishes the requirements for data security for the application hosted on AWS, ensuring the confidentiality, integrity, and availability of sensitive data. This is a _WIP_ document and will be updated as required. This policy applies to all personnel, contractors, and third parties who have access to or handle sensitive data within the application.

# Definitions

- **Sensitive Data** might include information that could cause harm to individuals, the organization, or its reputation if disclosed, accessed, or modified without authorization.
- **Public Data** is information that may be freely disseminated.
- **Breach** is any unauthorized access, disclosure, or alteration of sensitive data.

# Data Security
AMPCUS will maintain administrative, physical, and technical safeguards for protection of the security, confidentiality, and integrity of the Customer Data in ACQUAA. The following data is defined as PII/sensitive data in ACQUAA:
Utility’s third party customer’s name, email, phone, alternate email id, home address, asset onsite contact name, asset onsite contact email id, asset onsite contact address, asset offsite contact name, asset offsite contact email id, asset offsite contact address.

Safeguards will include, but will not be limited to, measures for preventing access, use, modification, or disclosure of Customer Data by ACQUAA personnel except (a) to provide the Services and prevent or address service or technical problems, (b) as compelled by applicable law, or (c) as Customer expressly permits in writing. Customer acknowledges and agrees that it is commercially reasonable for AMPCUS to rely upon the security processes and measures utilized by AMPCUS’s cloud infrastructure providers.

## Access to Sensitive Data
All Access to sensitive data will be controlled and authorized. Any Job functions that require access to customer/cashpoint data should be clearly defined.

- Access rights to privileged customer data will be restricted to least privileges necessary to perform job responsibilities.
- Privileges will be assigned to individuals based on job classification and function (Role-Based Access Control).
- Access to sensitive customer information such as email, address and business data is restricted to employees that have a legitimate need to view such information.
- No other employees will have access to this confidential data unless they have a genuine business need.

## Tenant Isolation
Acquaa is a multi-tenant application where logical separation between tenants is enforced. This is achieved by tagging data with an `organization id`. This is enforced across the application. In terms of access control, tenants can only access their own data where the `organization id` is determined from their credentials.

## Maintenance, Updates, Upgrades
AMPCUS owns ACQUAA and is responsible for maintaining the ACQUAA infrastructure and ACQUAA database security. Ampcus will provide notification of modifications, updates and upgrades to DC Water before installation of these changes in production.

*"Update"* means any update, bug fix, patch, or correction of the Services or underlying ACQUAA software that Ampcus makes generally available to its customers of the same module, excluding Upgrades. Updates are automatic and available upon Customer’s next login to the Services following an Update at no additional cost to Customer.

*"Upgrade"* means any update of the Services or underlying ACQUAA software such as platform updates, and major product enhancements and/or new features that AMPCUS makes commercially available. AMPCUS shall have no obligation to provide Upgrades to customers and retains the right to offer Upgrades free of cost or on a per customer basis at additional cost.

AMPCUS shall have no liability for, or any obligations to, investments in, or modifications to Customer’s hardware, systems or other software which may be necessary to use or access the Services due to a modification, Update, or Upgrade of the Services.

## Systems and Software Development
Security is a key component of our design and development process. The teams at ACQUAA follow Agile software development methodologies and have adopted security review processes to work within our chosen frameworks. We mandate peer reviews for design, adherence to coding style guidelines, code reviews, automated compliance and security checks. This reduces incidents of security flaws, and defects in design and implementation. ACQUAA invests heavily in automated as well as manual testing for vulnerabilities and to ensure that the final product excels in all aspects of software quality.

### Source Control
- Source base access via Git (private repositories).
- All users are mandated to use multi-factor authentication.
- Sensitive information is stored in Github Secrets.
- Code Review via Github.
- Static code analysis via SonarQube/PMD/Checkstyle etc.
- Deployment via Github Actions.
- Services are 'shipped' in Docker containers and deployed onto ECS.

## Breach Notice
In the event of a data or security breach, as defined by applicable law, by anyone other than your employee, contractor, or agent, upon discovery of such breach, AMPCUS will initiate remedial actions and notify DC Water of the breach as required by and in compliance with applicable law. AMPCUS’s notification of, or response to, a data breach will not be construed as an acknowledgement by AMPCUS of any fault or liability with respect to the breach. In the event of a security breach, as defined by applicable law, by your Personnel, Authorized, or unauthorized user, contractor, or agent, you shall have responsibility to notify AMPCUS of the breach and inform AMPCUS of any steps you will take to remedy the breach if it impacts ACQUAA as soon as possible.

### Breach Notification
Despite best efforts, no method of transmission over the Internet and no method of electronic storage is perfectly secure. AMPCUS’ ACQUAA breach notification procedures are consistent with our obligations under applicable country, state and/or federal laws and regulations, as well as any industry rules and contractual commitments. 


# Security Safeguards Statement
This Security Safeguards statement applies to ACQUAA services offered by AMPCUS. We take our responsibility to implement security safeguards and controls seriously with regards to your data. We implement physical, technical, and administrative safeguards to prevent unauthorized access, maintain accuracy, integrity, security, and facilitate correct use of personal information. The following is a brief overview of controls we have in place to protect your data. Further detailed information on topics is available via the ACQUAA wiki website.

## Physical Security
ACQUAA data centers are on AWS which are geographically distributed and employ a variety of physical security measures. Information about the data center setup is available online. For e.g., at [AWS Data Centers](https://aws.amazon.com/compliance/data-center/data-centers/).

### Further References
- [PDF:Physical Security Checklist](https://github.com/acquaa-org/acquaa/blob/gh-pages/docs/AWS_Physical_Security.pdf)
- [Data Center Controls](https://aws.amazon.com/compliance/data-center/controls/)
- [Security](https://aws.amazon.com/security/)
- [Compliance](https://aws.amazon.com/compliance/)
- [PDF:Security and Compliance Overview](https://docs.aws.amazon.com/pdfs/whitepapers/latest/aws-overview/aws-overview.pdf#security-and-compliance)

## Data Storage
Data storage is shared between utility clients with data storage partition via organization. Hence a utility’s customer or administrator will only view data associated with their specific organization. Data storage will be accessible using access control mechanisms. 

## Compliance
ACQUAA is NIST 800.53 self-certified.

## Access Control
ACQUAA employs a number of authentication and authorization controls designed to protect against unauthorized access.

- Access to our technical resources is only permitted through secure connectivity.
- Authentication controls enforce password policies including password complexity, expiration, reuse restrictions and strength. We extensively make use of two-factor authentication such as certificates and one-time password generators. 
- User access policies and permissions are controlled via IAM policies. Access rights and levels are based on an employee’s job function and role, using concepts of least privilege. Additional privileges require authorization workflows. 
- Access to every ACQUAA system is logged and can be reviewed as needed.
- We grant access on a need-to-know basis and revoke access after employee termination.

## Security Policies
We maintain and regularly review and update our information security policies. Employees must acknowledge policies and undergo annual job specific security and privacy training.

## Personnel
Ampcus conducts background screening at the time of hire (to the extent permitted or facilitated by applicable laws and countries) and rescreening for key job roles for ACQUAA . We also distribute our relevant information security policies to all personnel. Only authorized employees with a reasonable need related to their job duties have access to personal information. Employees who violate our policies are subject to disciplinary action, legal action, and termination.

### Security Personnel
Ampcus has a dedicated Information Security Team responsible for security, compliance, education, and incident response for the ACQUAA product.

## Continuous Monitoring 
ACQUAA has continuous monitoring across the information system. In addition, ACQUAA has a 24x7x365 on-call rotation with alerting on deviations from our baselines. This includes but not limited to real-time alerts based on availability, performance, IDS/IPS, Next-Generation Endpoint Protection, and SIEM findings. ACQUAA also has near-real time alerting based on external security posture of our products.

## Security Scanning 
ACQUAA staff perform weekly internal and external automated scans against the infrastructure and SaaS applications. Annually AMPCUS performs ACQUAA penetration tests that includes full network, application, and code vulnerability assessment. 

## Vulnerability Management 
AMPCUS maintains ACQUAA dashboard to track vulnerabilities, patching activities, and to ensure remediation is performed within specified timeframes. Severity and remediation timeframes follow recommended CISA and NIST 800-53 guidelines.

## Infrastructure Security
ACQUAA security policies cover several threat prevention and infrastructure management procedures for malware prevention, monitoring, vulnerability management, network security, operating system security and incident management. Infrastructure management is automated via terraform (IaC).

### Access Control
- Access is restricted to authorized personnel only.
- Access is logged and can be reviewed as needed.
- Access is controlled via IAM policies and MFA is mandated.
- Multiple accounts to separate environments to limit impact of a breach.
- Access to production systems is restricted to a limited number of personnel.

### Encryption and Data Security
- `Client to API` calls are done over SSL/TLS1.2.
- Database backups and snapshots are encrypted at REST using AES-256 encryption.

### Application
  - Federated Authentication is implemented (Auth0).
  - Authorizations built on JWT.

### Log collection
  - Detailed log are collected (Cloudwatch).

### Resource Management 
- Keys managed using AWS Key Management Infrastructure.
- Certificate Management via AWS Certificate Manager.

## Information Security Incident Management 
AMPCUS maintains ACQUAA security incident response policies and procedures covering the initial response, investigation, customer notification (no less than required by applicable law or contract), public communication, and remediation. These policies are reviewed annually.

## Business Continuity and Disaster Recovery 
To minimize service interruption due to hardware failures, natural disasters or other catastrophes, ACQUAA has implemented a disaster recovery program at its data centers. This program includes multiple components to minimize the risk of any single point of failure. Please see [Acquaa BCP](https://github.com/acquaa-org/acquaa/wiki/Business-Continuity-Plan) for more details.

## Customer Responsibilities 
Keeping your data secure also requires that you maintain the security of your accounts by using sufficiently complex passwords. You should also ensure that you have sufficient security on your own systems and data, and be vigilant of targeted credential attacks (i.e. phishing).

# Revisions
| Date | Author | Description | Version |
| ------------- | ------------- | ------------- | ------------- |
| Apr 17, 2024  | Rajiv Nair  | Add more detail  | 0.3  |
| Apr 16, 2024  | Barbara Wilson  | Incorporate feedback from customer  | 0.2  |
| Mar 28, 2024  | Barbara Wilson  | First Draft  | 0.1  |