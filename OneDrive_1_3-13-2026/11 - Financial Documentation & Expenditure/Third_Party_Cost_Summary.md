# Third-Party Cost Summary
## Building App - External Service and Software Costs
### Cemac Doors and Hardware

---

## Document Control

| Field | Detail |
|---|---|
| Organisation | Cemac Doors and Hardware |
| Address | Unit 9, 7-29 Bridge Road, Stanmore NSW 2049 |
| Phone | (02) 9984 7190 |
| Email | sales@building.com.au |
| Application | Building App (app.building.com.au) |
| Document Classification | Financial - Confidential |
| Scope | All third-party costs beyond the core development contract |

---

## 1. Overview

The Building App's core development contract with Wrappr Technologies Pty Ltd (ABN 16 617 165 152) via AIT / All in IT Solutions Pty Ltd (ABN 46 158 826 414) covers the design and construction of the bespoke software application. However, a functioning cloud-hosted web application requires a range of additional third-party services and software components to operate effectively and securely.

This document catalogues all third-party costs incurred or expected to be incurred beyond the core development contract. For each item, the vendor, service description, commercial arrangement, annual cost estimate, and business justification are provided.

These costs are separable from the core development investment and represent the ongoing operational cost of running the Building App as a live system. They must be budgeted for annually and managed as part of Cemac's operational expenditure.

---

## 2. Hosting and Infrastructure

### 2.1 Cloud Web Application Hosting

| Attribute | Detail |
|---|---|
| Vendor | Cloud Hosting Provider (major Australian or international cloud provider) |
| Service Description | Cloud virtual server or platform-as-a-service environment for hosting the Building App web application |
| Commercial Arrangement | Annual or monthly subscription. Billed based on compute resources (CPU, memory, storage). |
| Annual Cost Estimate (Low) | $1,200 |
| Annual Cost Estimate (High) | $2,400 |
| Central Annual Estimate | $1,800 |
| GST Treatment | Subject to GST if vendor is Australian-registered |
| Necessity/Justification | The Building App is a web-based application that must run continuously on a server accessible via the internet. Cloud hosting provides the necessary infrastructure with far greater reliability and scalability than on-premises server alternatives. Cloud hosting eliminates the capital cost of server hardware, the need for Cemac to manage physical server infrastructure, and provides geographic redundancy for business continuity. |
| Risk if Not Procured | The application cannot be deployed or operated. |

**Notes on Hosting Selection:**

During the Solution Design and Discovery phase, the development team assessed multiple hosting options, including:

- Shared hosting - rejected as insufficiently isolated and too constrained for a multi-user web application
- Virtual Private Server (VPS) - assessed as a viable primary option for initial deployment
- Platform-as-a-Service (PaaS) - assessed as a viable option offering managed infrastructure with simplified deployment
- On-premises hosting at Cemac premises - rejected due to unreliable internet connectivity at the business premises, lack of cooling and redundancy infrastructure, and the burden it would place on Cemac to manage server hardware

The selected hosting approach provides a balance of cost, performance, reliability, and ease of management appropriate for the initial deployment scale of the Building App.

---

### 2.2 Managed Database Hosting

| Attribute | Detail |
|---|---|
| Vendor | Same hosting provider as application hosting, or a specialist managed database provider |
| Service Description | Managed relational database service providing the data storage layer for all Building App data, including projects, doors, hardware schedules, users, purchase orders, and all related records |
| Commercial Arrangement | Annual or monthly subscription. Billed based on storage consumed and compute resources. |
| Annual Cost Estimate (Low) | $600 |
| Annual Cost Estimate (High) | $1,200 |
| Central Annual Estimate | $900 |
| GST Treatment | Subject to GST if vendor is Australian-registered |
| Necessity/Justification | A managed database service provides high availability, automated patching, performance monitoring, and simplified backup management for the application database. These capabilities are essential for a system that holds critical business data and must be available during business hours without manual intervention from Cemac staff. |
| Risk if Not Procured | The application has no persistent data storage and cannot function. |

---

### 2.3 Automated Backup Service

| Attribute | Detail |
|---|---|
| Vendor | Cloud hosting provider or specialist backup provider |
| Service Description | Automated daily or more frequent backups of both application files and the database, stored in a geographically separate location |
| Commercial Arrangement | Included in hosting subscription or billed separately based on storage consumed by backup data |
| Annual Cost Estimate (Low) | $300 |
| Annual Cost Estimate (High) | $600 |
| Central Annual Estimate | $450 |
| GST Treatment | Subject to GST if vendor is Australian-registered |
| Necessity/Justification | The Building App holds critical business data including all project schedules, hardware specifications, purchase orders, and supplier records. Loss of this data would be a major business continuity event. Automated backups ensure that data can be recovered to a recent point in time in the event of data corruption, accidental deletion, or infrastructure failure. The backup service is a non-negotiable element of responsible data management. |
| Risk if Not Procured | In the event of data loss, the ability to recover may be limited or non-existent, potentially losing weeks or months of project data. |

**Backup Retention Policy:**

The backup service is configured to retain:
- Daily backups: minimum 14 days
- Weekly backups: minimum 4 weeks
- Monthly backups: minimum 3 months

This retention policy is appropriate for detecting and recovering from data corruption events that may not be immediately apparent.

---

## 3. SSL Certificate

| Attribute | Detail |
|---|---|
| Vendor | SSL Certificate Authority (e.g. Let's Encrypt, DigiCert, Sectigo, or similar) |
| Service Description | SSL/TLS certificate enabling HTTPS encrypted communication between users' browsers and the Building App server |
| Commercial Arrangement | Annual renewal. Some certificates (e.g. Let's Encrypt) are available at no cost and auto-renew; others require annual purchase. |
| Annual Cost Estimate (Low) | $0 (if using Let's Encrypt or equivalent free certificate) |
| Annual Cost Estimate (High) | $250 (if using a commercial certificate with extended validation) |
| Central Annual Estimate | $100 |
| GST Treatment | Varies by vendor and arrangement |
| Necessity/Justification | HTTPS encryption is mandatory for any web application handling user credentials and business-critical data. Without an SSL certificate, the application would transmit data in plain text, exposing it to interception. Modern browsers actively warn users against accessing sites without HTTPS, which would also undermine user trust and adoption. |
| Risk if Not Procured | User credentials and session data transmitted in plain text. Browser security warnings would deter use. |

---

## 4. Domain Registration

### 4.1 Primary Application Domain - app.building.com.au

| Attribute | Detail |
|---|---|
| Vendor | Domain Registrar (Australian-based) |
| Service Description | Annual registration of the subdomain used as the primary access point for the Building App |
| Commercial Arrangement | Annual renewal fee paid to registrar |
| Annual Cost Estimate | $20 to $50 |
| Necessity/Justification | The domain name app.building.com.au is the address at which the Building App is accessed by all users. A stable, professional domain name is necessary for the application to be accessible and for users to trust the service. |
| Risk if Not Procured | Application access requires users to use a raw IP address or an alternative domain, reducing usability and professional presentation. |

### 4.2 Parent Domain - building.com.au

| Attribute | Detail |
|---|---|
| Vendor | Domain Registrar (Australian-based) |
| Service Description | Annual registration of the parent domain supporting the Cemac digital presence and email address |
| Commercial Arrangement | Annual renewal fee paid to registrar |
| Annual Cost Estimate | $20 to $60 |
| Necessity/Justification | The parent domain supports the company email address (sales@building.com.au) and the overall digital presence. Maintaining the registration is essential for email continuity and brand integrity. |
| Risk if Not Procured | Loss of the parent domain would disrupt the company email address and potentially all subdomain-based services including the Building App. |

---

## 5. Live Chat Widget Service

| Attribute | Detail |
|---|---|
| Vendor | Live Chat Service Provider (e.g. Intercom, Crisp, Tawk.to, LiveChat, Freshdesk, or similar) |
| Service Description | Commercial live chat widget integrated into the Building App's Technical Support module, enabling real-time text-based communication between users of the Building App and the support team |
| Commercial Arrangement | Monthly or annual subscription. Pricing typically based on the number of support agents and/or the number of active conversations. |
| Annual Cost Estimate (Low) | $300 |
| Annual Cost Estimate (High) | $600 |
| Central Annual Estimate | $450 |
| GST Treatment | Subject to GST if vendor is Australian-registered; may be subject to reverse-charge GST if vendor is a foreign service |
| Necessity/Justification | The Building App's Technical Support module provides in-application support functionality for users who encounter issues or have questions while using the system. The live chat widget is the primary real-time support channel, enabling support queries to be handled without requiring users to leave the application. This integration reduces friction in the support experience and improves first-response times for user queries. |
| Risk if Not Procured | The Technical Support module's live chat functionality would be non-operational, limiting the in-application support experience to support tickets alone. |

**Selection Criteria Applied:**

The live chat vendor was selected on the basis of:
- Availability of a JavaScript widget that could be embedded in the Building App's Technical Support page
- Support for multiple concurrent agents
- Conversation history and ticketing integration
- Mobile-friendly interface for support agents
- GDPR and Australian Privacy Act compliant data handling
- Reasonable cost for a small-to-medium business

---

## 6. Transactional Email Delivery Service

| Attribute | Detail |
|---|---|
| Vendor | Transactional Email Provider (e.g. SendGrid, Mailgun, Amazon SES, Postmark, or similar) |
| Service Description | Cloud-based transactional email delivery service used by the Building App to send system-generated emails to users, including password reset emails, account creation confirmations, and future notification emails |
| Commercial Arrangement | Monthly or annual subscription, typically based on email volume. Most providers offer a free tier for low-volume senders, with paid tiers for higher volumes. |
| Annual Cost Estimate (Low) | $0 (if email volume is within a free tier) |
| Annual Cost Estimate (High) | $360 |
| Central Annual Estimate | $180 |
| GST Treatment | Subject to GST if vendor is Australian-registered; may be subject to reverse-charge GST if vendor is a foreign service |
| Necessity/Justification | The Building App's authentication module requires the ability to send password reset emails to users who have forgotten their credentials. Without a reliable email delivery service, password reset functionality would fail, effectively locking users out of the system. The Stage 2 notifications feature will significantly increase the volume of system-generated emails, making a robust email delivery service increasingly important. A dedicated transactional email provider offers superior deliverability compared to sending from the application server's own IP address, which may be blocked by recipient mail servers as spam. |
| Risk if Not Procured | Password reset functionality would be unreliable or non-functional. Email notifications would not be deliverable. |

**Technical Integration Notes:**

The email service is integrated with the Building App via an API. The application authenticates with the email provider using an API key and submits email send requests programmatically. This approach separates the email delivery concern from the application server, ensuring that email delivery issues do not affect application availability.

---

## 7. Excel Processing Library

| Attribute | Detail |
|---|---|
| Vendor | Open-source library maintainer or commercial software vendor (specific to the library selected during development) |
| Service Description | A software library integrated into the Building App's server-side code, used to read and write Excel file format (.xlsx and potentially .xlsb) for the import/export functionality |
| Commercial Arrangement | Open-source libraries may be free to use under a permissive licence (e.g. MIT, Apache). Commercial alternatives may require a per-developer or per-deployment licence fee. |
| Annual Cost Estimate (Low) | $0 (if open-source library under permissive licence) |
| Annual Cost Estimate (High) | $500 |
| Central Annual Estimate | $250 |
| GST Treatment | Subject to GST if applicable |
| Necessity/Justification | The Building App's Excel import/export functionality is a core feature, enabling estimators to import door and hardware schedules from client-provided Excel files and to export reports and schedules in Excel format for distribution. This functionality requires a software library that can parse and generate Excel files server-side. Without this library, the Excel import/export feature would be non-functional. |
| Risk if Not Procured | Excel import/export functionality would be unavailable, significantly reducing the application's utility for bulk schedule management. |

**Licence Compliance:**

The specific library used is subject to licence compliance obligations that are documented in the application's dependency manifest. Cemac is responsible for ensuring that any licence obligations associated with the chosen library are fulfilled, including attribution requirements and any restrictions on commercial use.

---

## 8. Vendor Licence Agreements (Proposal Terms)

As referenced in the engagement proposal with Wrappr Technologies / AIT, any vendor licence agreements required by third-party components incorporated into the Building App are to be identified, documented, and maintained. This includes:

- Any open-source licences with copyleft or attribution requirements
- Any commercial software library licences
- Any third-party service agreements with data processing or security obligations

A licence register is maintained as part of the application's technical documentation. This register identifies each third-party component, its licence type, any obligations imposed by that licence, and the steps taken to fulfil those obligations.

---

## 9. Maintenance Agreement Costs

| Attribute | Detail |
|---|---|
| Vendor | Wrappr Technologies Pty Ltd (ABN 16 617 165 152) / AIT / All in IT Solutions Pty Ltd (ABN 46 158 826 414) |
| Service Description | Post-delivery maintenance and support agreement covering bug fixes, security patching, minor enhancements, and technical support responsiveness |
| Commercial Arrangement | Annual or periodic invoicing at the agreed rate of $85 per hour, up to an agreed annual allocation of hours |
| Annual Cost Estimate (Low) | $5,100 (60 hours x $85) |
| Annual Cost Estimate (High) | $10,200 (120 hours x $85) |
| Central Annual Estimate | $7,650 (90 hours x $85) |
| GST Treatment | GST applicable on all amounts |
| Necessity/Justification | Bespoke software systems require ongoing maintenance to remain secure, functional, and compatible with the evolving technology environment. Operating system and dependency updates, security vulnerability patches, and browser compatibility updates are ongoing requirements. Without a maintenance agreement, the Building App would gradually degrade in quality and security. The maintenance agreement also provides access to the original development team's expertise for resolving issues that arise in production use. |
| Risk if Not Procured | Security vulnerabilities would go unpatched. Bugs identified in production use would not be resolved. The system would become increasingly incompatible with updated browsers and operating systems. |

**Maintenance Scope:**

The maintenance agreement covers:
- Security patching for identified vulnerabilities in the application or its dependencies
- Bug fixes for defects identified during normal operation
- Minor configuration changes and administration support
- Technical support for Cemac's internal system administrator
- Compatibility updates for browser and operating system changes

The maintenance agreement does not cover the development of new features, which are subject to separate scoping and quotation.

---

## 10. Future Third-Party Costs (Anticipated)

The following third-party costs are not currently incurred but are anticipated in connection with planned Stage 2 development and future platform enhancements:

### 10.1 MYOB Integration (Future)

A future integration with the MYOB accounting system (referenced via the legacy CC2 report format) may require API access licences or a middleware service. Cost is to be assessed at the time of scoping.

### 10.2 Mobile Application Distribution (Future)

If a mobile application wrapper or progressive web app is developed in a future stage, Apple App Store and Google Play Store developer account fees may apply. These are typically nominal ($99/yr for Apple, $25 one-off for Google) but should be budgeted.

### 10.3 Advanced Analytics (Future)

If an analytics platform is integrated in a future stage to support the proposed advanced analytics dashboard, third-party analytics service costs will apply. These vary significantly by provider and usage volume.

---

## 11. Annual Cost Summary

| Cost Category | Annual Low (ex GST) | Annual High (ex GST) | Central Estimate (ex GST) |
|---|---|---|---|
| Cloud Web Application Hosting | $1,200 | $2,400 | $1,800 |
| Managed Database Hosting | $600 | $1,200 | $900 |
| Automated Backup Service | $300 | $600 | $450 |
| SSL Certificate | $0 | $250 | $100 |
| Domain Registrations (both domains) | $40 | $110 | $75 |
| Live Chat Service | $300 | $600 | $450 |
| Transactional Email Service | $0 | $360 | $180 |
| Excel Processing Library | $0 | $500 | $250 |
| Maintenance and Support Agreement | $5,100 | $10,200 | $7,650 |
| **ANNUAL TOTAL** | **$7,540** | **$16,220** | **$11,855** |

The central annual estimate of approximately **$11,855** per annum represents the ongoing cost of third-party services and maintenance that must be budgeted for to sustain the Building App's operational state. This is in addition to the one-off development investment and the internal staff time costs associated with system administration.

---

*This document should be reviewed annually at budget renewal time to confirm that all subscriptions are still required and that the costs remain competitive. Vendor relationships should be reassessed periodically to ensure that Cemac continues to receive appropriate value from each third-party service.*
