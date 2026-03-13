# Non-Functional Requirements
## Building App - Cemac Doors and Hardware
### Comprehensive Non-Functional Requirements Specification

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Performance Requirements](#2-performance-requirements)
3. [Security Requirements](#3-security-requirements)
4. [Reliability and Availability Requirements](#4-reliability-and-availability-requirements)
5. [Usability Requirements](#5-usability-requirements)
6. [Scalability Requirements](#6-scalability-requirements)
7. [Maintainability Requirements](#7-maintainability-requirements)
8. [Compatibility Requirements](#8-compatibility-requirements)
9. [Data Integrity Requirements](#9-data-integrity-requirements)
10. [Support and Serviceability Requirements](#10-support-and-serviceability-requirements)
11. [Legal and Regulatory Compliance Requirements](#11-legal-and-regulatory-compliance-requirements)
12. [Internationalisation and Localisation Requirements](#12-internationalisation-and-localisation-requirements)
13. [Operational Requirements](#13-operational-requirements)
14. [NFR Summary Table](#14-nfr-summary-table)

---

## 1. Introduction

### 1.1 Purpose

This document specifies the non-functional requirements (NFRs) for the Building App developed for Cemac Doors and Hardware. Non-functional requirements define the quality attributes, operational constraints, and system characteristics that the application must exhibit, independently of its specific functional behaviour. While functional requirements describe what the system must do, non-functional requirements describe how well it must do it.

Non-functional requirements are equally critical to the success of the application as functional requirements. A system that performs all required functions but is too slow, too difficult to use, or too unreliable to be used in a production environment has failed to meet its purpose. These requirements were developed through a rigorous analysis of:

- The operational environment of Cemac Doors and Hardware, including the nature of the work performed, the technical literacy of staff, and the infrastructure available.
- Industry best practices for web application quality attributes.
- The specific risks and constraints identified during the Solution Design and Discovery phase.
- Comparable systems and their performance characteristics.
- Direct consultation with Cemac staff about their expectations and tolerance for system limitations.

### 1.2 Scope

This document applies to all components of the Building App, including:
- The web application served to users through the Chrome browser.
- The server-side application logic and API.
- The database tier.
- The file storage components (for Excel imports, exports, and generated reports).
- The email delivery components.
- The hosting and infrastructure environment.

### 1.3 Priority Framework

Non-functional requirements in this document are classified using the same MoSCoW framework as functional requirements:
- **Must Have**: Mandatory quality characteristics without which the system is unacceptable.
- **Should Have**: Important quality characteristics that should be implemented but which do not invalidate the system if absent.
- **Could Have**: Desirable improvements that are included if time and resources allow.
- **Won't Have**: Characteristics explicitly excluded from the current release.

---

## 2. Performance Requirements

Performance requirements define the speed, responsiveness, and throughput characteristics the system must exhibit under normal and peak operating conditions.

### 2.1 Page Load Performance

| NFR ID | Requirement | Condition | Target | Priority |
|---|---|---|---|---|
| PERF-001 | Login page load time | Standard broadband (25 Mbps) | < 2 seconds | Must Have |
| PERF-002 | Dashboard page load time | Standard broadband, up to 50 assigned projects | < 3 seconds | Must Have |
| PERF-003 | My Projects list load time | Up to 200 projects in the system | < 3 seconds | Must Have |
| PERF-004 | Project Dashboard load time | Any project | < 3 seconds | Must Have |
| PERF-005 | Schedule grid initial load | Project with up to 100 doors and 50 hardware columns | < 4 seconds | Must Have |
| PERF-006 | Schedule grid initial load | Project with up to 500 doors and 200 hardware columns | < 10 seconds | Must Have |
| PERF-007 | Schedule cell update | Single cell quantity entry | < 1 second | Must Have |
| PERF-008 | Add door to schedule | Single door addition | < 2 seconds | Must Have |
| PERF-009 | Add hardware item to schedule | Single item addition | < 2 seconds | Must Have |
| PERF-010 | Bulk edit (up to 50 items) | Bulk door or hardware edit | < 5 seconds | Must Have |

### 2.2 Report Generation Performance

| NFR ID | Requirement | Condition | Target | Priority |
|---|---|---|---|---|
| PERF-011 | BOQ report generation (PDF) | Project with up to 50 hardware items | < 10 seconds | Must Have |
| PERF-012 | BOQ report generation (PDF) | Project with up to 200 hardware items | < 30 seconds | Must Have |
| PERF-013 | DXD report generation (PDF) | Project with up to 100 doors and 50 hardware columns | < 30 seconds | Must Have |
| PERF-014 | DXD report generation (PDF) | Project with up to 500 doors and 200 hardware columns | < 90 seconds | Should Have |
| PERF-015 | Purchase order generation (all suppliers) | Project with up to 10 suppliers | < 15 seconds | Must Have |
| PERF-016 | Supply report generation | Any project | < 20 seconds | Must Have |
| PERF-017 | Report generation (Excel format) | Any standard report | Same targets as PDF | Must Have |

**Note on large report generation**: For report generation that is expected to take more than 30 seconds, the system shall adopt an asynchronous generation approach where the user is notified that the report is being generated in the background and is alerted or redirected when the report is ready for download. This prevents HTTP timeout errors and provides a better user experience for large projects.

### 2.3 Import Performance

| NFR ID | Requirement | Condition | Target | Priority |
|---|---|---|---|---|
| PERF-018 | Excel import validation | File with 500 doors, 200 hardware items | < 30 seconds | Must Have |
| PERF-019 | Excel import execution | Same file | < 60 seconds | Must Have |
| PERF-020 | Import file upload | 10 MB file | < 20 seconds | Must Have |

### 2.4 Concurrent User Performance

| NFR ID | Requirement | Condition | Target | Priority |
|---|---|---|---|---|
| PERF-021 | Concurrent users | Up to 10 simultaneous active users | No degradation below stated targets | Must Have |
| PERF-022 | Concurrent users | Up to 25 simultaneous active users | No more than 50% degradation in response times | Should Have |
| PERF-023 | Peak load tolerance | All users accessing system simultaneously | System remains functional; graceful degradation | Should Have |

### 2.5 Database Performance

| NFR ID | Requirement | Condition | Target | Priority |
|---|---|---|---|---|
| PERF-024 | Database query execution | Standard data retrieval queries | < 200ms | Must Have |
| PERF-025 | Database query execution | Complex aggregation queries (e.g., BOQ calculations) | < 2 seconds | Must Have |
| PERF-026 | Database write operations | Single record insert or update | < 100ms | Must Have |
| PERF-027 | Batch database operations | Bulk import (500 doors, 200 hardware items) | < 30 seconds | Must Have |

### 2.6 Performance Testing Approach

Performance requirements shall be validated through:
- Load testing with simulated concurrent user sessions using automated testing tools.
- Testing with realistic data volumes (projects of 100 doors, 200 doors, and 500 doors).
- Testing on the production hosting environment, not just development environments.
- Baseline performance measurements taken before any optimisation work to provide a reference point.
- Performance regression testing after each major system update to detect any deterioration.

---

## 3. Security Requirements

Security requirements define the measures the system must implement to protect data, resist attacks, and ensure that only authorised users can access protected resources.

### 3.1 Authentication Security

| NFR ID | Requirement | Detail | Priority |
|---|---|---|---|
| SEC-001 | Password storage | Passwords must never be stored in plain text. Must use bcrypt with a minimum cost factor of 12. | Must Have |
| SEC-002 | Password complexity | Minimum 8 characters, must include uppercase, lowercase, number, and special character. | Must Have |
| SEC-003 | Account lockout | Accounts must be locked after 5 consecutive failed login attempts. Lockout duration: minimum 15 minutes. | Must Have |
| SEC-004 | Session token security | Session tokens must be cryptographically random with minimum 128 bits of entropy. Must not contain user-identifiable information. | Must Have |
| SEC-005 | Session token storage | Session tokens must be stored in HttpOnly, Secure, SameSite=Strict cookies. Must not be stored in localStorage or sessionStorage. | Must Have |
| SEC-006 | Session expiry | Idle sessions must expire after a configurable period (default: 8 hours). Maximum session lifetime must be enforced even for active sessions. | Must Have |
| SEC-007 | Session invalidation | All active sessions for a user must be invalidated when their password is changed or their account is deactivated. | Must Have |
| SEC-008 | Multi-device sessions | The system may support multiple concurrent sessions per user. Each session is independently managed and can be individually terminated. | Should Have |
| SEC-009 | Login rate limiting | In addition to account lockout, the system must rate-limit login attempts from a single IP address to prevent credential stuffing attacks. | Must Have |
| SEC-010 | CSRF protection | All state-changing requests must include CSRF token validation to prevent cross-site request forgery. | Must Have |

### 3.2 Authorisation Security

| NFR ID | Requirement | Detail | Priority |
|---|---|---|---|
| SEC-011 | Role-based access control | Access to all protected resources must be enforced server-side based on the user's role. Client-side role enforcement alone is insufficient. | Must Have |
| SEC-012 | Project-level access control | Non-admin users must only be able to access projects they are explicitly assigned to. This must be enforced on every API endpoint, not just the UI. | Must Have |
| SEC-013 | Admin Console restriction | The Admin Console must be inaccessible to Estimator and Project Manager role users, both via the UI and via direct API calls. | Must Have |
| SEC-014 | Privilege escalation prevention | Users must not be able to modify their own role or access level. Role changes can only be performed by Admin-role users. | Must Have |
| SEC-015 | API authorisation | Every API endpoint must validate the requesting user's session and permissions before processing the request. No endpoint may be accessible without a valid session. | Must Have |
| SEC-016 | Insecure direct object reference prevention | All API endpoints that access records by ID must verify that the requesting user has access to the record's owning project before returning or modifying data. | Must Have |

### 3.3 Transport Security

| NFR ID | Requirement | Detail | Priority |
|---|---|---|---|
| SEC-017 | HTTPS enforcement | All traffic between client browsers and the server must be transmitted over HTTPS. HTTP requests must be automatically redirected to HTTPS. | Must Have |
| SEC-018 | TLS version | Only TLS 1.2 or higher must be supported. TLS 1.0 and 1.1 must be disabled. | Must Have |
| SEC-019 | Certificate management | SSL/TLS certificates must be obtained from a trusted Certificate Authority and must be renewed before expiry. Certificate expiry must be monitored with automated alerts. | Must Have |
| SEC-020 | HSTS header | The server must include the HTTP Strict Transport Security (HSTS) header in all responses to instruct browsers to only communicate via HTTPS. | Must Have |
| SEC-021 | Secure headers | The application must set appropriate security headers including: Content-Security-Policy, X-Frame-Options, X-Content-Type-Options, and Referrer-Policy. | Must Have |

### 3.4 Data Security

| NFR ID | Requirement | Detail | Priority |
|---|---|---|---|
| SEC-022 | Data encryption at rest | All sensitive data stored in the database must be protected by database-level encryption at rest. | Must Have |
| SEC-023 | Backup encryption | Database backups must be encrypted. | Must Have |
| SEC-024 | Sensitive data in logs | Logs must not contain passwords, session tokens, or other sensitive credentials. | Must Have |
| SEC-025 | PII minimisation | The system must not collect personal information beyond what is necessary for its stated purposes. | Must Have |

### 3.5 Input Validation and Injection Prevention

| NFR ID | Requirement | Detail | Priority |
|---|---|---|---|
| SEC-026 | SQL injection prevention | All database queries must use parameterised queries or prepared statements. String concatenation to build SQL queries is strictly prohibited. | Must Have |
| SEC-027 | Cross-site scripting (XSS) prevention | All user-supplied data rendered in HTML must be properly escaped. Content Security Policy headers must restrict inline script execution. | Must Have |
| SEC-028 | Server-side input validation | All inputs must be validated server-side. Client-side validation is a usability aid only and must not be the sole validation mechanism. | Must Have |
| SEC-029 | File upload security | Uploaded files (Excel imports, attachments) must be validated for type and size. File contents must be scanned for malicious content where possible. Uploaded files must not be directly accessible via a public URL without authentication. | Must Have |
| SEC-030 | Mass assignment prevention | API endpoints must use explicit field whitelisting to prevent mass assignment vulnerabilities where unauthorised fields could be set via API requests. | Must Have |

### 3.6 Audit and Monitoring Security

| NFR ID | Requirement | Detail | Priority |
|---|---|---|---|
| SEC-031 | Security event logging | All security-relevant events must be logged: login attempts (success and failure), password changes, account lockouts, role changes, project access changes. | Must Have |
| SEC-032 | Log integrity | Security logs must be protected from modification by application users. | Must Have |
| SEC-033 | Intrusion detection | The hosting environment must include intrusion detection or intrusion prevention capabilities. | Should Have |
| SEC-034 | Vulnerability scanning | The application must undergo regular vulnerability scanning. | Should Have |
| SEC-035 | Penetration testing | The application shall undergo penetration testing prior to production launch and on an annual basis thereafter. | Should Have |

### 3.7 Role-Based Access Control Matrix

The following matrix defines the permissions for each role across the major functional areas:

| Functional Area | Admin | Estimator | Project Manager |
|---|---|---|---|
| Login / Logout | Yes | Yes | Yes |
| View own profile | Yes | Yes | Yes |
| Edit own profile | Yes | Yes | Yes |
| Change own password | Yes | Yes | Yes |
| Admin Console access | Yes | No | No |
| Create user accounts | Yes | No | No |
| Edit user roles | Yes | No | No |
| View all projects | Yes | No | No |
| Create new project | Yes | Yes | No |
| View assigned projects | Yes | Yes | Yes |
| Edit project details | Yes | Yes | Yes |
| Delete project | Yes | No | No |
| Add/edit doors | Yes | Yes | Yes |
| Delete doors | Yes | Yes | Yes |
| Add/edit hardware | Yes | Yes | Yes |
| Bulk price change | Yes | Yes | No |
| Import full schedule | Yes | Yes | Yes |
| Generate purchase orders | Yes | No | Yes |
| Edit purchase orders | Yes | No | Yes |
| Record supply delivery | Yes | No | Yes |
| Record variations | Yes | Yes | Yes |
| Approve variations | Yes | No | No |
| Generate reports | Yes | Yes | Yes |
| View cost reports | Yes | Yes | No |
| View sell reports | Yes | Yes | Yes |
| View combined reports | Yes | Yes | No |
| Manage master keying | Yes | No | Yes |
| View revision log | Yes | Yes | Yes |
| Manage product catalogue | Yes | No | No |
| Manage suppliers | Yes | No | No |
| Manage clients | Yes | No | No |
| Manage architects | Yes | No | No |
| View trash | Yes | Yes | Yes |
| Restore from trash | Yes | Yes | Yes |
| Permanently delete from trash | Yes | No | No |
| Submit support tickets | Yes | Yes | Yes |
| Manage support tickets | Yes | No | No |

---

## 4. Reliability and Availability Requirements

### 4.1 Uptime and Availability

| NFR ID | Requirement | Target | Priority |
|---|---|---|---|
| REL-001 | System availability during business hours | Monday to Friday, 07:00 to 19:00 AEST | 99.5% (maximum 3.65 hours downtime per month) | Must Have |
| REL-002 | System availability outside business hours | All other times | 95% (planned maintenance windows acceptable) | Should Have |
| REL-003 | Planned maintenance windows | Must be scheduled outside business hours and communicated to users at least 24 hours in advance | N/A | Must Have |
| REL-004 | Unplanned outage recovery | Mean time to recover from unplanned outage | < 2 hours | Must Have |
| REL-005 | Scheduled maintenance duration | Maximum duration of a single maintenance window | < 4 hours | Should Have |

### 4.2 Data Backup

| NFR ID | Requirement | Detail | Priority |
|---|---|---|---|
| REL-006 | Database backup frequency | Full database backups must be performed at least daily. | Must Have |
| REL-007 | Database backup retention | Daily backups must be retained for a minimum of 30 days. Weekly backups for a minimum of 6 months. Monthly backups for a minimum of 1 year. | Must Have |
| REL-008 | Backup verification | Backups must be regularly tested by performing a restoration to a test environment and verifying data integrity. | Must Have |
| REL-009 | Backup storage location | Backups must be stored in a geographically separate location from the primary database server. | Must Have |
| REL-010 | Backup encryption | All backups must be encrypted using industry-standard encryption. | Must Have |

### 4.3 Disaster Recovery

| NFR ID | Requirement | Detail | Priority |
|---|---|---|---|
| REL-011 | Recovery Point Objective (RPO) | The maximum acceptable data loss in the event of a disaster. | 24 hours (aligned with daily backup frequency) | Must Have |
| REL-012 | Recovery Time Objective (RTO) | The maximum acceptable time to restore the system to full operation following a disaster. | 8 business hours | Must Have |
| REL-013 | Disaster recovery plan | A documented disaster recovery plan must exist and must be tested at least annually. | Required | Must Have |
| REL-014 | Disaster recovery testing | The disaster recovery plan must be tested by performing a simulated recovery to a secondary environment. | Annually | Should Have |

### 4.4 Error Handling and Recovery

| NFR ID | Requirement | Detail | Priority |
|---|---|---|---|
| REL-015 | Graceful error handling | All application errors must be handled gracefully. Users must see a friendly, informative error message. Raw stack traces or database error messages must never be displayed to users. | Must Have |
| REL-016 | Error logging | All application errors must be logged to a centralised error logging system with sufficient detail for debugging (timestamp, user context, request details, stack trace). | Must Have |
| REL-017 | Transaction integrity | All database operations that involve multiple related writes must be wrapped in database transactions to ensure atomicity. Partial writes must not be permitted. | Must Have |
| REL-018 | Automatic retry | For transient failures (e.g., temporary network issues), the system should implement automatic retry with exponential backoff where appropriate. | Could Have |

---

## 5. Usability Requirements

Usability requirements define how easy the system must be to learn and use effectively by its target users.

### 5.1 Browser Compatibility

| NFR ID | Requirement | Detail | Priority |
|---|---|---|---|
| USE-001 | Primary browser support | The application must be fully functional in the current version of Google Chrome on Windows and macOS. | Must Have |
| USE-002 | Chrome version support | The application must support the current stable release and one previous major version of Chrome. | Must Have |
| USE-003 | Other browser support | The application is not required to support Firefox, Safari, Edge, or Internet Explorer in the initial release. | Won't Have |
| USE-004 | Browser console errors | The application must not generate JavaScript errors or warnings in the Chrome console during normal operation. | Must Have |

### 5.2 Navigation and Information Architecture

| NFR ID | Requirement | Detail | Priority |
|---|---|---|---|
| USE-005 | Consistent navigation | All pages must include a consistent navigation structure (main menu, breadcrumbs, or equivalent) so that users always know where they are and how to return to previous screens. | Must Have |
| USE-006 | Maximum navigation depth | Users must be able to reach any function within the application within no more than 4 navigation steps from the Dashboard. | Should Have |
| USE-007 | Back button compatibility | The application must support the browser's Back button correctly, allowing users to navigate to the previous screen without unexpected errors or data loss. | Must Have |
| USE-008 | Deep linking | All major screens must have a unique, stable URL that can be bookmarked or shared. | Must Have |
| USE-009 | Breadcrumb navigation | The application must display breadcrumbs on all project-level pages to indicate the user's current location within the project hierarchy. | Should Have |

### 5.3 Forms and Data Entry

| NFR ID | Requirement | Detail | Priority |
|---|---|---|---|
| USE-010 | Inline validation | Form fields must provide immediate feedback when the user leaves a field with invalid data, before the user submits the form. | Must Have |
| USE-011 | Clear error messages | Validation error messages must be specific, actionable, and displayed adjacent to the relevant field. Generic "An error occurred" messages are not acceptable for validation failures. | Must Have |
| USE-012 | Form data preservation | If a form submission fails due to a validation error, the user's entered data must be preserved in the form. The user must not be required to re-enter all data. | Must Have |
| USE-013 | Required field indicators | All required form fields must be clearly indicated (e.g., with an asterisk and a legend explaining the indicator). | Must Have |
| USE-014 | Confirmation for destructive actions | All destructive actions (delete, bulk delete, clear, replace) must require explicit confirmation from the user before executing. | Must Have |
| USE-015 | Auto-save (where applicable) | The schedule grid must auto-save cell edits immediately without requiring an explicit save action. | Must Have |
| USE-016 | Undo capability | Where possible, the system should provide an undo mechanism for recently completed actions. | Could Have |

### 5.4 Schedule Grid Usability

| NFR ID | Requirement | Detail | Priority |
|---|---|---|---|
| USE-017 | Keyboard navigation | Users must be able to navigate between cells in the schedule grid using keyboard arrow keys and Tab. | Must Have |
| USE-018 | Click-to-edit | Cells in the schedule grid must be editable by a single click or double-click, without navigating to a separate edit form. | Must Have |
| USE-019 | Frozen headers | Row and column headers must remain visible when scrolling the schedule grid. | Must Have |
| USE-020 | Visual consistency | Cells with values must be visually distinct from empty cells. | Must Have |

### 5.5 Training and Learnability

| NFR ID | Requirement | Detail | Priority |
|---|---|---|---|
| USE-021 | Training time | New users with moderate computer literacy must be able to achieve basic proficiency (create a project, add doors, add hardware, generate a report) within 2 training sessions of 2 hours each. | Must Have |
| USE-022 | Onboarding support | The system must provide contextual help or tooltips for complex or non-obvious functions. | Should Have |
| USE-023 | Consistent terminology | The application must use the terminology familiar to users in the door and hardware industry consistently throughout all screens and documentation. | Must Have |

### 5.6 Accessibility

| NFR ID | Requirement | Detail | Priority |
|---|---|---|---|
| USE-024 | Colour contrast | Text and background colour combinations must meet WCAG 2.1 Level AA contrast ratio requirements (minimum 4.5:1 for normal text). | Should Have |
| USE-025 | Keyboard accessibility | All interactive elements must be operable via keyboard without requiring a mouse. | Should Have |
| USE-026 | Screen reader compatibility | The application should be usable with a screen reader. | Could Have |

---

## 6. Scalability Requirements

Scalability requirements define the system's capacity to grow and handle increasing workloads.

### 6.1 Data Volume Scalability

| NFR ID | Requirement | Target | Priority |
|---|---|---|---|
| SCALE-001 | Projects | System must support up to 1,000 active projects without performance degradation below stated targets. | Must Have |
| SCALE-002 | Doors per project | System must support up to 500 doors per project without performance degradation. | Must Have |
| SCALE-003 | Hardware columns per project | System must support up to 200 hardware columns per project without performance degradation. | Must Have |
| SCALE-004 | Users | System must support up to 100 registered users. | Must Have |
| SCALE-005 | Suppliers | System must support up to 200 supplier records. | Must Have |
| SCALE-006 | Products in catalogue | System must support up to 10,000 product records in the hardware catalogue. | Must Have |
| SCALE-007 | Revision log entries | System must support revision logs with hundreds of thousands of entries without degrading log query performance. | Must Have |

### 6.2 Infrastructure Scalability

| NFR ID | Requirement | Detail | Priority |
|---|---|---|---|
| SCALE-008 | Vertical scaling | The hosting environment must support vertical scaling (increasing server resources) without requiring application code changes. | Must Have |
| SCALE-009 | Horizontal scaling | The application architecture must support horizontal scaling (adding more server instances) for the application tier, even if not immediately deployed. | Should Have |
| SCALE-010 | Database scaling | The database must support read replicas or similar mechanisms to distribute read load as the system grows. | Could Have |
| SCALE-011 | Multi-company support | The data model must be designed to support multiple companies in future releases, even if not exposed in the current release. | Should Have |

---

## 7. Maintainability Requirements

Maintainability requirements define how easy the system must be to modify, update, and troubleshoot.

### 7.1 Code Quality

| NFR ID | Requirement | Detail | Priority |
|---|---|---|---|
| MAINT-001 | Coding standards | All code must conform to a defined and consistently applied coding standard. | Must Have |
| MAINT-002 | Code documentation | All non-trivial functions and complex business logic must include inline comments explaining their purpose and behaviour. | Must Have |
| MAINT-003 | Code modularisation | Business logic must be separated from presentation logic. | Must Have |
| MAINT-004 | Dependency management | All third-party dependencies must be managed through a package manager and documented. Outdated dependencies with known security vulnerabilities must not be used. | Must Have |
| MAINT-005 | Version control | All application code must be maintained in a version control system (Git). | Must Have |
| MAINT-006 | Environment configuration | All environment-specific configuration (database connection strings, API keys, etc.) must be stored in environment variables or a configuration management system, not hard-coded in the application code. | Must Have |

### 7.2 Deployment and Update Mechanisms

| NFR ID | Requirement | Detail | Priority |
|---|---|---|---|
| MAINT-007 | Deployment process | Deployment of updates must follow a documented process. Database migrations must be automated and reversible. | Must Have |
| MAINT-008 | Zero-downtime deployment | Updates must be deployable with zero or minimal downtime (maximum 5 minutes per update). | Should Have |
| MAINT-009 | Rollback capability | It must be possible to roll back any deployment to the previous version within 30 minutes. | Must Have |
| MAINT-010 | Database migrations | All database schema changes must be managed through versioned migration scripts. | Must Have |
| MAINT-011 | Staged deployment | Updates must be deployed to a staging environment for testing before deployment to production. | Must Have |

### 7.3 Technical Documentation

| NFR ID | Requirement | Detail | Priority |
|---|---|---|---|
| MAINT-012 | API documentation | All API endpoints must be documented including: endpoint URL, HTTP method, request parameters, request body schema, response schema, authentication requirements, and example requests/responses. | Must Have |
| MAINT-013 | Database documentation | The database schema must be documented including all tables, columns, data types, relationships, and indexes. | Must Have |
| MAINT-014 | Infrastructure documentation | The hosting environment configuration must be documented. | Must Have |
| MAINT-015 | Change log | A change log must be maintained documenting all changes made in each version of the application. | Must Have |

---

## 8. Compatibility Requirements

### 8.1 Operating System Compatibility

| NFR ID | Requirement | Detail | Priority |
|---|---|---|---|
| COMP-001 | Windows compatibility | The application must function correctly in Chrome on Windows 10 and Windows 11. | Must Have |
| COMP-002 | macOS compatibility | The application must function correctly in Chrome on macOS 12 (Monterey) and later. | Must Have |
| COMP-003 | Windows and macOS parity | All features must work identically on both Windows and macOS. | Must Have |

### 8.2 Screen Size and Resolution

| NFR ID | Requirement | Detail | Priority |
|---|---|---|---|
| COMP-004 | Minimum screen resolution | The application must be usable at a minimum screen resolution of 1280 x 800 pixels. | Must Have |
| COMP-005 | Recommended resolution | The application is optimised for use at 1920 x 1080 pixels. | Must Have |
| COMP-006 | 4K / high-DPI displays | The application must not appear blurry or incorrectly scaled on high-DPI (Retina / 4K) displays. | Should Have |
| COMP-007 | Dual monitor support | Users must be able to use the application on either monitor in a dual-monitor setup without issues. | Must Have |
| COMP-008 | Mobile / tablet compatibility | The application is not required to be functional on mobile phones or tablets in the current release. A desktop computer with a keyboard and mouse is assumed. | Won't Have |

### 8.3 File Format Compatibility

| NFR ID | Requirement | Detail | Priority |
|---|---|---|---|
| COMP-009 | Excel import format | The system must accept .xlsx format files for import. Legacy .xls format is not required. | Must Have |
| COMP-010 | Excel export format | All Excel exports must be in .xlsx format compatible with Microsoft Excel 2016 and later. | Must Have |
| COMP-011 | PDF compatibility | Generated PDFs must be compliant with PDF/A or at minimum PDF 1.4 and viewable in standard PDF viewers. | Must Have |
| COMP-012 | Excel version compatibility | Import templates must be compatible with Excel for Windows and Excel for Mac (both producing .xlsx format). | Must Have |

---

## 9. Data Integrity Requirements

### 9.1 Referential Integrity

| NFR ID | Requirement | Detail | Priority |
|---|---|---|---|
| INT-001 | Foreign key constraints | The database must enforce referential integrity through foreign key constraints. Orphaned records must not be permitted. | Must Have |
| INT-002 | Cascade rules | Appropriate cascade rules must be defined for all foreign key relationships. For soft-delete operations, cascades must be handled at the application level rather than database level. | Must Have |
| INT-003 | Unique constraints | Unique constraints must be enforced at the database level for all fields requiring uniqueness (e.g., email addresses, project quote numbers, door numbers within a project). | Must Have |
| INT-004 | Not-null constraints | Fields that must always have a value must be enforced as NOT NULL at the database level. | Must Have |
| INT-005 | Data type enforcement | Appropriate data types must be used for all database columns (e.g., decimal for prices, integer for quantities, datetime for timestamps). | Must Have |

### 9.2 Soft Delete Integrity

| NFR ID | Requirement | Detail | Priority |
|---|---|---|---|
| INT-006 | Soft delete implementation | All major records must implement soft delete (deleted_at, deleted_by fields). Hard deletes are only permitted for trash cleanup by Admins and for specific reference data records that have no dependent data. | Must Have |
| INT-007 | Soft delete filtering | All application queries must filter out soft-deleted records by default. Deleted records must only appear in the Trash view. | Must Have |
| INT-008 | Cascade soft delete | When a parent record is soft-deleted, all dependent child records must also be soft-deleted in the same operation. | Must Have |
| INT-009 | Restore integrity | When a record is restored from the Trash, the system must check for conflicts (e.g., a restored door number that has been reused by another door) and alert the user before proceeding. | Must Have |

### 9.3 Audit Trail Integrity

| NFR ID | Requirement | Detail | Priority |
|---|---|---|---|
| INT-010 | Immutable audit trail | Revision log entries must be immutable. No application code path or user action must be permitted to modify or delete revision log records. | Must Have |
| INT-011 | Audit trail completeness | Every Create, Update, and Delete operation on all significant data entities must generate a corresponding revision log entry. No data-modifying operation must be permitted to bypass the revision log. | Must Have |
| INT-012 | Audit trail attribution | Every revision log entry must accurately record the identity of the user who performed the action. The user ID must be taken from the authenticated session context, not from any user-supplied input. | Must Have |
| INT-013 | Audit trail timestamps | All revision log timestamps must be stored in UTC to avoid ambiguity with daylight saving time changes. Display timestamps may be converted to Australian Eastern Time for user presentation. | Must Have |

### 9.4 Calculation Integrity

| NFR ID | Requirement | Detail | Priority |
|---|---|---|---|
| INT-014 | Price calculations | All price calculations (line totals, BOQ totals, etc.) must be calculated from the stored cost and sell price data. Stored calculation results (where used for performance) must be kept synchronised with the source data. | Must Have |
| INT-015 | Decimal precision | All monetary values must be stored as decimal numbers with a minimum of 4 decimal places in the database to prevent rounding errors in calculations. Display values may be rounded to 2 decimal places. | Must Have |
| INT-016 | Quantity integrity | Quantities must be non-negative numbers. The system must enforce this at both the application validation and database constraint levels. | Must Have |

---

## 10. Support and Serviceability Requirements

### 10.1 Support Ticket System

| NFR ID | Requirement | Detail | Priority |
|---|---|---|---|
| SERV-001 | Support ticket submission | Users must be able to submit support tickets from within the application without leaving the platform. | Must Have |
| SERV-002 | Support ticket acknowledgement | Users must receive an acknowledgement notification within 15 minutes of submitting a support ticket (automated acknowledgement). | Must Have |
| SERV-003 | Support response time - Critical | Human response to Critical priority tickets within 2 business hours. | Should Have |
| SERV-004 | Support response time - High | Human response to High priority tickets within 4 business hours. | Should Have |
| SERV-005 | Support response time - Medium | Human response to Medium priority tickets within 1 business day. | Should Have |
| SERV-006 | Support response time - Low | Human response to Low priority tickets within 3 business days. | Should Have |

### 10.2 Live Chat

| NFR ID | Requirement | Detail | Priority |
|---|---|---|---|
| SERV-007 | Live chat widget | The application must embed a live chat widget accessible from all pages for real-time support. | Should Have |
| SERV-008 | Live chat availability | Live chat support should be available during business hours (Monday to Friday, 08:00 to 17:00 AEST). | Should Have |
| SERV-009 | Chat history | Chat history must be retained and accessible to both the user and the support team. | Could Have |

### 10.3 System Monitoring

| NFR ID | Requirement | Detail | Priority |
|---|---|---|---|
| SERV-010 | Uptime monitoring | The application must be continuously monitored for availability. Alerts must be sent immediately upon detection of downtime. | Must Have |
| SERV-011 | Performance monitoring | Key performance metrics (response times, error rates, database query times) must be continuously monitored. | Should Have |
| SERV-012 | Error alerting | Critical application errors must trigger automated alerts to the operations team. | Must Have |
| SERV-013 | Health check endpoint | The application must expose a health check endpoint that returns a summary of system health. | Should Have |

### 10.4 Logging

| NFR ID | Requirement | Detail | Priority |
|---|---|---|---|
| SERV-014 | Application error logging | All application errors must be logged with: timestamp, severity, error message, stack trace, user context, and request context. | Must Have |
| SERV-015 | Access logging | All HTTP requests must be logged with: timestamp, user ID (if authenticated), IP address, HTTP method, URL, response status code, and response time. | Must Have |
| SERV-016 | Log retention | Application logs must be retained for a minimum of 90 days. Security logs for a minimum of 12 months. | Must Have |
| SERV-017 | Log searchability | Logs must be stored in a format that can be queried and filtered (e.g., centralised log management system). | Should Have |

---

## 11. Legal and Regulatory Compliance Requirements

### 11.1 Australian Privacy Act Compliance

| NFR ID | Requirement | Detail | Priority |
|---|---|---|---|
| LEGAL-001 | Privacy Policy | The application must have a Privacy Policy that complies with the Australian Privacy Act 1988 and the Australian Privacy Principles. | Must Have |
| LEGAL-002 | Data collection limitation | The system must only collect personal information that is necessary for its stated purpose. | Must Have |
| LEGAL-003 | Data access | Users must be able to access the personal information held about them upon request. | Must Have |
| LEGAL-004 | Data correction | Users must be able to correct inaccurate personal information held about them. | Must Have |
| LEGAL-005 | Data deletion | The system must support deletion of a user's personal information upon request (right to erasure), subject to legal obligations to retain certain records. | Should Have |
| LEGAL-006 | Data breach notification | A documented process must exist for notifying affected individuals and the Office of the Australian Information Commissioner in the event of an eligible data breach. | Must Have |
| LEGAL-007 | Data storage location | User personal data must be stored on servers physically located in Australia. | Should Have |

### 11.2 Financial Data Compliance

| NFR ID | Requirement | Detail | Priority |
|---|---|---|---|
| LEGAL-008 | Currency | All monetary values must be in Australian Dollars (AUD). | Must Have |
| LEGAL-009 | GST | The system must correctly handle GST where applicable. | Should Have |
| LEGAL-010 | Financial record retention | Financial data (purchase orders, pricing) must be retained in accordance with Australian taxation record-keeping requirements (minimum 5 years). | Must Have |

---

## 12. Internationalisation and Localisation Requirements

| NFR ID | Requirement | Detail | Priority |
|---|---|---|---|
| I18N-001 | Date format | Dates must be displayed in Australian format (DD/MM/YYYY) throughout the application. | Must Have |
| I18N-002 | Time format | Times must be displayed in Australian Eastern Time (AEST / AEDT) in the user interface, even though they are stored in UTC. | Must Have |
| I18N-003 | Currency format | Monetary values must be formatted as Australian currency ($X,XXX.XX). | Must Have |
| I18N-004 | Phone number format | Phone number fields must accept Australian phone number formats including: (02) XXXX XXXX (landline) and 04XX XXX XXX (mobile). | Must Have |
| I18N-005 | Language | The application is English-language only. Australian English spelling conventions must be used throughout. | Must Have |
| I18N-006 | Postcode format | Postcode fields must accept 4-digit Australian postcode format. | Must Have |

---

## 13. Operational Requirements

### 13.1 Environment Strategy

| NFR ID | Requirement | Detail | Priority |
|---|---|---|---|
| OPS-001 | Development environment | A dedicated development environment must be maintained for active development work. | Must Have |
| OPS-002 | Staging environment | A staging environment that mirrors the production environment must be maintained for testing before production deployment. | Must Have |
| OPS-003 | Production environment | The production environment must be separate from development and staging. | Must Have |
| OPS-004 | Environment parity | The staging environment must be as close to the production environment as possible in terms of configuration, software versions, and (anonymised) data volume. | Should Have |

### 13.2 Configuration Management

| NFR ID | Requirement | Detail | Priority |
|---|---|---|---|
| OPS-005 | Environment configuration | All environment-specific configuration must be managed through environment variables or a secrets management system. No secrets in code repositories. | Must Have |
| OPS-006 | Configuration change control | Changes to production configuration must follow a documented change control process. | Must Have |

---

## 14. NFR Summary Table

| NFR ID | Category | Requirement Summary | Priority |
|---|---|---|---|
| PERF-001 | Performance | Login page load < 2 seconds | Must Have |
| PERF-005 | Performance | Schedule grid load (100 doors) < 4 seconds | Must Have |
| PERF-006 | Performance | Schedule grid load (500 doors) < 10 seconds | Must Have |
| PERF-011 | Performance | BOQ report generation < 10 seconds | Must Have |
| PERF-021 | Performance | 10 concurrent users with no degradation | Must Have |
| SEC-001 | Security | Passwords stored with bcrypt | Must Have |
| SEC-003 | Security | Account lockout after 5 failed attempts | Must Have |
| SEC-005 | Security | Session tokens in HttpOnly cookies | Must Have |
| SEC-010 | Security | CSRF protection on all state-changing requests | Must Have |
| SEC-011 | Security | Server-side role enforcement on all endpoints | Must Have |
| SEC-017 | Security | HTTPS enforced; HTTP redirected | Must Have |
| SEC-026 | Security | Parameterised queries for all database access | Must Have |
| REL-001 | Reliability | 99.5% availability during business hours | Must Have |
| REL-006 | Reliability | Daily database backups | Must Have |
| REL-011 | Reliability | RPO of 24 hours | Must Have |
| REL-012 | Reliability | RTO of 8 business hours | Must Have |
| USE-001 | Usability | Full Chrome support (current and -1 version) | Must Have |
| USE-014 | Usability | Confirmation required for destructive actions | Must Have |
| USE-021 | Usability | Basic proficiency achievable in 4 hours training | Must Have |
| SCALE-001 | Scalability | Support up to 1,000 active projects | Must Have |
| SCALE-002 | Scalability | Support up to 500 doors per project | Must Have |
| MAINT-005 | Maintainability | All code in version control (Git) | Must Have |
| MAINT-011 | Maintainability | Staged deployment with staging environment | Must Have |
| COMP-001 | Compatibility | Chrome on Windows 10 and 11 | Must Have |
| COMP-002 | Compatibility | Chrome on macOS 12 and later | Must Have |
| INT-001 | Data Integrity | Database foreign key constraints enforced | Must Have |
| INT-010 | Data Integrity | Immutable audit trail (revision log) | Must Have |
| INT-011 | Data Integrity | 100% audit trail coverage of all data changes | Must Have |
| SERV-001 | Support | Support ticket system embedded in application | Must Have |
| SERV-010 | Support | Continuous uptime monitoring with alerts | Must Have |
| LEGAL-001 | Legal | Privacy Policy compliant with Australian Privacy Act | Must Have |
| LEGAL-008 | Legal | All monetary values in AUD | Must Have |
| I18N-001 | Localisation | Dates in DD/MM/YYYY format | Must Have |
| I18N-002 | Localisation | Times in Australian Eastern Time | Must Have |
