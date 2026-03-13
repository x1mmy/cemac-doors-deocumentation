# Executive Summary: Building App - Bespoke Door Scheduling and Hardware Management System

**Cemac Doors and Hardware**
Unit 9, 7-29 Bridge Road, Stanmore NSW Australia
PO Box 4, Petersham NSW 2049

**Application:** Building App - app.building.com.au
**Development Partner:** Wrappr Technologies Pty Ltd (ABN 16 617 165 152)
**Engaged via:** All in IT Solutions (AIT, ABN 46 158 826 414)
**Investment Range:** $54,400 to $64,600 AUD

---

## Table of Contents

1. [Overview](#overview)
2. [The Problem](#the-problem)
3. [The Solution](#the-solution)
4. [R&D Process Summary](#rd-process-summary)
5. [Investment Overview](#investment-overview)
6. [Key Deliverables](#key-deliverables)
7. [Business Outcomes](#business-outcomes)
8. [Technology Approach](#technology-approach)
9. [Future Direction](#future-direction)
10. [Conclusion](#conclusion)

---

## 1. Overview

Cemac Doors and Hardware is a specialist Australian supplier of commercial door hardware, operating across multiple concurrent construction projects throughout New South Wales and beyond. The company supplies, schedules, and manages complex door and hardware packages for large-scale commercial, institutional, and residential construction projects. Each project involves hundreds of individual door openings, each requiring precise hardware specification, supplier coordination, purchase order management, installation tracking, and compliance documentation.

For many years, Cemac operated its core business processes using a combination of manual Microsoft Excel spreadsheets, a legacy desktop software application known as the "Door Detailer," and a range of paper-based and ad hoc digital tools. As the company's project portfolio grew in both scale and complexity, these approaches became increasingly inadequate. The volume of data, the number of concurrent projects, the need for real-time collaboration across roles, and the rising expectations of architect and client stakeholders demanded a fundamentally better approach.

This document summarises the executive case for, and outcomes of, the development of the Building App - a bespoke, cloud-based web application purpose-built for the Australian commercial door and hardware supply industry. The Building App is accessible via Chrome browser at app.building.com.au and represents one of the most comprehensive digital transformations undertaken by a specialist door hardware supplier in Australia.

The development of the Building App was not a routine software procurement exercise. It involved substantial research and development activity, including market research into available solutions, detailed evaluation of competing software products (notably Doors by LSC), requirements engineering across all operational domains of the business, iterative design and prototyping, multi-stage software development, and extensive testing and training. The result is a proprietary, industry-specific platform that delivers capabilities not available in any off-the-shelf product evaluated during the research phase.

---

## 2. The Problem

### 2.1 Operational Complexity in Commercial Door Hardware Supply

The commercial door hardware supply industry operates at the intersection of construction project management, product specification, supply chain coordination, and compliance documentation. A single large commercial project may involve:

- 200 to 800 individual door openings, each requiring individual hardware specification
- Multiple hardware sets including lever handles, lock cylinders, door closers, hinges, seals, exit devices, and access control equipment
- Coordination with architects, principal contractors, subcontractors, and end clients
- Compliance with Australian Standards for fire doors, acoustic doors, and security hardware
- Master keying schedules of significant complexity
- Multiple rounds of variations as the project design evolves
- Staged purchase orders to multiple suppliers
- Delivery tracking and supply reporting for payment claims

### 2.2 Limitations of the Legacy Approach

Prior to the Building App, Cemac managed these activities through:

**Microsoft Excel Spreadsheets:** Custom spreadsheets were used for door schedules, hardware specification, and BOQ (Bill of Quantities) preparation. These spreadsheets were large, difficult to maintain, prone to formula errors, and could not be effectively shared or collaborated on in real time. Any change to the schedule required manual updates across multiple linked sheets, creating significant risk of version control failures and data inconsistency.

**Door Detailer Desktop Application:** The legacy Door Detailer was a standalone desktop application used for estimating hardware on doors. It provided limited functionality, was not web-based, could not be accessed remotely, did not integrate with other business systems, and did not support the full operational workflow from estimation through to supply and installation tracking. It produced printed outputs that then had to be manually re-entered into other systems.

**Paper-based Processes:** Numerous business processes, including variation approvals, delivery docket management, and QA documentation, relied on paper. This created filing and retrieval challenges, slowed down payment claim preparation, and introduced significant risk of documentation loss.

**Email-based Communication:** Coordination with architects, clients, and suppliers was managed almost entirely via email, with no centralised system to track communication history, outstanding requests, or approval status.

### 2.3 Specific Pain Points Identified

Through the research and requirements analysis phase, the following specific pain points were documented:

1. **Error-prone door scheduling:** Manual entry of hardware specifications for hundreds of doors per project led to frequent specification errors that were only discovered at delivery or installation, causing costly rectification works and project delays.

2. **No centralised visibility:** There was no single system providing management with an overview of all active projects, their stage of completion, outstanding purchase orders, or supply status.

3. **Inefficient BOQ preparation:** Preparing Bills of Quantities for payment claims was a time-consuming manual process involving cross-referencing multiple spreadsheets, calculating quantities by hand, and reformatting data for client submission.

4. **Variation tracking failures:** As project variations accumulated, tracking which hardware specifications had changed, when, and why became increasingly difficult. This created disputes with clients and architects regarding scope and pricing.

5. **Master keying complexity:** Managing master key schedules for large commercial projects with dozens of key suites, grand master keys, master keys, and individual key codes required specialised knowledge and was managed in disconnected documents with no audit trail.

6. **Supplier purchase order management:** Generating and tracking purchase orders to multiple suppliers was a manual, error-prone process with no system-level visibility into outstanding orders or delivery status.

7. **Multi-project management difficulty:** As Cemac grew its project portfolio, the absence of a centralised platform made it increasingly difficult for management and project managers to maintain situational awareness across all active projects simultaneously.

8. **Architect and client communication:** Managing communications and document submissions to architects and clients was handled through individual email threads with no central record-keeping.

---

## 3. The Solution

### 3.1 The Building App

The Building App is a bespoke, cloud-based web application developed specifically for Cemac Doors and Hardware's operational needs. It is accessible via any modern Chrome browser at app.building.com.au, requiring no local software installation. The application is architected to support multiple concurrent users across different roles, with access controls that reflect the real-world responsibilities of each role within a commercial door hardware supply business.

The application encompasses the complete operational lifecycle of a door hardware project, from initial job setup and schedule creation through to purchase order management, supply tracking, master keying, variation management, and project reporting. It replaces or substantially augments every major manual process that was previously performed using spreadsheets, the Door Detailer, or paper-based approaches.

### 3.2 Scope of the Solution

The Building App delivers the following major functional areas:

**Project Management:** A centralised project dashboard providing management with real-time visibility across all active projects. Projects can be created, configured, and tracked through their full lifecycle. Project metadata, including job information, client details, architect details, and site information, is centrally managed and accessible to all authorised users.

**Door and Hardware Scheduling:** The core scheduling module presents a sophisticated dual-axis schedule where door openings appear as rows and hardware item categories appear as columns. Each cell in the schedule represents the hardware specified for a particular door opening. The system supports full search, filter, add, delete, duplicate, bulk edit, and import operations across the schedule.

**Bill of Quantities and DXD Reporting:** The application generates multiple variants of supply reports in real time, including BOQ Cost, BOQ Sell, BOQ Unpriced, DXD Cost, DXD Sell, DXD Unpriced, and Combined variants of each. These reports are critical for payment claims, client submissions, and internal cost management.

**Purchase Order Management:** The system generates and tracks purchase orders to suppliers directly from the schedule data, eliminating manual re-entry and the associated risk of transcription errors.

**Master Keying:** A dedicated module manages master key schedules, key suites, and key code assignments for complex commercial keying systems.

**Variation Management:** All schedule changes are tracked as variations, with a full audit trail of what changed, who changed it, and the commercial impact of each variation.

**Supplier and Product Management:** A centralised product and supplier database underpins all scheduling and purchasing activity, ensuring consistency and accuracy across projects.

**Architect and Client Management:** Centralised management of architect and client records, ensuring that project documents are directed to the correct contacts with an auditable record.

**User and Role Management:** A comprehensive admin console manages users, their roles (Admin, Estimator, Project Manager), and their access permissions across projects.

**Technical Support:** An integrated support system including support tickets and live chat (Stage 2) provides users with direct access to technical assistance without leaving the application.

---

## 4. R&D Process Summary

### 4.1 Research Phase

The development of the Building App was preceded by an extensive research phase that encompassed market research, competitive analysis, industry consultation, and internal requirements gathering. This phase was critical to establishing that no existing off-the-shelf product could meet Cemac's needs and that bespoke development was justified.

Market research examined the available software landscape for door and hardware management in Australia. Products evaluated included Doors by LSC, a dedicated door scheduling and hardware management software package that represented the most direct competitor to the Building App concept. The evaluation of Doors by LSC was thorough and covered its major functional areas: quote detail view, quote compact view, shipment pack instructions, inventory setup, door entry, keying schedule management, door detail, quote summary, no-pricing quote, price-per-door quote, and variation summary. Despite its relevance to the domain, Doors by LSC was found to be insufficient for Cemac's specific operational requirements in several critical respects, as documented in the Competitor Analysis and Reference Software Evaluation Report.

Additional generic construction management platforms were evaluated including cloud-based project management tools used in the broader Australian construction industry. None of these provided the specialised door and hardware scheduling capabilities required.

### 4.2 Requirements Engineering

Following the research phase, an intensive requirements engineering process was undertaken. This involved structured interviews and workshops with key Cemac staff members across all relevant roles, including the General Manager, Estimators, Project Managers, and administrative staff. The goal was to document, in precise detail, every operational workflow that the Building App would need to support.

The requirements engineering process identified 25 major functional modules that would need to be developed, and hundreds of specific functional requirements at the feature level. This process was challenging because the existing workflows were partially undocumented and partially embedded in the tacit knowledge of individual staff members. A significant effort was required to surface, articulate, and validate these requirements before any development work commenced.

### 4.3 Solution Design and Discovery

The Solution Design and Discovery phase (estimated at 90 to 110 hours) translated the requirements into a concrete technical design. This involved designing the information architecture of the application, defining the user interface structure and navigation model, designing the database schema, selecting the technology stack, and planning the development approach.

A key challenge during this phase was designing the dual-axis scheduling model that forms the heart of the application. The relationship between door openings, hardware items, hardware sets, and projects involves a complex many-to-many data model that had to be carefully designed to support all required query, reporting, and bulk-operation patterns efficiently.

### 4.4 Database Design

The Database Design phase (estimated at 80 to 100 hours) formalised the data model underlying the entire application. The schema was required to support the full complexity of door hardware scheduling, including:

- Project and job hierarchies
- Door opening records with multiple attributes
- Hardware item records with supplier and product linkages
- Many-to-many relationships between doors and hardware items
- Variation history with full audit trail capability
- Purchase order and line item records
- Master keying schedule data structures
- User, role, and permission structures
- Supplier, product, and inventory data

The design of this schema required substantial R&D effort because no existing schema design for this specific domain could be referenced. The team had to develop a novel data model from first principles that would support all operational requirements while maintaining performance at scale.

### 4.5 Software Development

The core software development phase (estimated at 400 to 460 hours) was the longest and most resource-intensive stage. Development was conducted in an iterative manner, with features built and reviewed incrementally by Cemac staff. This approach allowed requirements to be refined as working software demonstrated the practical implications of design decisions.

The development was organised into two stages. Stage 1 encompassed the core application including all scheduling, reporting, purchase order, master keying, and project management modules. Stage 2 added the Notifications and Preferences modules, enhancing the user experience and providing greater configurability.

### 4.6 Training and Testing

The Training and Testing phase (estimated at 40 to 50 hours) involved systematic testing of all application features against the documented requirements, identification and resolution of defects, user acceptance testing with Cemac staff, and the development of training materials and user guidance. This phase was critical to ensuring that the application was fit for purpose and that staff could use it effectively.

### 4.7 Project Management

Project management activities (estimated at 30 to 40 hours) coordinated the overall development programme, managed the relationship between Cemac and the development partner, tracked progress against milestones, managed scope changes, and ensured that the final product met the agreed requirements.

---

## 5. Investment Overview

### 5.1 Development Investment

The total investment in the Building App development programme was in the range of $54,400 to $64,600 AUD, representing 640 to 760 hours of professional software development services at $85 per hour. A 15% early-order discount was offered and applied, representing additional value delivered to Cemac.

### 5.2 Investment by Category

| Category | Hours | Investment (at $85/hr) |
|---|---|---|
| Solution Design and Discovery | 90 to 110 hrs | $7,650 to $9,350 |
| Database Design | 80 to 100 hrs | $6,800 to $8,500 |
| Software Development | 400 to 460 hrs | $34,000 to $39,100 |
| Training and Testing | 40 to 50 hrs | $3,400 to $4,250 |
| Project Management | 30 to 40 hrs | $2,550 to $3,400 |
| **Total** | **640 to 760 hrs** | **$54,400 to $64,600** |

### 5.3 Investment Rationale

The investment was justified by the substantial operational benefits delivered, the elimination of costly manual processes, the reduction of error-related rework costs, and the strategic value of a proprietary platform that delivers competitive advantage in the Australian commercial door hardware market.

---

## 6. Key Deliverables

The Building App development programme delivered the following key outcomes:

### 6.1 Core Application Modules (25 Major Modules)

1. **Login** - Secure authentication with role-based access
2. **Main Dashboard** - Multi-project overview and navigation hub
3. **User Profile** - Individual user settings and profile management
4. **My Projects** - Personalised project list and access portal
5. **Company** - Company-level settings and configuration
6. **Notifications (Stage 2)** - System and activity notifications
7. **Preferences (Stage 2)** - User and system preferences
8. **Technical Support** - Integrated support tickets and live chat
9. **Admin Console** - Comprehensive administration including user management, all projects, inventory, bulk product editing, suppliers and product options, architect management, client management, site details, global trash, and user roles
10. **Log Out** - Secure session termination
11. **Project Dashboard** - Per-project overview and navigation
12. **New Projects / Job Info** - Project creation and job information management
13. **Schedule Layout - Doors and Hardware** - Core dual-axis scheduling interface
14. **Schedule Actions for Doors** - Search, filter, add, delete, duplicate, edit, reset, import, variations, bulk ordering and supplying
15. **Schedule Actions for Hardware** - Search, filter, add, delete, edit, reset, import, and bulk operations
16. **Full Schedule Import** - Excel template-based schedule import
17. **Variations Tab** - Variation tracking and management
18. **Product List** - Centralised product catalogue management
19. **Purchase Orders** - Purchase order generation and tracking
20. **Supply (BOQ/DXD/Combined Reports)** - Multi-variant report generation in cost, sell, and unpriced formats
21. **Master Keying** - Master key schedule management
22. **Project Report** - Comprehensive project reporting
23. **Revision Log** - Project revision history and audit trail
24. **Trash** - Soft-delete and recovery for project records
25. **General Notes** - Project-level notes and documentation

### 6.2 Reporting Capabilities

The application generates the following report types:
- BOQ Cost, BOQ Sell, BOQ Unpriced
- DXD Cost, DXD Sell, DXD Unpriced
- Combined Cost, Combined Sell, Combined Unpriced
- Variation equivalents of each report type

### 6.3 Infrastructure and Platform

- Cloud-based web application accessible via Chrome browser
- Secure multi-user environment with role-based access control
- Centralised database with full data integrity and audit trail support
- Excel import templates for legacy data migration

---

## 7. Business Outcomes

### 7.1 Operational Efficiency

The Building App has delivered significant improvements in operational efficiency across Cemac's project management, estimating, and supply chain functions. Key efficiency gains include:

- Substantial reduction in time required to prepare Bills of Quantities and supply reports, from hours of manual spreadsheet work to minutes of automated report generation
- Elimination of manual re-entry of schedule data between different tools and documents
- Significant reduction in the time required to generate purchase orders from schedule data
- Faster preparation of variation submissions with full audit trail support
- Reduced time spent searching for project information, as all data is centralised and searchable

### 7.2 Error Reduction

The transition from manual spreadsheet-based processes to the Building App has produced measurable improvements in data accuracy and a significant reduction in specification errors. Key error reduction outcomes include:

- Elimination of formula errors from spreadsheet-based BOQ calculations
- Reduction in hardware specification errors through centralised product cataloguing
- Elimination of version control issues through single-source-of-truth data management
- Improved accuracy of purchase orders through direct generation from schedule data
- Complete audit trail for all variations, eliminating disputes over what was specified when

### 7.3 Management Visibility

The centralised project dashboard provides management with real-time visibility across all active projects, significantly improving the ability to:

- Monitor project progress and identify at-risk projects early
- Understand the total purchase order liability across all projects
- Track outstanding supply items and pending deliveries
- Review project profitability across the portfolio
- Monitor staff workload and project assignments

### 7.4 Competitive Advantage

The Building App delivers Cemac a meaningful competitive advantage in the Australian commercial door hardware market through:

- Faster, more accurate project quotation and scheduling
- Professional, consistent documentation submitted to architects and clients
- Improved responsiveness to project variations and architect queries
- Enhanced ability to manage a larger portfolio of concurrent projects with the same or fewer staff
- Proprietary platform that competitors cannot readily replicate

---

## 8. Technology Approach

### 8.1 Web-based Architecture

The decision to build the Building App as a web-based application was deliberate and well-considered. A web-based approach delivers significant advantages over the legacy desktop application model, including:

- Universal accessibility from any location with internet access via Chrome browser
- No local software installation or maintenance required on user devices
- Centralised data management eliminating local file synchronisation challenges
- Multi-user concurrent access supporting real-time collaboration
- Centralised updates delivered instantly to all users without requiring individual installations
- Scalability to support growth in project volume and user numbers

### 8.2 Role-based Access Control

The application implements a carefully designed role-based access control system reflecting the real-world responsibilities of Cemac staff. Three primary roles are supported:

- **Admin:** Full access to all application features including the admin console, all projects, user management, and system configuration
- **Estimator:** Access to project scheduling, BOQ preparation, and product management appropriate to the estimating function
- **Project Manager:** Access to project management, supply tracking, purchase orders, and project reporting appropriate to the project management function

This role structure was designed based on detailed analysis of how Cemac's staff are organised and what access each role genuinely requires, ensuring both usability and appropriate access control.

### 8.3 Data Architecture

The application is built on a relational database foundation that models the full complexity of commercial door hardware project data. The data model supports:

- Hierarchical project structures with multiple levels of scheduling data
- Complex many-to-many relationships between doors, hardware items, and suppliers
- Full temporal audit trail for all changes, supporting variation management and the revision log
- Soft-delete patterns allowing recovery of accidentally deleted data through the trash system
- Efficient query patterns supporting real-time report generation across large datasets

### 8.4 Development Partnership

The application was developed by Wrappr Technologies Pty Ltd (ABN 16 617 165 152), engaged through All in IT Solutions (AIT, ABN 46 158 826 414). The development partnership involved close collaboration between Cemac staff and the development team throughout the project, with regular review cycles ensuring the application met real operational needs. Key Cemac contacts involved in the development programme included George Phillips (george@building.com.au) and John Assaf (john@building.com.au), who provided ongoing operational guidance and review throughout the development process.

---

## 9. Future Direction

### 9.1 Stage 2 Enhancements

Stage 2 of the Building App development programme added the Notifications and Preferences modules, improving the user experience and providing greater configurability. These enhancements were planned from the outset as the next phase following the core application delivery.

### 9.2 Ongoing Development Potential

The Building App platform provides a strong foundation for ongoing enhancement. Potential areas for future development include:

- **Mobile application:** A companion mobile application for field staff, installers, and delivery verification
- **Supplier portal:** A supplier-facing interface allowing direct communication of purchase orders and delivery confirmation
- **Integration with accounting systems:** Automated export of purchase order and cost data to Cemac's accounting platform
- **BIM integration:** Potential integration with Building Information Modelling tools used by architects and builders on major projects
- **Expanded compliance tracking:** Enhanced fire door compliance and ITP documentation capabilities
- **Advanced analytics:** Business intelligence dashboards providing deeper insights into project profitability, supplier performance, and operational efficiency

### 9.3 Platform Value

The Building App represents a strategic asset for Cemac Doors and Hardware. The proprietary nature of the platform, developed entirely around Cemac's specific operational requirements, means that it delivers value that cannot be readily replicated by competitors using off-the-shelf solutions. As the platform matures and additional functionality is added, its competitive and operational value will continue to grow.

---

## 10. Conclusion

The Building App represents the most significant operational investment in digital transformation that Cemac Doors and Hardware has undertaken. The project involved genuine research and development activity, including market research, competitive analysis, requirements engineering, novel database and application design, complex software development, and extensive testing and training. The result is a bespoke, cloud-based platform purpose-built for the Australian commercial door hardware supply industry that delivers capabilities not available in any off-the-shelf product examined during the research phase.

The investment of $54,400 to $64,600 in bespoke software development, representing 640 to 760 hours of professional software development services, was justified by the substantial operational benefits delivered: improved efficiency, reduced errors, enhanced management visibility, and a meaningful competitive advantage in the Australian market.

The Building App is now the operational backbone of Cemac Doors and Hardware's project management and supply chain activities, supporting the full lifecycle of commercial door hardware projects from initial estimation through to final delivery and reporting. It embodies a significant body of intellectual property developed specifically for Cemac, including the novel scheduling data model, the multi-variant reporting engine, the bulk operation system, and the master keying management logic.

This documentation package is intended to provide a comprehensive record of the R&D journey, the technical innovations achieved, and the business outcomes delivered through the Building App development programme.

---

*Cemac Doors and Hardware*
*Unit 9, 7-29 Bridge Road, Stanmore NSW Australia*
*PO Box 4, Petersham NSW 2049*
