# BrightMart Incident Response Program

![Project Type](https://img.shields.io/badge/Project-GRC%20Documentation-blue)
![Focus](https://img.shields.io/badge/Focus-Incident%20Response-orange)
![Framework](https://img.shields.io/badge/Focus-Privacy%20%26%20Cybersecurity-green)
![Status](https://img.shields.io/badge/Status-Group%20Assignment-lightgrey)

A structured Incident Response Program designed for BrightMart to strengthen its ability to identify, assess, manage, contain, and recover from cybersecurity incidents while protecting business operations, customer information, and organizational assets.

## Table of Contents

- [Project Overview](#project-overview)
- [Problem Statement](#problem-statement)
- [Project Objectives](#project-objectives)
- [Project Scope](#project-scope)
- [Key Features and Deliverables](#key-features-and-deliverables)
- [Incident Response Lifecycle](#incident-response-lifecycle)
- [Incident Severity Levels](#incident-severity-levels)
- [Incident Response Playbooks](#incident-response-playbooks)
- [Roles and Responsibilities](#roles-and-responsibilities)
- [Privacy and Regulatory Considerations](#privacy-and-regulatory-considerations)
- [Standards and References](#standards-and-references)
- [Technologies and Tools](#technologies-and-tools)
- [Getting Started](#getting-started)
- [How to Use This Project](#how-to-use-this-project)
- [Project Structure](#project-structure)
- [Contribution Guidelines](#contribution-guidelines)
- [Limitations and Future Improvements](#limitations-and-future-improvements)
- [Acknowledgements](#acknowledgements)

## Project Overview

The BrightMart Incident Response Program is a group project focused on developing a coordinated and repeatable approach to cybersecurity incident management.

The program addresses a business scenario involving suspicious email activity, compromised accounts, ransomware affecting the finance server, possible exposure of customer information, and uncertainty about backup recovery.

The project brings together governance, cybersecurity, privacy, business continuity, and incident management practices to help an organization respond effectively to security incidents.

The deliverable is organized into three major components:

1. **Part A – Incident Response Plan:** Establishes the organization's incident response procedures, severity classifications, reporting channels, decision-making authority, and recovery expectations.
2. **Part B – Roles and Escalation:** Defines the incident response team, primary and backup role holders, escalation paths, and notification requirements.
3. **Part C – Incident Response Playbooks:** Provides five incident-specific playbooks to guide response activities.

## Problem Statement

BrightMart relies on shared company files, a finance server, customer information, email, and other business-critical systems.

The project identifies several incident response challenges:

- Employees may receive suspicious emails or attachments that expose the organization to phishing and credential theft.
- Ransomware may disrupt access to critical business files and financial operations.
- Compromised accounts may create opportunities for further unauthorized access.
- Customer information may be exposed, creating privacy, legal, and reputational risks.
- Untested backups may prevent reliable and safe restoration of business services.
- Unclear responsibilities and escalation procedures may delay incident response decisions.

Without a coordinated response program, these issues could affect business continuity, information security, regulatory compliance, and stakeholder confidence.

The project addresses these challenges by establishing documented procedures, assigned responsibilities, escalation criteria, and incident-specific response guidance.

## Project Objectives

The main objectives are to:

- Establish a consistent process for identifying and reporting suspected security incidents.
- Classify incidents according to severity, business impact, scope, and potential data exposure.
- Define clear responsibilities and decision-making authority.
- Establish escalation and communication procedures.
- Support evidence preservation and incident documentation.
- Minimize operational disruption through containment and business continuity planning.
- Establish safe eradication, recovery, and validation expectations.
- Address applicable privacy, legal, regulatory, and contractual obligations.
- Improve organizational preparedness through training, testing, and periodic reviews.

## Project Scope

The program covers:

- Employees, contractors, and third parties with access to BrightMart systems.
- Shared company file storage.
- Finance servers and finance applications.
- Customer information held in organizational systems.
- Email and identity systems.
- Endpoint devices.
- Networks and internet-facing services.

The incident types addressed include phishing, compromised accounts, ransomware, malware, data breaches, insider threats, and Distributed Denial-of-Service (DDoS) attacks.

Physical emergencies and general IT faults without a suspected security cause are outside the direct scope of this program.

## Key Features and Deliverables

### 1. Incident Response Plan

The Incident Response Plan establishes the overall governance and operational structure for managing security incidents.

It covers:

- Purpose, objectives, and scope.
- Incident definitions and severity levels.
- Reporting channels and initial triage.
- Roles, responsibilities, and decision authority.
- Escalation criteria and approval paths.
- Incident response lifecycle.
- Evidence handling and documentation.
- Internal and external communications.
- Containment and business continuity.
- Eradication, recovery, and validation.
- Legal, privacy, regulatory, and contractual considerations.
- Testing, training, review, and plan maintenance.

### 2. Roles and Escalation Framework

The program adopts a hybrid Computer Security Incident Response Team (CSIRT) model.

The structure combines a core response team with specialist support from areas such as Finance, HR, Legal, Privacy, and Communications. External digital forensics and incident response support is also considered.

The framework includes:

- Defined incident response roles.
- Primary and backup role holders.
- Availability and backup arrangements.
- Escalation paths.
- Severity-based notification requirements.
- Decision-making and approval authority.

### 3. Incident Documentation and Evidence Management

The program establishes a structured approach to incident records and evidence management.

Key elements include:

- A centralized incident record.
- Incident timelines and action logs.
- Documentation of decisions and approvals.
- Evidence collection and chain-of-custody records.
- Restricted evidence storage.
- Separation of confirmed facts from assumptions.
- Evidence and incident record retention requirements.

### 4. Business Continuity and Recovery

The program recognizes the importance of maintaining essential business operations during an incident.

It addresses:

- Business continuity workarounds when critical systems are unavailable.
- Recovery prioritization.
- Backup validation before restoration.
- System and data integrity checks.
- Business owner sign-off before normal operations resume.
- Heightened monitoring following recovery.

### 5. Testing, Training, and Continuous Improvement

The plan includes activities to maintain and improve incident response readiness, including:

- Tabletop exercises at least twice a year.
- Quarterly backup restoration testing.
- Phishing awareness training and simulations.
- Monthly contact list reviews.
- Annual plan and playbook reviews.
- Post-incident lessons-learned reviews.
- Corrective action tracking.

## Incident Response Lifecycle

BrightMart's program follows six incident response stages:

1. **Preparation:** Maintain contacts, response plans, playbooks, backups, logging, and training.
2. **Detection and Analysis:** Identify incidents, assess their scope, classify severity, and escalate appropriately.
3. **Containment:** Limit further damage and preserve relevant evidence.
4. **Eradication:** Address the cause of the incident and remove the threat.
5. **Recovery:** Restore services safely and validate their operation.
6. **Post-Incident Activity:** Review lessons learned, assign corrective actions, and improve the response program.

## Incident Severity Levels

The program defines four severity levels to support consistent prioritization and escalation.

| Severity | Classification | Example | Response Target |
|---|---|---|---|
| SEV-4 | Low | Suspicious email reported without interaction or impact | Triage within 1 business day |
| SEV-3 | Medium | One account or device appears compromised | Triage within 4 hours |
| SEV-2 | High | Critical service disruption or multiple affected systems/accounts | Incident Commander engaged within 1 hour |
| SEV-1 | Critical | Widespread outage or suspected major exposure of customer or financial data | Leadership and Legal/Privacy engaged within 15 minutes |

Severity is reassessed when new evidence indicates increased scope, impact, or risk.

## Incident Response Playbooks

The program includes five incident-specific playbooks.

### PB-01: Phishing and Compromised Accounts

Addresses suspicious emails, malicious attachments, credential theft, and unauthorized account access.

Focus areas include incident reporting, investigation, account security, containment, recovery, and post-incident improvements.

### PB-02: Ransomware and Malware

Addresses malware incidents that disrupt access to systems and business-critical files.

Focus areas include incident escalation, containment, evidence preservation, threat removal, backup validation, and service restoration.

### PB-03: Data Breaches

Addresses suspected or confirmed unauthorized access, disclosure, loss, or alteration of customer, employee, or financial information.

Focus areas include:

- Identifying affected information and individuals.
- Assessing potential harm.
- Preserving relevant evidence.
- Evaluating notification obligations.
- Coordinating communications.
- Documenting breach decisions and remedial actions.

### PB-04: Insider Threats

Addresses suspicious or unauthorized activities involving employees or other individuals with organizational access.

Focus areas include confidential handling, appropriate investigation, HR and Legal involvement, access management, evidence preservation, and corrective action.

### PB-05: Distributed Denial-of-Service (DDoS) Attacks

Addresses attacks that affect the availability of websites, customer portals, and other internet-facing services.

Focus areas include attack assessment, coordination with service providers, mitigation, service restoration, monitoring, and post-incident review.

## Roles and Responsibilities

The program defines key roles and their responsibilities, including:

- Executive Sponsor
- Incident Commander
- Security/IR Lead
- IT Operations and Service Desk Lead
- Legal and Privacy Lead
- Communications Lead
- Finance System / Business Owner
- HR and People Lead
- IR Scribe (GRC)

Each critical role has a designated primary and backup contact.

The IR Scribe (GRC) is responsible for maintaining the incident record, decision log, and evidence register, tracking actions, arranging post-incident reviews, and maintaining the incident response plan.

## Privacy and Regulatory Considerations

An important component of the project is the integration of privacy and regulatory obligations into incident response.

The program considers the Nigerian regulatory environment in which BrightMart operates.

Key considerations include:

- **Nigeria Data Protection Act (NDPA) 2023:** Personal data breach assessment, notification, and accountability obligations.
- **NDPA General Application and Implementation Directive (GAID) 2025:** Additional considerations for data protection and breach communications.
- **Cybercrimes (Prohibition, Prevention, etc.) Act 2015, as amended in 2024:** Cybersecurity incident reporting considerations.
- **Evidence Act 2011:** Requirements relevant to electronic evidence.
- **PCI DSS:** Payment card data security and contractual notification considerations.

The plan documents applicable notification timelines, including the 72-hour reporting requirements identified in the assignment.

Legal and Privacy involvement is required when incidents involve personal data or other relevant legal and regulatory obligations.

## Standards and References

The project draws on relevant guidance and reference materials, including:

- Nigeria Data Protection Act 2023.
- Nigeria Data Protection Act General Application and Implementation Directive 2025.
- Cybercrimes (Prohibition, Prevention, etc.) Act 2015, as amended in 2024.
- ISO/IEC 27035-1:2023 – Information Security Incident Management.
- NIST SP 800-61 Rev. 3 – Incident Response Recommendations and Considerations for Cybersecurity Risk Management.
- NIST SP 800-84 – Guide to Test, Training, and Exercise Programs for IT Plans and Capabilities.
- CISA guidance on ransomware, insider threats, and DDoS attacks.
- PCI DSS documentation.

Refer to the project document's References section for the full source list.

## Technologies and Tools

This is primarily a governance and documentation project rather than a software development application.

**Documented project components:**
- Incident Response Plan.
- Roles and Escalation Framework.
- Incident Response Playbooks.
- Incident records and evidence management requirements.
- Regulatory and reference documentation.

**Software and implementation tools:**  
The original assignment does not specify a programming language, technical platform, or software implementation stack.

[Add the actual documentation, diagramming, or collaboration tools used by the project team, if applicable.]

## Getting Started

This repository is intended to provide access to the BrightMart Incident Response Program documentation.

### Prerequisites

- A GitHub account.
- Git installed on your computer, if cloning the repository.
- A document reader capable of opening Microsoft Word `.docx` files.

### Installation

1. Open the project repository on GitHub.

2. Clone the repository:

   ```bash
   git clone [REPOSITORY-URL]
