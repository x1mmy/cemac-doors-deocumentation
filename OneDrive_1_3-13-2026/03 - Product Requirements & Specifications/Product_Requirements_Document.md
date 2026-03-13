# Product Requirements Document
## Building App - Cemac Doors and Hardware
### Bespoke Door Scheduling and Hardware Management Application

---

## Table of Contents

1. [Product Vision](#1-product-vision)
2. [Product Goals and Objectives](#2-product-goals-and-objectives)
3. [Stakeholders and User Personas](#3-stakeholders-and-user-personas)
4. [Market and Industry Context](#4-market-and-industry-context)
5. [Scope and Boundaries](#5-scope-and-boundaries)
6. [Core Requirements by Module](#6-core-requirements-by-module)
7. [Priority Classification Framework](#7-priority-classification-framework)
8. [Detailed Module Requirements](#8-detailed-module-requirements)
9. [Integration Requirements](#9-integration-requirements)
10. [Reporting Requirements](#10-reporting-requirements)
11. [Data Migration Requirements](#11-data-migration-requirements)
12. [Compliance and Regulatory Requirements](#12-compliance-and-regulatory-requirements)
13. [Constraints and Assumptions](#13-constraints-and-assumptions)
14. [Glossary](#14-glossary)

---

## 1. Product Vision

### 1.1 Vision Statement

The Building App is a bespoke, web-based door scheduling and hardware management platform purpose-built for Cemac Doors and Hardware and the broader Australian construction industry. The platform exists to replace fragmented, error-prone manual workflows - historically reliant on Microsoft Excel spreadsheets and a legacy desktop application known as "Door Detailer" - with a centralised, intelligent, and role-aware system that manages the complete lifecycle of door and hardware supply from initial project estimation through to final supply confirmation and project close-out.

The vision is to deliver a single source of truth for every project undertaken by Cemac Doors and Hardware: a platform where estimators can rapidly build complex door and hardware schedules, project managers can track supply and variations in real time, and administrators can maintain the integrity of the system's reference data, users, and company configuration. The platform must be powerful enough to handle projects involving hundreds of doors with complex hardware assemblies, yet intuitive enough that specialist staff can be trained within a short period.

### 1.2 Problem Statement

Prior to the development of the Building App, Cemac Doors and Hardware managed its project workflows through a combination of the following tools and methods:

- **Microsoft Excel spreadsheets**: Used for door schedules, hardware lists, bill of quantities calculations, and purchase order tracking. These spreadsheets were manually maintained, version-controlled informally, and highly susceptible to human error. Duplication of data across multiple files was commonplace, and the lack of referential integrity meant that changes to one spreadsheet were frequently not reflected in related documents.

- **Legacy "Door Detailer" desktop application**: A standalone desktop programme that provided some structured scheduling capability but lacked web-based access, multi-user support, role-based permissions, and integration with modern reporting formats. The application could not be accessed remotely and required manual installation and maintenance on individual workstations.

- **Manual purchase order preparation**: Purchase orders were prepared by hand or through spreadsheet templates, requiring staff to manually cross-reference door schedules and hardware lists to compile orders per supplier. This process was time-consuming and introduced frequent errors.

- **Disconnected supply tracking**: The tracking of what hardware had been supplied against what was ordered was managed through informal means, creating significant risk of over-ordering, under-ordering, and disputes with suppliers and clients.

- **No audit trail**: Changes to project data - including price variations, quantity changes, and door specification amendments - were not systematically recorded, making it impossible to reconstruct the history of a project or resolve disputes objectively.

The cumulative effect of these deficiencies was increased staff time on administrative tasks, elevated risk of errors in estimates and orders, reduced responsiveness to client queries, and an inability to scale operations without a proportional increase in administrative overhead.

### 1.3 Proposed Solution

The Building App addresses these deficiencies through the following capabilities:

- A centralised, web-based platform accessible from any modern browser, eliminating the need for desktop installation and enabling remote access.
- A structured project management framework where every project is assigned a unique identifier, assigned to responsible staff, and progressed through a defined lifecycle from Quote to active Project.
- A sophisticated two-dimensional schedule grid where doors form the rows and hardware items form the columns, enabling complex many-to-many relationships between doors and hardware to be managed with precision.
- Automated generation of purchase orders per supplier, drawing directly from the schedule data without manual re-entry.
- A supply tracking module that records deliveries against purchase orders, providing real-time visibility of what has been received and what is outstanding.
- A comprehensive reporting suite including Bill of Quantities and DXD reports in multiple variants, enabling rapid generation of documents for clients, architects, and internal use.
- A variation management module that records all changes to the schedule with a full audit trail.
- A revision log that captures all data changes at the field level, providing a complete history of every project.
- A master keying module for managing key schedules across complex projects.
- A role-based access control system that ensures staff see and can act upon only the data and functions appropriate to their role.

---

## 2. Product Goals and Objectives

### 2.1 Primary Business Goals

**Goal 1: Eliminate reliance on manual spreadsheet workflows**
The Building App must replace all Excel-based door scheduling, hardware listing, purchase order preparation, and supply tracking workflows currently performed by Cemac staff. The application must handle all data that was previously managed in spreadsheets, and staff must be able to perform all equivalent tasks - with greater speed and accuracy - within the application.

**Goal 2: Reduce time spent on administrative and data-entry tasks**
By centralising data and automating calculations, report generation, and purchase order compilation, the application must demonstrably reduce the time staff spend on repetitive administrative tasks. Estimators in particular must be able to produce complete door and hardware schedules significantly faster than was possible with the previous Excel-based method.

**Goal 3: Improve data accuracy and integrity**
The application must enforce referential integrity, prevent common data-entry errors through validation, and ensure that changes to shared reference data (such as product prices and supplier information) are immediately reflected across all affected projects and reports.

**Goal 4: Provide a complete audit trail for all project changes**
Every change to every project must be recorded in the revision log with a timestamp, the identity of the user who made the change, and the nature of the change. This audit trail must be immutable and accessible to authorised users at any time.

**Goal 5: Enable scalable growth**
The platform must be architected to support growth in the number of projects, clients, staff, and suppliers managed by Cemac Doors and Hardware, without requiring significant re-engineering. The system must support multiple companies in future iterations if required.

**Goal 6: Support the complete supply chain lifecycle**
From the first line of a door schedule to the final supply confirmation, the application must support every step of the process, providing staff with the tools they need at every stage without requiring them to leave the platform or resort to external tools.

### 2.2 Measurable Success Criteria

- Estimators can build a complete door and hardware schedule for a 50-door project within a single working session.
- Purchase orders can be generated for all suppliers on a project within five minutes of the schedule being finalised.
- All project reports (BOQ, DXD, etc.) can be generated and exported within two minutes.
- The revision log captures 100% of all data changes with no gaps or omissions.
- The system maintains availability of 99.5% or better during business hours.
- Staff training time for new users is reduced to no more than two days for basic proficiency.

---

## 3. Stakeholders and User Personas

### 3.1 Internal Stakeholders

- **Ali Tawfiek** - General Manager and primary system administrator. Responsible for final approval of all system capabilities and access to all administrative functions.
- **Adam Sultan** - Administrator. Responsible for day-to-day system administration and user management.
- **George Phillips** - Key user involved in project management and scheduling.
- **John Assaf** - Key user involved in project operations.
- **David Farr** - Estimator. Primary user of the scheduling and BOQ reporting modules.
- **Hassan Jamal** - Project Manager. Primary user of the project management, supply, and variation modules.
- **Jason Prasad** - Estimator. Regular user of all scheduling and reporting functions.
- **John Pearson** - Project Manager. Regular user of project management and supply modules.

### 3.2 User Personas

#### Persona 1: The Administrator / General Manager

**Representative user**: Ali Tawfiek

**Background**: The Administrator is a senior member of staff with oversight of the entire business operation. They have deep knowledge of the door and hardware industry and understand both the commercial and operational dimensions of project management. They are comfortable with technology but are not a developer or IT specialist.

**Goals**:
- Maintain complete oversight of all projects across the business.
- Manage users, roles, and access permissions.
- Configure system reference data including suppliers, product lists, company information, and project defaults.
- Access all reports and project data regardless of their personal assignment to projects.
- Monitor the health and completeness of the project portfolio.
- Resolve disputes or investigate discrepancies using audit trail data.

**Pain points with previous system**:
- Could not see all projects in a single view; data was scattered across multiple Excel files saved in different locations.
- Could not determine who had made changes to a spreadsheet or when.
- Had to manually compile summary reports by aggregating data from multiple files.
- Had no ability to enforce consistent data standards or product pricing across projects.

**Technical proficiency**: Moderate. Comfortable with web applications, email, and Microsoft Office. Does not require simplified interfaces but appreciates clear navigation and logical organisation.

**Frequency of use**: Daily.

**Key requirements**:
- Full access to the Admin Console for system configuration.
- Ability to view and edit any project regardless of project assignment.
- Access to all reports across all projects.
- Ability to manage user accounts, reset passwords, and modify role assignments.
- Ability to configure company-level settings including branding, contact details, and default preferences.
- Access to the revision log for any project.
- Ability to restore items from the Trash.

---

#### Persona 2: The Estimator

**Representative users**: David Farr, Jason Prasad

**Background**: The Estimator is a specialist role responsible for preparing accurate and comprehensive door and hardware schedules for projects at the quoting stage. Estimators have detailed technical knowledge of doors, hardware specifications, fire rating requirements, accessibility standards, and supplier product ranges. They work under time pressure to produce quotes before deadlines and frequently manage multiple concurrent projects.

**Goals**:
- Rapidly build detailed door and hardware schedules from project drawings and specifications.
- Ensure all hardware items are correctly assigned to the appropriate doors.
- Generate accurate Bill of Quantities and DXD reports for submission to clients and architects.
- Maintain up-to-date pricing information for all hardware items.
- Import data from Excel templates when project data is provided in that format.
- Duplicate and modify schedules efficiently when similar projects arise.

**Pain points with previous system**:
- Building a schedule in Excel was slow and error-prone; rows and columns had to be manually managed.
- Pricing had to be looked up and entered manually; there was no product database.
- Generating a BOQ required manual aggregation of data from the schedule spreadsheet.
- Importing data from other sources required extensive manual reformatting.
- Making bulk changes (e.g., updating the price of a hardware item across all doors) required finding every instance in the spreadsheet and changing it individually.

**Technical proficiency**: Moderate to high. Highly proficient with Excel. Comfortable with web applications. May have some resistance to change from familiar Excel workflows.

**Frequency of use**: Daily, often for extended sessions of several hours.

**Key requirements**:
- Fast, intuitive schedule grid that allows rapid entry and editing of door and hardware data.
- Product list integration so that hardware items can be selected from a database rather than entered manually.
- Bulk editing capabilities for hardware prices and quantities.
- Excel template import capability to allow data to be brought in from external sources.
- Instant report generation with appropriate output formats (PDF, Excel).
- Ability to duplicate doors and hardware items within the schedule.
- Clear visual differentiation between cost and sell pricing.
- Access to all projects assigned to them.

---

#### Persona 3: The Project Manager

**Representative users**: Hassan Jamal, John Pearson

**Background**: The Project Manager takes over from the Estimator once a quote is converted to an active project. They are responsible for the operational delivery of the project: placing purchase orders with suppliers, tracking supply deliveries, managing variations to the schedule, and communicating with clients and architects. They have strong organisational skills and need real-time visibility of project status.

**Goals**:
- Monitor the status of all purchase orders across their projects.
- Track what hardware has been supplied and what is outstanding.
- Record and manage variations to the door and hardware schedule.
- Generate and distribute reports to clients, architects, and the project team.
- Identify and resolve supply shortfalls before they impact site installation.
- Manage the master keying schedule for projects with complex key systems.

**Pain points with previous system**:
- Supply tracking was done informally; there was no systematic record of what had been delivered.
- Variations were recorded in an ad hoc manner; the history of changes to a project was difficult to reconstruct.
- Purchase orders had to be manually compiled and typed; there was significant risk of items being missed.
- There was no way to quickly see the overall status of a project without manually reviewing multiple spreadsheets.

**Technical proficiency**: Moderate. Comfortable with web applications and general business software.

**Frequency of use**: Daily.

**Key requirements**:
- Clear project dashboard showing the status of all assigned projects.
- Purchase order module that generates orders automatically from the schedule.
- Supply tracking module with clear indicators of delivered vs. outstanding items.
- Variation management with audit trail.
- Master keying schedule management.
- Access to all project reports.
- Notification system for important events (e.g., new assignments, overdue items).

---

#### Persona 4: Warehouse Staff (Future Consideration)

**Background**: Warehouse staff are responsible for receiving hardware deliveries, storing hardware, and preparing goods for dispatch to site. While not primary users of the current release, their needs have been considered in the design of the supply module.

**Goals**:
- Record hardware items as they are received against purchase orders.
- Identify discrepancies between what was ordered and what was delivered.
- Confirm that all items for a project have been received before dispatch.

**Key requirements (future)**:
- Simple, mobile-friendly interface for recording supply against purchase orders.
- Barcode or serial number scanning capability.
- Clear visual indicators of project supply completeness.

---

#### Persona 5: Site Installers (Future Consideration)

**Background**: Site installers are responsible for physically installing doors and hardware on construction sites. Their information needs are primarily related to the door schedule and hardware specifications.

**Goals**:
- Access door specifications and hardware lists for their assigned project.
- Confirm installation completeness.

**Key requirements (future)**:
- Read-only access to project schedules and reports.
- Mobile-optimised view of door and hardware data.

---

## 4. Market and Industry Context

### 4.1 Industry Overview

The Australian construction industry is one of the largest sectors of the national economy, encompassing residential, commercial, industrial, and infrastructure projects. Within this broader industry, the door and hardware supply sector is a specialised discipline that requires detailed technical knowledge of building codes, fire safety regulations, accessibility standards, and security requirements.

Doors and hardware in commercial construction projects are complex assemblies. A single door leaf may require numerous hardware components: hinges, locks, closers, seals, threshold plates, signage, and access control fittings. The correct selection and specification of these components requires expertise in:

- Australian Standards applicable to fire doors, accessibility, and security.
- Product ranges from multiple suppliers and their compatibility with each other.
- Project-specific requirements specified by architects and building surveyors.
- Cost management and value engineering.

### 4.2 Competitive Landscape

The tools available to the Australian door and hardware industry prior to this development included:

- **Generic spreadsheet software (Microsoft Excel)**: The most common tool in use, universally understood but fundamentally unsuited to the complexity of door and hardware scheduling.
- **Legacy desktop applications**: Including the "Door Detailer" application previously used by Cemac, which provided some structured scheduling capability but was not web-based, had no multi-user support, and was no longer being maintained or developed.
- **Generic project management tools**: Such as Microsoft Project or Asana, which were not configured for the specific domain of door and hardware scheduling and could not generate industry-specific reports.
- **ERP systems**: Enterprise resource planning systems that, while powerful, were not cost-effective for a specialist supplier of Cemac's size and lacked the domain-specific features required.

No purpose-built, web-based door scheduling and hardware management application designed for the Australian market and the specific workflow of a door and hardware supplier was identified as being commercially available at the time of development.

### 4.3 Regulatory Context

The Building App operates in a regulatory environment that includes:

- **National Construction Code (NCC) / Building Code of Australia (BCA)**: Sets requirements for fire doors, accessible hardware, and building egress that directly influence door and hardware specifications.
- **Australian Standards**: Including AS 1905 (fire door sets), AS 1428 (accessibility), and various standards for locking hardware.
- **Australian Privacy Act 1988**: Governs the handling of personal information, relevant to user data stored within the system.
- **Australian Consumer Law**: Relevant to commercial dealings with clients and suppliers.

---

## 5. Scope and Boundaries

### 5.1 In Scope for Current Release

The current release of the Building App encompasses all 25 modules described in this document. These modules cover the complete workflow from initial project setup through to final supply confirmation and project close-out.

### 5.2 Out of Scope for Current Release

The following capabilities have been considered but are explicitly excluded from the current release:

- **Mobile application (iOS/Android)**: The current release is a web application optimised for desktop use in Chrome. A mobile application is considered for future development.
- **Barcode/QR code scanning for supply receipt**: Manual entry is required in the current release; automated scanning is a future consideration.
- **Integration with external accounting systems**: The application does not integrate with MYOB, Xero, or other accounting platforms in the current release.
- **Integration with supplier catalogues or pricing feeds**: Product prices must be manually maintained within the application.
- **Electronic Data Interchange (EDI) with suppliers**: Purchase orders are generated as documents for manual transmission; automated EDI is a future consideration.
- **Client portal**: Clients cannot access the application directly; reports are generated and distributed by Cemac staff.
- **Multi-company support**: The current release is configured for Cemac Doors and Hardware as a single company; multi-company architecture is considered for future development.
- **Native mobile notifications**: The notification system operates within the web application; native push notifications are out of scope.

### 5.3 Module List

The Building App comprises 25 distinct modules:

1. Login
2. Dashboard
3. User Profile
4. My Projects
5. Company
6. Notifications
7. Preferences
8. Technical Support
9. Admin Console (with 9 sub-sections)
10. Project Dashboard
11. New Projects / Job Info (with 6 sub-sections)
12. Schedule Layout
13. Schedule Actions - Doors (with 15 sub-actions)
14. Schedule Actions - Hardware (with 12 sub-actions)
15. Full Schedule Import
16. Variations Tab
17. Product List
18. Purchase Orders
19. Supply (with 14 report types)
20. Master Keying
21. Project Report (with 16 sub-reports)
22. Revision Log
23. Trash
24. General Notes

---

## 6. Core Requirements by Module

### 6.1 Priority Classification

All requirements in this document are classified using the MoSCoW framework:

- **Must Have**: Non-negotiable requirements. The product cannot be considered complete or usable without these. These form the minimum viable product.
- **Should Have**: Important requirements that add significant value. The product will be significantly compromised without these, but could function.
- **Could Have**: Desirable requirements that enhance the user experience but are not critical. These are included if time and budget permit.
- **Won't Have (this release)**: Explicitly excluded from the current release. Documented here to manage expectations and inform future planning.

---

## 7. Priority Classification Framework

### 7.1 MoSCoW Priority Table

| Priority Level | Definition | Consequence if Absent |
|---|---|---|
| Must Have | Core capability without which the product fails to meet its purpose | Product is not usable for its intended purpose |
| Should Have | Significant value-add that strongly complements Must Have features | Significant workflow gaps; workarounds required |
| Could Have | Desirable enhancements that improve efficiency or experience | Minor inconvenience; manual workarounds feasible |
| Won't Have | Out of scope for current release | No immediate impact; addressed in future releases |

---

## 8. Detailed Module Requirements

### Module 1: Login

#### 8.1.1 Description
The Login module is the entry point to the Building App. It authenticates users, establishes their session, and routes them to the appropriate landing page based on their role. The Login module is the first interaction every user has with the system and must be reliable, secure, and accessible.

#### 8.1.2 Functional Requirements

| Req ID | Requirement | Priority |
|---|---|---|
| LOG-001 | The system shall present a login form with username/email and password fields | Must Have |
| LOG-002 | The system shall authenticate users against the stored credentials database | Must Have |
| LOG-003 | The system shall display a clear error message for invalid credentials without revealing whether the username or password was incorrect | Must Have |
| LOG-004 | The system shall lock an account after a configurable number of consecutive failed login attempts | Should Have |
| LOG-005 | The system shall provide a "Remember Me" option that maintains the session across browser restarts | Should Have |
| LOG-006 | The system shall provide a "Forgot Password" / password reset flow via email | Must Have |
| LOG-007 | The system shall enforce HTTPS for all login page interactions | Must Have |
| LOG-008 | The system shall redirect authenticated users to the Dashboard upon successful login | Must Have |
| LOG-009 | The system shall record all login attempts (successful and failed) in the audit log | Should Have |
| LOG-010 | The system shall display the company logo and branding on the login page | Could Have |
| LOG-011 | The system shall support single-sign-on (SSO) integration | Won't Have |
| LOG-012 | The system shall provide a session timeout mechanism for inactive sessions | Must Have |
| LOG-013 | The login page shall load within 3 seconds on a standard broadband connection | Must Have |

---

### Module 2: Dashboard

#### 8.2.1 Description
The Dashboard is the primary landing page after login. It provides an at-a-glance overview of the user's current work, including recent projects, notifications, and any outstanding tasks. The Dashboard must be personalised to the logged-in user's role and project assignments.

#### 8.2.2 Functional Requirements

| Req ID | Requirement | Priority |
|---|---|---|
| DASH-001 | The Dashboard shall display a summary of projects assigned to the logged-in user | Must Have |
| DASH-002 | The Dashboard shall distinguish between projects in Quote status and Project status | Must Have |
| DASH-003 | The Dashboard shall display the most recently accessed or modified projects prominently | Should Have |
| DASH-004 | The Dashboard shall display a notification count or indicator for unread notifications | Should Have |
| DASH-005 | Administrators shall see all projects, not just those assigned to them | Must Have |
| DASH-006 | The Dashboard shall provide quick navigation links to the most common actions | Could Have |
| DASH-007 | The Dashboard shall display basic system status information (if applicable) | Could Have |
| DASH-008 | The Dashboard shall load within 4 seconds even for users with a large number of assigned projects | Must Have |
| DASH-009 | The Dashboard shall be the default page the user lands on after login | Must Have |
| DASH-010 | The Dashboard shall display the company name and branding | Should Have |

---

### Module 3: User Profile

#### 8.3.1 Description
The User Profile module allows users to view and edit their own profile information. This includes personal details, contact information, and password management. Administrators can access the profiles of all users through the Admin Console.

#### 8.3.2 Functional Requirements

| Req ID | Requirement | Priority |
|---|---|---|
| PROF-001 | Users shall be able to view their own profile information | Must Have |
| PROF-002 | Users shall be able to edit their own profile fields including: title, first name, last name, position, email, phone, department, state, country, and address fields | Must Have |
| PROF-003 | Users shall be able to change their own password, subject to current password verification | Must Have |
| PROF-004 | Users shall be able to upload a profile photograph | Could Have |
| PROF-005 | The system shall record the date the user account was created and the date the user last logged in | Should Have |
| PROF-006 | Users shall not be able to change their own role or access level | Must Have |
| PROF-007 | Users shall be able to set their notification preferences from their profile | Should Have |
| PROF-008 | The User Profile page shall display the user's current role | Must Have |
| PROF-009 | The User Profile page shall display the user's assigned projects | Should Have |
| PROF-010 | Profile fields shall be validated before saving (e.g., email format, phone number format) | Must Have |

**Profile Fields Required:**
- Title (Mr, Mrs, Ms, Dr, etc.)
- First Name
- Last Name / Surname
- Position / Job Title
- Email Address
- Phone Number
- Date of Birth (optional, for HR reference)
- Joined Date (system-generated, editable by Admin only)
- Department
- Role (Admin, Estimator, Project Manager - editable by Admin only)
- Status (Active, Inactive - editable by Admin only)
- State
- Country
- Address Line 1
- Address Line 2
- City / Suburb
- Postcode

---

### Module 4: My Projects

#### 8.4.1 Description
The My Projects module provides users with a personalised list of projects they are assigned to. It serves as the primary navigation point for accessing project-level work. The list must be filterable, sortable, and searchable to enable efficient navigation of large project portfolios.

#### 8.4.2 Functional Requirements

| Req ID | Requirement | Priority |
|---|---|---|
| MYPROJ-001 | The My Projects page shall list all projects assigned to the logged-in user | Must Have |
| MYPROJ-002 | Administrators shall see all projects in the system | Must Have |
| MYPROJ-003 | Projects shall be displayed with: Quote Number, A Job No, H Job No, Project Name, Client, Status, and the names of assigned users | Must Have |
| MYPROJ-004 | Users shall be able to filter projects by Status (Quote / Project) | Must Have |
| MYPROJ-005 | Users shall be able to search projects by name, quote number, job number, or client name | Must Have |
| MYPROJ-006 | Users shall be able to sort the project list by any column | Should Have |
| MYPROJ-007 | Clicking on a project shall navigate to the Project Dashboard | Must Have |
| MYPROJ-008 | Administrators shall be able to create a new project from this page | Must Have |
| MYPROJ-009 | The project list shall indicate which projects have been recently modified | Could Have |
| MYPROJ-010 | The project list shall support pagination for large numbers of projects | Should Have |
| MYPROJ-011 | The project list shall display the number of doors and hardware items for each project | Could Have |

---

### Module 5: Company

#### 8.5.1 Description
The Company module allows administrators to manage company-level information, including the company name, address, contact details, logo, and other configurable settings that apply across the entire application. This module is accessible only to users with the Admin role.

#### 8.5.2 Functional Requirements

| Req ID | Requirement | Priority |
|---|---|---|
| COMP-001 | The Company module shall display and allow editing of the company name | Must Have |
| COMP-002 | The Company module shall allow editing of all company address fields | Must Have |
| COMP-003 | The Company module shall allow editing of company phone numbers and email addresses | Must Have |
| COMP-004 | The Company module shall allow upload of the company logo | Should Have |
| COMP-005 | The company logo shall appear on all system-generated reports and documents | Should Have |
| COMP-006 | Changes to company information shall be immediately reflected throughout the system | Must Have |
| COMP-007 | Only Admin-role users shall be able to access the Company module | Must Have |
| COMP-008 | The Company module shall record who made the last change and when | Should Have |

---

### Module 6: Notifications

#### 8.6.1 Description
The Notifications module provides in-application alerts for important events such as project assignments, system updates, and actions requiring user attention. Notifications keep users informed without requiring them to actively check for updates.

#### 8.6.2 Functional Requirements

| Req ID | Requirement | Priority |
|---|---|---|
| NOTIF-001 | The system shall generate a notification when a user is assigned to a project | Must Have |
| NOTIF-002 | The system shall generate a notification when a variation is recorded on a project | Should Have |
| NOTIF-003 | The system shall display an unread notification count in the navigation bar | Must Have |
| NOTIF-004 | Users shall be able to view all notifications in a dedicated notifications panel | Must Have |
| NOTIF-005 | Users shall be able to mark notifications as read | Must Have |
| NOTIF-006 | Users shall be able to mark all notifications as read in a single action | Should Have |
| NOTIF-007 | Notifications shall include a timestamp, a brief description of the event, and a link to the relevant project or record | Must Have |
| NOTIF-008 | The system shall support email notification for critical events | Could Have |
| NOTIF-009 | Users shall be able to configure their notification preferences | Could Have |
| NOTIF-010 | The system shall not spam users with excessive notifications | Must Have |

---

### Module 7: Preferences

#### 8.7.1 Description
The Preferences module allows users to configure personalised settings that affect their experience of the application. This includes display preferences, default views, and notification settings.

#### 8.7.2 Functional Requirements

| Req ID | Requirement | Priority |
|---|---|---|
| PREF-001 | Users shall be able to set their preferred default view for the project list | Could Have |
| PREF-002 | Users shall be able to configure their notification preferences | Should Have |
| PREF-003 | Users shall be able to set their preferred report output format (where applicable) | Could Have |
| PREF-004 | Preference settings shall persist across sessions | Must Have |
| PREF-005 | The Preferences module shall be accessible from the user profile menu | Must Have |

---

### Module 8: Technical Support

#### 8.8.1 Description
The Technical Support module provides users with the ability to raise support tickets, access help documentation, and communicate with the system administrator or development team about technical issues, bugs, or feature requests.

#### 8.8.2 Functional Requirements

| Req ID | Requirement | Priority |
|---|---|---|
| SUPP-001 | Users shall be able to submit a support ticket from within the application | Must Have |
| SUPP-002 | Support tickets shall capture: the user's name, email, subject, description, priority level, and any attachments | Must Have |
| SUPP-003 | The system shall send a confirmation notification to the user when a support ticket is submitted | Should Have |
| SUPP-004 | Administrators shall be able to view and manage all support tickets | Must Have |
| SUPP-005 | Support tickets shall have a status: Open, In Progress, Resolved, Closed | Should Have |
| SUPP-006 | The system shall provide a live chat widget for immediate support | Should Have |
| SUPP-007 | Help documentation shall be accessible from within the application | Could Have |
| SUPP-008 | The system shall track the history of communications on each support ticket | Should Have |

---

### Module 9: Admin Console

#### 8.9.1 Description
The Admin Console is the system administration hub, accessible exclusively to users with the Admin role. It provides full control over system configuration, user management, and reference data management. The Admin Console is organised into nine distinct sub-sections, each responsible for a specific area of system administration.

**Access Control**: Admin Console access is restricted to users with the Admin role. Estimators and Project Managers cannot access any part of the Admin Console.

#### Sub-Section 9.1: User Management

| Req ID | Requirement | Priority |
|---|---|---|
| ADMIN-USR-001 | Administrators shall be able to create new user accounts | Must Have |
| ADMIN-USR-002 | Administrators shall be able to view a list of all users with their role, status, and last login date | Must Have |
| ADMIN-USR-003 | Administrators shall be able to edit all fields on any user's profile | Must Have |
| ADMIN-USR-004 | Administrators shall be able to change a user's role | Must Have |
| ADMIN-USR-005 | Administrators shall be able to activate and deactivate user accounts | Must Have |
| ADMIN-USR-006 | Administrators shall be able to reset a user's password | Must Have |
| ADMIN-USR-007 | Administrators shall be able to assign users to projects | Must Have |
| ADMIN-USR-008 | Administrators shall be able to remove users from projects | Must Have |
| ADMIN-USR-009 | The system shall not allow deletion of user accounts that have created or modified project data; instead, accounts shall be deactivated | Should Have |
| ADMIN-USR-010 | Administrators shall be able to search and filter the user list | Should Have |

#### Sub-Section 9.2: Project Management (Admin)

| Req ID | Requirement | Priority |
|---|---|---|
| ADMIN-PROJ-001 | Administrators shall be able to view, create, edit, and delete any project | Must Have |
| ADMIN-PROJ-002 | Administrators shall be able to change the status of any project | Must Have |
| ADMIN-PROJ-003 | Administrators shall be able to assign or remove users from any project | Must Have |
| ADMIN-PROJ-004 | Administrators shall be able to archive or restore projects | Should Have |

#### Sub-Section 9.3: Supplier Management

| Req ID | Requirement | Priority |
|---|---|---|
| ADMIN-SUPP-001 | Administrators shall be able to create, edit, and deactivate supplier records | Must Have |
| ADMIN-SUPP-002 | Supplier records shall include: supplier name, contact name, email, phone, address, and account number | Must Have |
| ADMIN-SUPP-003 | Suppliers shall be selectable when adding hardware items to the product list and schedule | Must Have |
| ADMIN-SUPP-004 | Administrators shall be able to view all purchase orders raised against each supplier | Should Have |

#### Sub-Section 9.4: Architect Management

| Req ID | Requirement | Priority |
|---|---|---|
| ADMIN-ARCH-001 | Administrators shall be able to create, edit, and deactivate architect records | Must Have |
| ADMIN-ARCH-002 | Architect records shall include: firm name, contact name, email, phone, and address | Must Have |
| ADMIN-ARCH-003 | Architects shall be selectable when creating or editing a project | Must Have |

#### Sub-Section 9.5: Client Management

| Req ID | Requirement | Priority |
|---|---|---|
| ADMIN-CLIENT-001 | Administrators shall be able to create, edit, and deactivate client records | Must Have |
| ADMIN-CLIENT-002 | Client records shall include: company name, contact name, email, phone, and address | Must Have |
| ADMIN-CLIENT-003 | Clients shall be selectable when creating or editing a project | Must Have |

#### Sub-Section 9.6: Product / Hardware Catalogue Management

| Req ID | Requirement | Priority |
|---|---|---|
| ADMIN-PROD-001 | Administrators shall be able to create, edit, and deactivate product / hardware item records | Must Have |
| ADMIN-PROD-002 | Product records shall include: product code, description, supplier, cost price, sell price, unit, and category | Must Have |
| ADMIN-PROD-003 | Products shall be selectable when adding hardware to a door schedule | Must Have |
| ADMIN-PROD-004 | Administrators shall be able to perform bulk price updates on products | Should Have |
| ADMIN-PROD-005 | The system shall maintain a price history for each product | Could Have |

#### Sub-Section 9.7: System Configuration

| Req ID | Requirement | Priority |
|---|---|---|
| ADMIN-SYS-001 | Administrators shall be able to configure system-wide settings such as session timeout duration | Should Have |
| ADMIN-SYS-002 | Administrators shall be able to configure email notification settings | Should Have |
| ADMIN-SYS-003 | Administrators shall be able to manage dropdown list values used throughout the application | Must Have |
| ADMIN-SYS-004 | Administrators shall be able to configure report headers and footers | Could Have |

#### Sub-Section 9.8: Audit / Revision Log (Admin View)

| Req ID | Requirement | Priority |
|---|---|---|
| ADMIN-AUDIT-001 | Administrators shall have access to the full revision log for any project | Must Have |
| ADMIN-AUDIT-002 | The revision log shall be filterable by user, date range, project, and action type | Should Have |
| ADMIN-AUDIT-003 | The revision log shall not be editable by any user, including Administrators | Must Have |

#### Sub-Section 9.9: Support Ticket Management (Admin View)

| Req ID | Requirement | Priority |
|---|---|---|
| ADMIN-TICK-001 | Administrators shall be able to view all support tickets submitted by any user | Must Have |
| ADMIN-TICK-002 | Administrators shall be able to update the status of support tickets | Must Have |
| ADMIN-TICK-003 | Administrators shall be able to respond to support tickets | Must Have |

---

### Module 10: Project Dashboard

#### 8.10.1 Description
The Project Dashboard is the primary interface for a specific project. It provides an overview of all project details, quick access to all project modules, and a summary of key project metrics such as the number of doors, hardware items, and supply status.

#### 8.10.2 Functional Requirements

| Req ID | Requirement | Priority |
|---|---|---|
| PROJDASH-001 | The Project Dashboard shall display all Job Info fields for the project (Quote No, A Job No, H Job No, Project Name, Client, Architect, Status, etc.) | Must Have |
| PROJDASH-002 | The Project Dashboard shall display the number of doors in the schedule | Must Have |
| PROJDASH-003 | The Project Dashboard shall provide navigation links to all project modules: Schedule, Purchase Orders, Supply, Variations, Master Keying, Reports, Revision Log, General Notes | Must Have |
| PROJDASH-004 | The Project Dashboard shall display a summary of the project's supply status | Should Have |
| PROJDASH-005 | The Project Dashboard shall display the list of users assigned to the project | Should Have |
| PROJDASH-006 | The Project Dashboard shall allow quick editing of Job Info fields | Must Have |
| PROJDASH-007 | The Project Dashboard shall display any General Notes associated with the project | Should Have |
| PROJDASH-008 | The Project Dashboard shall provide a link to the Revision Log | Must Have |

---

### Module 11: New Projects / Job Info

#### 8.11.1 Description
The New Projects module enables authorised users to create new projects in the system. It captures all essential project information across six sub-sections. This data forms the foundation upon which all other project data is built.

**Sub-Section 11.1: Basic Project Information**

| Req ID | Requirement | Priority |
|---|---|---|
| JOBINFO-001 | Users shall be able to create a new project with a Quote Number | Must Have |
| JOBINFO-002 | The system shall support two job number fields: A Job No (Admin/accounting reference) and H Job No (Hardware/operational reference) | Must Have |
| JOBINFO-003 | Users shall be able to enter a Project Name | Must Have |
| JOBINFO-004 | Users shall be able to set the project Status (Quote or Project) | Must Have |
| JOBINFO-005 | Users shall be able to select a Client from the client register | Must Have |
| JOBINFO-006 | Users shall be able to select an Architect from the architect register | Must Have |
| JOBINFO-007 | Users shall be able to assign one or more users to the project via the Access field | Must Have |
| JOBINFO-008 | The system shall record the date the project was created | Must Have |
| JOBINFO-009 | The system shall record the user who created the project | Must Have |
| JOBINFO-010 | Users shall be able to edit all Job Info fields at any time | Must Have |

**Sub-Section 11.2: Project Configuration**

| Req ID | Requirement | Priority |
|---|---|---|
| JOBINFO-011 | Users shall be able to set default hardware groups or templates for the project | Could Have |
| JOBINFO-012 | Users shall be able to configure whether the project uses cost pricing, sell pricing, or both | Must Have |

**Sub-Section 11.3: Client Details**

| Req ID | Requirement | Priority |
|---|---|---|
| JOBINFO-013 | The project shall display the selected client's contact details | Must Have |
| JOBINFO-014 | Users shall be able to add project-specific client contact details that differ from the client register | Should Have |

**Sub-Section 11.4: Architect Details**

| Req ID | Requirement | Priority |
|---|---|---|
| JOBINFO-015 | The project shall display the selected architect's contact details | Must Have |
| JOBINFO-016 | Users shall be able to add project-specific architect contact details | Should Have |

**Sub-Section 11.5: Project Location and Site Details**

| Req ID | Requirement | Priority |
|---|---|---|
| JOBINFO-017 | Users shall be able to enter the project address / site address | Must Have |
| JOBINFO-018 | Users shall be able to record other site-specific details | Should Have |

**Sub-Section 11.6: Project Notes**

| Req ID | Requirement | Priority |
|---|---|---|
| JOBINFO-019 | Users shall be able to add free-text notes at the project level | Must Have |
| JOBINFO-020 | Project notes shall be timestamped and attributed to the user who wrote them | Should Have |

---

### Module 12: Schedule Layout

#### 8.12.1 Description
The Schedule Layout module provides the core interface for viewing and navigating the door and hardware schedule. The schedule is a two-dimensional grid where doors form the rows and hardware items form the columns. This is the most complex and most used component of the entire application.

| Req ID | Requirement | Priority |
|---|---|---|
| SCHED-001 | The schedule shall display doors as rows and hardware items as columns | Must Have |
| SCHED-002 | The schedule shall allow scrolling both horizontally (for hardware columns) and vertically (for door rows) | Must Have |
| SCHED-003 | The schedule shall clearly display the door number and key door attributes for each row | Must Have |
| SCHED-004 | The schedule shall clearly display the hardware item description and supplier for each column | Must Have |
| SCHED-005 | The schedule shall display the quantity assigned for each door-hardware combination at the intersection cell | Must Have |
| SCHED-006 | The schedule shall visually distinguish between cells where hardware is assigned and cells where it is not | Must Have |
| SCHED-007 | The schedule shall support a large number of rows and columns (minimum 500 doors and 200 hardware columns) efficiently | Must Have |
| SCHED-008 | The schedule shall allow users to freeze the door number column when scrolling horizontally | Should Have |
| SCHED-009 | The schedule shall allow users to freeze the hardware column headers when scrolling vertically | Should Have |
| SCHED-010 | The schedule shall provide a search or filter function to locate specific doors or hardware | Should Have |
| SCHED-011 | The schedule shall clearly indicate which doors have been marked as fire doors | Should Have |
| SCHED-012 | The schedule shall support colour coding for visual categorisation of doors or hardware groups | Could Have |

---

### Module 13: Schedule Actions - Doors

#### 8.13.1 Description
The Schedule Actions - Doors module provides all the actions that can be performed on door rows within the schedule. There are 15 distinct sub-actions available to authorised users.

**Sub-Action 13.1: Add Door**

| Req ID | Requirement | Priority |
|---|---|---|
| SCHED-DOOR-001 | Users shall be able to add a new door row to the schedule | Must Have |
| SCHED-DOOR-002 | Adding a door shall require a minimum of a door number | Must Have |
| SCHED-DOOR-003 | Door fields shall include: door number, door type, door size (width, height, thickness), fire rating, finish, frame type, and any other project-specific attributes | Must Have |
| SCHED-DOOR-004 | The system shall validate that door numbers are unique within a project | Must Have |

**Sub-Action 13.2: Edit Door**

| Req ID | Requirement | Priority |
|---|---|---|
| SCHED-DOOR-005 | Users shall be able to edit all fields of an existing door | Must Have |
| SCHED-DOOR-006 | Changes to door data shall be recorded in the revision log | Must Have |

**Sub-Action 13.3: Delete Door**

| Req ID | Requirement | Priority |
|---|---|---|
| SCHED-DOOR-007 | Users shall be able to delete a door from the schedule | Must Have |
| SCHED-DOOR-008 | Deleting a door shall also remove all hardware assignments for that door | Must Have |
| SCHED-DOOR-009 | The system shall require confirmation before deleting a door | Must Have |
| SCHED-DOOR-010 | Deleted doors shall be moved to the Trash, not permanently deleted | Must Have |

**Sub-Action 13.4: Duplicate Door**

| Req ID | Requirement | Priority |
|---|---|---|
| SCHED-DOOR-011 | Users shall be able to duplicate an existing door, including all its hardware assignments | Must Have |
| SCHED-DOOR-012 | Duplicating a door shall prompt the user to enter a new door number for the copy | Must Have |

**Sub-Action 13.5: Bulk Edit Doors**

| Req ID | Requirement | Priority |
|---|---|---|
| SCHED-DOOR-013 | Users shall be able to select multiple doors and edit a shared field across all selected doors simultaneously | Must Have |
| SCHED-DOOR-014 | Bulk edit actions shall be recorded in the revision log | Must Have |

**Sub-Action 13.6: Reorder Doors**

| Req ID | Requirement | Priority |
|---|---|---|
| SCHED-DOOR-015 | Users shall be able to change the order of doors in the schedule | Should Have |
| SCHED-DOOR-016 | Doors shall be sortable by door number or by a manual drag-and-drop order | Should Have |

**Sub-Action 13.7: Add Door Section / Group**

| Req ID | Requirement | Priority |
|---|---|---|
| SCHED-DOOR-017 | Users shall be able to group doors into sections (e.g., Level 1, Ground Floor, Zone A) | Must Have |
| SCHED-DOOR-018 | Sections shall appear as visual groupings within the schedule | Must Have |

**Sub-Action 13.8: Import Doors from Excel**

| Req ID | Requirement | Priority |
|---|---|---|
| SCHED-DOOR-019 | Users shall be able to import door data from a prescribed Excel template | Must Have |
| SCHED-DOOR-020 | The import process shall validate the data before import and report any errors | Must Have |
| SCHED-DOOR-021 | The system shall provide a downloadable Excel template for door import | Must Have |

**Sub-Action 13.9: Export Doors to Excel**

| Req ID | Requirement | Priority |
|---|---|---|
| SCHED-DOOR-022 | Users shall be able to export the door list to Excel | Should Have |

**Sub-Action 13.10: Fire Door Tag Register**

| Req ID | Requirement | Priority |
|---|---|---|
| SCHED-DOOR-023 | The system shall maintain a fire door tag register listing all fire doors in the project | Must Have |
| SCHED-DOOR-024 | The fire door tag register shall be viewable and exportable | Must Have |

**Sub-Action 13.11: View Door Hardware Summary**

| Req ID | Requirement | Priority |
|---|---|---|
| SCHED-DOOR-025 | Users shall be able to view a summary of all hardware assigned to a specific door | Must Have |

**Sub-Action 13.12: Copy Hardware Set to Door**

| Req ID | Requirement | Priority |
|---|---|---|
| SCHED-DOOR-026 | Users shall be able to copy the full hardware set from one door to another | Must Have |

**Sub-Action 13.13: Clear Hardware from Door**

| Req ID | Requirement | Priority |
|---|---|---|
| SCHED-DOOR-027 | Users shall be able to remove all hardware assignments from a specific door | Must Have |
| SCHED-DOOR-028 | The system shall require confirmation before clearing hardware from a door | Must Have |

**Sub-Action 13.14: Move Door**

| Req ID | Requirement | Priority |
|---|---|---|
| SCHED-DOOR-029 | Users shall be able to move a door to a different section within the schedule | Should Have |

**Sub-Action 13.15: Door Notes**

| Req ID | Requirement | Priority |
|---|---|---|
| SCHED-DOOR-030 | Users shall be able to add free-text notes to individual doors | Should Have |
| SCHED-DOOR-031 | Door notes shall be displayed in the schedule and included in relevant reports | Should Have |

---

### Module 14: Schedule Actions - Hardware

#### 8.14.1 Description
The Schedule Actions - Hardware module provides all the actions that can be performed on hardware columns within the schedule. There are 12 distinct sub-actions available to authorised users.

**Sub-Action 14.1: Add Hardware Item**

| Req ID | Requirement | Priority |
|---|---|---|
| SCHED-HW-001 | Users shall be able to add a new hardware item column to the schedule | Must Have |
| SCHED-HW-002 | Hardware items shall be selectable from the product list | Must Have |
| SCHED-HW-003 | Users shall be able to add hardware items not in the product list as custom entries | Should Have |
| SCHED-HW-004 | Each hardware column shall display the product code, description, supplier, cost price, and sell price | Must Have |

**Sub-Action 14.2: Edit Hardware Item**

| Req ID | Requirement | Priority |
|---|---|---|
| SCHED-HW-005 | Users shall be able to edit the details of a hardware item in the schedule | Must Have |
| SCHED-HW-006 | Editing a hardware item's price shall update all calculations across the schedule | Must Have |

**Sub-Action 14.3: Delete Hardware Item**

| Req ID | Requirement | Priority |
|---|---|---|
| SCHED-HW-007 | Users shall be able to delete a hardware column from the schedule | Must Have |
| SCHED-HW-008 | Deleting a hardware column shall remove all quantity assignments for that item across all doors | Must Have |
| SCHED-HW-009 | The system shall require confirmation before deleting a hardware column | Must Have |

**Sub-Action 14.4: Duplicate Hardware Column**

| Req ID | Requirement | Priority |
|---|---|---|
| SCHED-HW-010 | Users shall be able to duplicate a hardware column, creating a copy with all its assignments | Should Have |

**Sub-Action 14.5: Bulk Price Change**

| Req ID | Requirement | Priority |
|---|---|---|
| SCHED-HW-011 | Users shall be able to select multiple hardware items and apply a price change (by percentage or fixed amount) to all selected items simultaneously | Must Have |
| SCHED-HW-012 | Bulk price changes shall be recorded in the revision log | Must Have |

**Sub-Action 14.6: Group Hardware Items**

| Req ID | Requirement | Priority |
|---|---|---|
| SCHED-HW-013 | Users shall be able to group related hardware items into logical groups (e.g., "Locking Hardware", "Closing Hardware") | Should Have |
| SCHED-HW-014 | Groups shall appear as visual separators in the schedule | Should Have |

**Sub-Action 14.7: Reorder Hardware Columns**

| Req ID | Requirement | Priority |
|---|---|---|
| SCHED-HW-015 | Users shall be able to change the order of hardware columns in the schedule | Should Have |

**Sub-Action 14.8: Import Hardware from Excel**

| Req ID | Requirement | Priority |
|---|---|---|
| SCHED-HW-016 | Users shall be able to import hardware data from a prescribed Excel template | Must Have |
| SCHED-HW-017 | The import shall validate data before import and report errors | Must Have |

**Sub-Action 14.9: Export Hardware to Excel**

| Req ID | Requirement | Priority |
|---|---|---|
| SCHED-HW-018 | Users shall be able to export the hardware list to Excel | Should Have |

**Sub-Action 14.10: Assign Quantity to Door**

| Req ID | Requirement | Priority |
|---|---|---|
| SCHED-HW-019 | Users shall be able to enter a quantity for a hardware item against a specific door by clicking on the intersection cell | Must Have |
| SCHED-HW-020 | A quantity of zero or blank shall indicate that the hardware item is not assigned to that door | Must Have |
| SCHED-HW-021 | The system shall calculate the total quantity required for each hardware item across all doors | Must Have |

**Sub-Action 14.11: Hardware Notes**

| Req ID | Requirement | Priority |
|---|---|---|
| SCHED-HW-022 | Users shall be able to add notes to individual hardware items | Should Have |

**Sub-Action 14.12: Link Hardware to Supplier**

| Req ID | Requirement | Priority |
|---|---|---|
| SCHED-HW-023 | Each hardware item shall be linked to a supplier from the supplier register | Must Have |
| SCHED-HW-024 | The supplier linkage shall be used to group items by supplier when generating purchase orders | Must Have |

---

### Module 15: Full Schedule Import

#### 8.15.1 Description
The Full Schedule Import module allows users to import a complete project schedule, including both doors and hardware assignments, from a prescribed Excel template. This is the primary method for rapidly populating a project when data is available from an external source such as a client or architect.

| Req ID | Requirement | Priority |
|---|---|---|
| IMPORT-001 | The system shall provide a downloadable Excel template (Job Schedule template) for full schedule import | Must Have |
| IMPORT-002 | The import template shall include sheets for: Door data, Hardware data, and Hardware-to-Door assignment data | Must Have |
| IMPORT-003 | The system shall validate all data in the import file before proceeding with the import | Must Have |
| IMPORT-004 | The validation step shall identify all errors and present them to the user before import | Must Have |
| IMPORT-005 | The system shall allow the user to proceed with the import if only warnings (not errors) are present | Should Have |
| IMPORT-006 | The import shall create all doors, hardware items, and assignments in a single atomic operation | Must Have |
| IMPORT-007 | If the import fails at any point, the system shall roll back all changes and leave the project in its prior state | Must Have |
| IMPORT-008 | The import process shall handle large files (up to 500 doors and 200 hardware items) without timing out | Must Have |
| IMPORT-009 | The system shall record the import event in the revision log | Must Have |
| IMPORT-010 | The system shall display a progress indicator during import of large files | Should Have |

---

### Module 16: Variations Tab

#### 8.16.1 Description
The Variations Tab provides a structured mechanism for recording, tracking, and managing changes to the project scope, schedule, or pricing that occur after the initial schedule is established. Variations are a standard feature of the construction industry, where project scope frequently changes after the initial quote is accepted.

| Req ID | Requirement | Priority |
|---|---|---|
| VAR-001 | Users shall be able to record a variation against a project | Must Have |
| VAR-002 | Variations shall capture: variation number, description, reason for variation, affected items, cost impact, approval status, and approval date | Must Have |
| VAR-003 | Variations shall have a status: Draft, Pending Approval, Approved, Rejected | Must Have |
| VAR-004 | Authorised users shall be able to approve or reject variations | Must Have |
| VAR-005 | The system shall maintain a complete list of all variations for a project | Must Have |
| VAR-006 | Variations shall be linked to the specific doors and hardware items they affect | Must Have |
| VAR-007 | The system shall calculate the cumulative cost impact of all approved variations | Must Have |
| VAR-008 | Variations shall be reportable in the project reports | Must Have |
| VAR-009 | All variation actions shall be recorded in the revision log | Must Have |
| VAR-010 | Users shall be able to add supporting documentation to a variation (e.g., client approval email) | Could Have |

---

### Module 17: Product List

#### 8.17.1 Description
The Product List module provides a searchable, filterable catalogue of all hardware products available for use in project schedules. Products in the list are the source from which hardware items are added to the schedule.

| Req ID | Requirement | Priority |
|---|---|---|
| PROD-001 | The Product List shall display all active hardware products in the system | Must Have |
| PROD-002 | Products shall be searchable by product code, description, and supplier | Must Have |
| PROD-003 | Products shall be filterable by category and supplier | Must Have |
| PROD-004 | Administrators shall be able to add new products to the list | Must Have |
| PROD-005 | Administrators shall be able to edit existing product details | Must Have |
| PROD-006 | Administrators shall be able to deactivate products that are no longer available | Must Have |
| PROD-007 | Products shall display: product code, description, supplier, cost price, sell price, unit of measure, and category | Must Have |
| PROD-008 | The Product List shall support bulk price updates | Should Have |
| PROD-009 | The Product List shall be exportable to Excel | Could Have |
| PROD-010 | Products shall be organised by category for ease of browsing | Should Have |

---

### Module 18: Purchase Orders

#### 8.18.1 Description
The Purchase Orders module generates formal purchase orders from the project schedule. Purchase orders are grouped by supplier, capturing all hardware items sourced from that supplier for the project. Purchase orders are a critical operational document that enables the commercial relationship between Cemac and its hardware suppliers.

| Req ID | Requirement | Priority |
|---|---|---|
| PO-001 | The system shall generate a purchase order for each supplier that has hardware items in the project schedule | Must Have |
| PO-002 | Purchase orders shall be generated from the schedule data without manual re-entry of item details | Must Have |
| PO-003 | Purchase orders shall include: PO number, project name, job numbers, supplier details, a line-by-line list of items (product code, description, quantity, unit price, line total), and a grand total | Must Have |
| PO-004 | Purchase orders shall display the Cemac company details including address, phone, and email | Must Have |
| PO-005 | Purchase orders shall be exportable as PDF and/or Excel | Must Have |
| PO-006 | Purchase orders shall have a status: Draft, Sent, Received, Partially Received, Complete | Must Have |
| PO-007 | Users shall be able to manually adjust quantities on a purchase order before finalising | Should Have |
| PO-008 | The system shall record who generated each purchase order and when | Must Have |
| PO-009 | Purchase orders shall be numbered sequentially | Must Have |
| PO-010 | Users shall be able to reprint or re-export purchase orders at any time | Must Have |
| PO-011 | The system shall warn users if a purchase order has already been sent when they attempt to regenerate it | Should Have |
| PO-012 | Users shall be able to add notes or special instructions to a purchase order | Should Have |

---

### Module 19: Supply

#### 8.19.1 Description
The Supply module tracks the receipt of hardware items against purchase orders. It provides visibility of what has been delivered and what is outstanding, enabling project managers to monitor supply completeness and manage site delivery schedules.

The Supply module includes 14 distinct report types covering different views of supply data.

| Req ID | Requirement | Priority |
|---|---|---|
| SUPPLY-001 | Users shall be able to record a supply delivery event against a purchase order | Must Have |
| SUPPLY-002 | Each delivery record shall include: delivery date, supplier, items delivered, quantities, and any discrepancies | Must Have |
| SUPPLY-003 | The system shall calculate the outstanding quantity for each item (ordered quantity minus supplied quantity) | Must Have |
| SUPPLY-004 | The system shall provide a clear visual indicator of supply completeness for each project | Must Have |
| SUPPLY-005 | The system shall support partial deliveries (not all items in a PO delivered at once) | Must Have |
| SUPPLY-006 | Users shall be able to record over-delivery (more items received than ordered) | Should Have |
| SUPPLY-007 | Users shall be able to flag discrepancies (e.g., wrong product received) | Should Have |
| SUPPLY-008 | Supply data shall be linkable to specific delivery dockets and supplier invoices | Should Have |
| SUPPLY-009 | The system shall generate supply reports covering: supplied items, outstanding items, and supply by door | Must Have |
| SUPPLY-010 | All supply records shall be attributed to the user who entered them | Must Have |

**Supply Report Types (14 types):**

| Report Type | Description | Priority |
|---|---|---|
| Supply Summary | Overview of supply completeness across all purchase orders | Must Have |
| Supply by Supplier | Supply status grouped by supplier | Must Have |
| Supply by Door | Supply status for each door in the schedule | Must Have |
| Outstanding Items | All items not yet fully supplied | Must Have |
| Fully Supplied Items | All items that have been completely supplied | Must Have |
| Partial Supply Report | Items that have been partially supplied | Must Have |
| Supply Discrepancy Report | Items where the quantity received does not match the quantity ordered | Should Have |
| Delivery Docket Register | List of all delivery events recorded | Should Have |
| Supply Timeline | Supply events plotted chronologically | Could Have |
| Supply by Project Stage | Supply grouped by project stage or section | Should Have |
| Supply Cost Report | Cost value of items supplied | Should Have |
| Supply Completion Report | Percentage of project supply complete | Must Have |
| Door Readiness Report | Indicates which doors have all hardware supplied | Should Have |
| Fire Door Supply Report | Supply status for fire door hardware specifically | Should Have |

---

### Module 20: Master Keying

#### 8.20.1 Description
The Master Keying module manages key schedules for projects that include complex key systems. Master keying is a specialised aspect of door hardware where multiple locks are keyed to work with a hierarchical system of keys, enabling building owners and security managers to control access across different zones of a building.

| Req ID | Requirement | Priority |
|---|---|---|
| MK-001 | Users shall be able to create a master keying schedule for a project | Must Have |
| MK-002 | The master keying schedule shall list all keyable doors in the project | Must Have |
| MK-003 | Users shall be able to assign key codes and cylinder specifications to each door | Must Have |
| MK-004 | The schedule shall support a hierarchy of keys: Grand Master Key, Master Key, Change Key | Must Have |
| MK-005 | Users shall be able to record the key system supplier and reference numbers | Must Have |
| MK-006 | The master keying schedule shall be exportable as PDF and Excel | Must Have |
| MK-007 | Users shall be able to record key quantities required | Must Have |
| MK-008 | The system shall allow notes to be added to individual entries in the master keying schedule | Should Have |
| MK-009 | Changes to the master keying schedule shall be recorded in the revision log | Must Have |

---

### Module 21: Project Report

#### 8.21.1 Description
The Project Report module generates all formal project documents from the schedule data. It supports 16 distinct report types across multiple categories including BOQ (Bill of Quantities) reports and DXD reports, each available in multiple pricing variants.

**Report Categories and Types:**

**BOQ (Bill of Quantities) Reports:**

| Report Type | Description | Priority |
|---|---|---|
| BOQ Cost Report | Bill of Quantities showing cost (purchase) prices | Must Have |
| BOQ Sell Report | Bill of Quantities showing sell (client) prices | Must Have |
| BOQ Unpriced Report | Bill of Quantities without pricing information | Must Have |
| BOQ Combined Report | Bill of Quantities with both cost and sell prices | Must Have |

**DXD Reports:**

| Report Type | Description | Priority |
|---|---|---|
| DXD Cost Report | DXD format schedule showing cost prices | Must Have |
| DXD Sell Report | DXD format schedule showing sell prices | Must Have |
| DXD Unpriced Report | DXD format schedule without pricing | Must Have |
| DXD Combined Report | DXD format with both cost and sell prices | Must Have |

**Additional Reports:**

| Report Type | Description | Priority |
|---|---|---|
| Door Schedule Report | Full door schedule with all door attributes | Must Have |
| Hardware Schedule Report | Full hardware schedule with all item attributes | Must Have |
| Purchase Order Summary | Summary of all purchase orders for the project | Must Have |
| Supply Status Report | Overview of supply completeness | Must Have |
| Variation Summary | List of all variations with status and cost impact | Must Have |
| Master Keying Report | Full master keying schedule | Must Have |
| Fire Door Register | Register of all fire doors in the project | Must Have |
| Project Summary Report | High-level summary of all project data | Should Have |

**General Report Requirements:**

| Req ID | Requirement | Priority |
|---|---|---|
| RPT-001 | All reports shall include the company name, logo, and contact details in the header | Must Have |
| RPT-002 | All reports shall include the project name, job numbers, and client name | Must Have |
| RPT-003 | All reports shall be exportable as PDF | Must Have |
| RPT-004 | Selected reports shall be exportable as Excel | Must Have |
| RPT-005 | Reports shall be generated from the current live schedule data | Must Have |
| RPT-006 | Reports shall be generated within a maximum of 60 seconds for projects with up to 500 doors | Must Have |
| RPT-007 | Users shall be able to select which sections or doors to include in a report | Should Have |
| RPT-008 | Report page breaks shall be logically placed (e.g., not splitting a door entry across pages) | Should Have |

---

### Module 22: Revision Log

#### 8.22.1 Description
The Revision Log is an immutable audit trail of all changes made to project data. Every creation, modification, and deletion of project records is captured in the revision log with a timestamp, the identity of the responsible user, and the details of the change.

| Req ID | Requirement | Priority |
|---|---|---|
| REVLOG-001 | The revision log shall capture all Create, Read (where significant), Update, and Delete operations on project data | Must Have |
| REVLOG-002 | Each revision log entry shall record: timestamp, user, action type, record type, record identifier, field changed, old value, and new value | Must Have |
| REVLOG-003 | The revision log shall be read-only; no user shall be able to edit or delete revision log entries | Must Have |
| REVLOG-004 | Users shall be able to filter the revision log by date range, user, and action type | Should Have |
| REVLOG-005 | The revision log shall be accessible from the Project Dashboard | Must Have |
| REVLOG-006 | Administrators shall have access to revision logs for all projects | Must Have |
| REVLOG-007 | Non-admin users shall only have access to revision logs for projects they are assigned to | Must Have |
| REVLOG-008 | The revision log shall be exportable | Could Have |

---

### Module 23: Trash

#### 8.23.1 Description
The Trash module implements soft deletion for all major records in the system. When a record is deleted by a user, it is not immediately and permanently removed from the database; instead, it is moved to the Trash where it can be reviewed and, if necessary, restored.

| Req ID | Requirement | Priority |
|---|---|---|
| TRASH-001 | All deletions of significant records (doors, hardware items, projects) shall be soft deletes, moving items to Trash | Must Have |
| TRASH-002 | Trashed items shall not appear in the active application views | Must Have |
| TRASH-003 | Authorised users shall be able to view the Trash and see all deleted items | Must Have |
| TRASH-004 | Authorised users shall be able to restore items from the Trash | Must Have |
| TRASH-005 | The Trash shall display: item type, item identifier, deletion date, and the user who deleted it | Must Have |
| TRASH-006 | Administrators shall be able to permanently delete items from the Trash | Should Have |
| TRASH-007 | The system shall automatically permanently delete Trashed items after a configurable retention period | Could Have |

---

### Module 24: General Notes

#### 8.24.1 Description
The General Notes module provides a free-text note-taking facility at the project level. This allows project staff to record important information, decisions, reminders, and communications that do not fit into the structured data fields elsewhere in the application.

| Req ID | Requirement | Priority |
|---|---|---|
| NOTES-001 | Users shall be able to add free-text notes to a project | Must Have |
| NOTES-002 | Notes shall be timestamped and attributed to the user who wrote them | Must Have |
| NOTES-003 | Users shall be able to edit their own notes | Must Have |
| NOTES-004 | Administrators shall be able to edit any note | Must Have |
| NOTES-005 | Notes shall support basic text formatting | Could Have |
| NOTES-006 | Notes shall be displayed in reverse chronological order (newest first) | Should Have |
| NOTES-007 | Notes shall be searchable | Could Have |

---

## 9. Integration Requirements

### 9.1 Excel Import/Export

The application must support robust integration with Microsoft Excel through template-based import and export.

| Req ID | Requirement | Priority |
|---|---|---|
| INT-EXCEL-001 | The system shall provide downloadable Excel templates for all import functions | Must Have |
| INT-EXCEL-002 | Excel templates shall be well-structured with clear column headers and data validation | Must Have |
| INT-EXCEL-003 | The import engine shall handle .xlsx format files | Must Have |
| INT-EXCEL-004 | Export functions shall produce .xlsx format files | Must Have |
| INT-EXCEL-005 | Excel exports shall be formatted for professional presentation | Should Have |

### 9.2 Email

| Req ID | Requirement | Priority |
|---|---|---|
| INT-EMAIL-001 | The system shall send transactional emails for: password reset, account creation, notification alerts | Must Have |
| INT-EMAIL-002 | Emails shall be sent from a configured Cemac email address | Must Have |
| INT-EMAIL-003 | Email delivery shall be reliable and not classified as spam | Must Have |

### 9.3 Live Chat

| Req ID | Requirement | Priority |
|---|---|---|
| INT-CHAT-001 | The application shall embed a live chat widget for real-time support | Should Have |
| INT-CHAT-002 | The chat widget shall be accessible from all pages of the application | Should Have |

### 9.4 PDF Generation

| Req ID | Requirement | Priority |
|---|---|---|
| INT-PDF-001 | The system shall generate PDF documents for all reports and purchase orders | Must Have |
| INT-PDF-002 | PDFs shall be formatted for A4 paper, portrait or landscape as appropriate | Must Have |
| INT-PDF-003 | PDFs shall include page numbers and document metadata | Should Have |

---

## 10. Reporting Requirements

All reporting requirements are detailed in Module 21 (Project Report) and Module 19 (Supply). In summary:

- All 16 Project Report types must be implemented.
- All 14 Supply report types must be implemented (8 Must Have, 6 Should Have/Could Have).
- All reports must include consistent company branding.
- PDF export is mandatory for all reports.
- Excel export is required for selected reports.
- Report generation must complete within defined time bounds.

---

## 11. Data Migration Requirements

### 11.1 Migration from Excel

| Req ID | Requirement | Priority |
|---|---|---|
| MIGRATE-001 | The Excel import functionality shall serve as the primary data migration mechanism from the legacy Excel-based system | Must Have |
| MIGRATE-002 | Cemac shall provide existing project data in Excel format for initial population of the system | Must Have |
| MIGRATE-003 | The development team shall assist with mapping existing data to the import templates | Must Have |

### 11.2 Migration from Door Detailer

| Req ID | Requirement | Priority |
|---|---|---|
| MIGRATE-004 | A data extraction process shall be developed to extract data from the legacy Door Detailer application in a format compatible with the Building App import templates | Should Have |
| MIGRATE-005 | Historical project data shall be migrated to the new system for reference | Could Have |

---

## 12. Compliance and Regulatory Requirements

| Req ID | Requirement | Priority |
|---|---|---|
| COMPL-001 | The system shall store all user personal data in compliance with the Australian Privacy Act 1988 | Must Have |
| COMPL-002 | The system shall provide the ability to export or delete a user's personal data upon request (supporting Privacy Act rights) | Should Have |
| COMPL-003 | The system shall maintain data residency in Australia (data stored on Australian servers) | Should Have |
| COMPL-004 | All financial data shall be maintained in Australian Dollars (AUD) | Must Have |
| COMPL-005 | The system shall use Australian date formats (DD/MM/YYYY) throughout the interface | Must Have |
| COMPL-006 | The system shall comply with WCAG 2.1 Level AA accessibility guidelines where practicable | Could Have |

---

## 13. Constraints and Assumptions

### 13.1 Technical Constraints

- The primary supported browser is Google Chrome. Other browsers are not supported in the initial release.
- The application is a web application; no native desktop or mobile application is required.
- The application must function on both Windows and Mac operating systems through the Chrome browser.
- Internet connectivity is required to use the application; offline mode is not supported.

### 13.2 Business Constraints

- The total development budget is $54,400 to $64,600 AUD.
- The development partnership is with Wrappr Technologies Pty Ltd, engaged through All in IT Solutions.
- Development is phased with Stage 1 and Stage 2 releases.
- Key staff availability for testing and feedback is limited; testing must be efficiently managed.

### 13.3 Assumptions

- Users will have access to a modern computer running Windows or macOS with Google Chrome installed.
- Users will have a reliable internet connection of at least 10 Mbps.
- Cemac will provide all reference data (suppliers, products, clients, architects) for initial population of the system.
- Users will have sufficient computer literacy to operate a web-based application.
- The application will be hosted on a cloud platform with sufficient capacity to meet the defined performance requirements.

---

## 14. Glossary

| Term | Definition |
|---|---|
| A Job No | The administrative or accounting job number assigned to a project |
| BOQ | Bill of Quantities - a document listing all materials required for a project with their quantities and prices |
| DXD | A specific report format used in the door and hardware industry for detailed hardware specifications |
| Door Schedule | The master list of all doors in a project, with their specifications and hardware assignments |
| H Job No | The hardware operational job number assigned to a project |
| Hardware | In this context, refers to all door hardware fittings including hinges, locks, closers, and other components |
| Master Keying | A key system architecture where multiple locks are keyed to work with a hierarchical set of keys |
| PO | Purchase Order - a formal document sent to a supplier specifying items to be purchased |
| Quote No | The quotation number assigned to a project at the estimation stage |
| Revision Log | An immutable audit trail of all changes to project data |
| Schedule | The two-dimensional grid showing the relationship between doors (rows) and hardware items (columns) |
| Soft Delete | A deletion method where records are marked as deleted but retained in the database for potential restoration |
| Supply | The process of receiving hardware items against purchase orders |
| Variation | A formal change to the agreed project scope, schedule, or pricing |
| MoSCoW | A prioritisation framework: Must Have, Should Have, Could Have, Won't Have |
| Admin Console | The system administration area accessible only to Admin-role users |
| Project Dashboard | The project-level landing page providing access to all project modules |
| BOQ Cost Report | A Bill of Quantities showing items at cost (purchase) price |
| BOQ Sell Report | A Bill of Quantities showing items at sell (client) price |
| Fire Door | A door assembly rated to resist fire for a specified period, subject to Australian Standards |
