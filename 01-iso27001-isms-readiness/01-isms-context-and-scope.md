# ISMS Context and Scope Statement — SettleEase Technologies Pvt. Ltd.

## Document Control
| Field | Details |
| :--- | :--- |
| **Document ID** | SE-ISMS-001 |
| **Version** | 1.0 |
| **Status** | Draft — Pending Management Approval |
| **Owner** | Junior GRC Analyst |
| **Approver** | Chief Technology Officer (CTO) |
| **Effective Date** | 2026-12-06 |
| **Review Frequency** | Annual (or upon major business/infrastructure change) |

---

## 1. Company Overview
SettleEase Technologies Pvt. Ltd. is a 110-employee B2B FinTech SaaS startup providing an automated invoice processing and corporate expense analytics platform (Web App + API). The company operates on a hybrid model—one small corporate office in Pune, India, plus remote engineering and sales teams across India—with 100% of its production infrastructure hosted on AWS (`ap-south-1`, Mumbai) and zero on-premises data centers.

---

## 2. Context of the Organization (Clause 4.1)

### 2.1 Internal Issues
| ID | Internal Issue | Impact on ISMS |
| :--- | :--- | :--- |
| **INT-01** | Hybrid workforce (110 staff across 1 Pune office and remote homes) | Increases risk of laptop theft/loss and unsecured home Wi-Fi usage. |
| **INT-02** | Fast SaaS feature releases to win banking clients | Raises risk of cloud misconfiguration or unreviewed code reaching production. |
| **INT-03** | Lean IT team manually managing user accounts across multiple SaaS tools (AWS,Slack,CRM,HR software) | Increases the risk of ex-employees keeping active accounts after leaving or employees accumulating excessive permissions. |

### 2.2 External Issues
| ID | External Issue | Impact on ISMS |
| :--- | :--- | :--- |
| **EXT-01** | Two enterprise banking clients require ISO 27001:2022 within 6 months | Business revenue directly depends on passing a credible certification audit. |
| **EXT-02** | CERT-In Directions (mandatory 6-hour incident reporting & 180-day log retention) | Missing reporting timelines or logs creates legal and regulatory penalties. |
| **EXT-03** | Compliance obligations under India's Digital Personal Data Protection (DPDP) Act for handling employee and client user personal data. | Failing to safeguard personal data or prevent breaches exposes SettleEase to heavy statutory penalties and client churn. |

### 2.3 Climate Change Assessment (ISO/IEC 27001:2022/Amd 1:2024)
* **Relevance Determination:** Partially Relevant
* **Rationale:** Severe monsoon flooding, extreme heat, or power outages in Pune and Mumbai could temporarily disrupt access to the Pune corporate office or strain regional cloud infrastructure. SettleEase addresses this availability risk through its hybrid work model (allowing immediate remote work during office disruptions), AWS `ap-south-1` Multi-AZ architecture, and Business Continuity controls (Annex A 5.29 and 5.30), with formal tracking in the Risk Register and annual review by management.

---

## 3. Interested Parties and Requirements (Clause 4.2)

SettleEase has identified the internal and external stakeholders relevant to the ISMS and their legal, regulatory, and contractual obligations:

| Interested Party | Type | Key Security & Compliance Requirements | How SettleEase Addresses It |
| :--- | :--- | :--- | :--- |
| **Enterprise Banking Clients** | Contractual | ISO/IEC 27001:2022 certification within 6 months, 99.9% platform uptime SLA, India data residency, timely breach notification, and resilience against regional weather disruptions *(Amd 1:2024)* | Full ISMS implementation, AWS `ap-south-1` hosting, Multi-AZ failover, Incident Response Policy |
| **Regulators (CERT-In & MeitY / DPB)** | Legal / Regulatory | CERT-In mandatory 6-hour cyber incident reporting and 180-day ICT log retention in India; DPDP Act safeguards for customer and employee personal data | Incident Response Playbook, centralized AWS CloudTrail/SIEM logging, DPDP control mapping |
| **AWS (Cloud Provider)** | Contractual | Adherence to the AWS Shared Responsibility Model (SettleEase secures IAM, cloud configurations, encryption, and application code) | Cloud security controls (Annex A Theme 8), annual review of AWS SOC 2 Type II & ISO 27001 certificates |
| **Employees & Contractors** | Contractual / Internal | Clear security policies, NDA/confidentiality clauses, role-based access, and safe remote work guidelines | Acceptable Use & Endpoint Policy, HR screening/onboarding, annual security awareness training |
| **Executive Leadership / Board** | Internal | Visibility into top business risks, audit readiness without slowing product delivery, and clear ownership of risk decisions | Quarterly Management Reviews (Clause 9.3), Enterprise Risk Register, formal Risk Acceptance workflow |
| **Critical Third-Party Vendors** | Contractual | Data Processing Agreements (DPAs), security baseline compliance, and breach notification obligations (e.g., PaySync Payroll, Banking API partners) | Third-Party Risk Management (TPRM) vendor assessments, vendor tiering, contractual security clauses |

*(Note on ISO/IEC 27001:2022/Amd 1:2024: Interested party requirements related to climate change have been evaluated and incorporated under Enterprise Banking Clients' operational resilience expectations.)*

---

## 4. ISMS Scope Statement (Clause 4.3)

### 4.1 Formal Scope Statement (Certificate Wording)
> "The Information Security Management System (ISMS) of SettleEase Technologies Pvt. Ltd. covers the design, development, cloud hosting, operation, and customer support of the SettleEase B2B Invoice Processing and Corporate Expense Analytics SaaS platform (Web Application and APIs), operated from the corporate office in Pune, India, and by remote personnel across India, in accordance with Statement of Applicability Version 1.0."

### 4.2 Scope Boundaries

* **Organizational Boundaries:** All 110 personnel across Engineering, Product, DevOps/Cloud Infrastructure, IT Operations, Information Security/GRC, HR, Finance, Sales, and Customer Support.
* **Physical Boundaries:**
  * *Corporate Office (In Scope):* SettleEase corporate office in Pune, India (leadership, operations, and meeting spaces). **Contains zero on-premises data centers or production server rooms.**
  * *Remote Workspaces:* Employee home offices are not company-owned facilities; security risks are governed through company-managed laptops, MDM, disk encryption, and Remote Working controls (Annex A 6.7 and 8.1).
* **Technological Boundaries:** AWS Production and Staging accounts (`ap-south-1`, Mumbai), SettleEase Web App and APIs, source code repositories and CI/CD pipelines, corporate Identity Provider (SSO/MFA), centralized logging, and MDM-enrolled employee laptops.

### 4.3 Interfaces and Dependencies (Clause 4.3c)
| External Entity | Interface / Dependency | Security Responsibility Split |
| :--- | :--- | :--- |
| **Amazon Web Services (AWS)** | Cloud infrastructure hosting (`ap-south-1`), KMS key management, physical data center security | AWS secures physical infrastructure and hypervisor; SettleEase secures IAM, VPCs, S3/RDS, OS, and application data. |
| **Enterprise Banking API Partners** | Encrypted API integrations for invoice reconciliation and payment status verification | Mutual TLS/API key authentication managed jointly; SettleEase enforces token rotation and API rate limiting. |
| **PaySync (HR & Payroll SaaS)** | Processes employee personal and payroll records via SaaS portal | PaySync secures its SaaS platform (verified via TPRM/SOC 2 review); SettleEase controls SSO access and user offboarding. |
| **Enterprise Client SSO Providers** | Federated authentication (SAML 2.0 / OIDC) for client users logging into SettleEase | Clients manage their user lifecycle; SettleEase enforces secure SAML configuration and session timeouts. |

### 4.4 Exclusions from ISMS Scope (Out of Scope)
1. **Personal Employee Devices (BYOD — Personal Smartphones & Home Routers):** Excluded from the ISMS boundary. *Justification:* Access to production AWS environments, source code, and customer financial data is strictly restricted to company-issued, MDM-enrolled laptops authenticated via SSO and MFA. Personal devices are only used as MFA authenticator apps and cannot store corporate data.
2. **Public Marketing Website (`www.settleease.in`):** Excluded from the ISMS boundary. *Justification:* Hosted as a static marketing site on a completely separate account with zero network connectivity to AWS production VPCs and no collection or storage of customer financial records.

---

## 5. Approval Sign-Off
| Role | Name / Title | Approval Status | Date |
| :--- | :--- | :--- | :--- |
| **Prepared By** | Junior GRC Analyst | Submitted for Review | 2026-12-06 |
| **Approved By** | Chief Technology Officer (CTO) | Pending Sign-Off | — |
