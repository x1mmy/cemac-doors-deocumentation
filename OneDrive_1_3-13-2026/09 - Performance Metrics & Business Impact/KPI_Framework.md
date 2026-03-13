# KPI Framework - Cemac Doors and Hardware Building App

## Document Purpose and Scope

This document establishes the Key Performance Indicator (KPI) framework for measuring, monitoring, and reporting on the performance outcomes of the Cemac Doors and Hardware Building App. The framework covers all business functions impacted by the application, including Estimating, Project Management, Procurement, Supply and Warehouse, Administration, and Executive oversight.

Each KPI is defined with a clear measurement method, a pre-implementation baseline derived from operational observation, a target state, a measurement frequency, a responsible party, and a reporting mechanism. This framework serves as the foundation for ongoing performance evaluation and continuous improvement activities.

The framework is intended to be reviewed and updated periodically as the system matures and as Stage 2 enhancements are incorporated into the platform.

---

## Framework Structure

KPIs are grouped into four categories:

1. Estimating KPIs
2. Project Management KPIs
3. Administration and Executive KPIs
4. Operational and System KPIs

Within each category, individual KPIs are presented in a standardised format covering all required attributes.

---

## Category 1: Estimating KPIs

### KPI-E01: Time to Produce a Door and Hardware Schedule

**Definition:**
The total elapsed time from receiving architectural drawings or a scope of work through to the production of a complete, reviewable door and hardware schedule, including all door leaf specifications, hardware sets, and associated quantities.

**Measurement Method:**
Measure the time from the creation of a new project record in the Building App through to the point at which the schedule is marked as "ready for review." For the pre-implementation baseline, measure was conducted by interviewing estimators and reviewing project file timestamps in the shared drive.

**Baseline (Pre-Implementation):**
Estimators working in Excel costing workbooks reported that a typical mid-sized project (80 to 120 doors) required between 12 and 18 hours to produce a complete schedule. This included time to format the spreadsheet, manually enter door numbers, look up hardware codes in supplier catalogues, calculate quantities, and reconcile the schedule against architectural drawings. Complex projects with 200 or more doors required upwards of 30 to 40 hours of estimating time.

**Target:**
Reduce the time to produce a complete door and hardware schedule by a minimum of 50% for typical mid-sized projects, targeting 6 to 9 hours for an 80 to 120 door project. Complex projects of 200 or more doors should be completable within 15 to 20 hours.

**Measurement Frequency:**
Per project, with aggregate reporting monthly and quarterly.

**Responsible Party:**
Estimating Team (David Farr, Jason Prasad) with oversight from General Manager (Ali Tawfiek).

**Reporting Mechanism:**
Estimators log project initiation and schedule completion milestones. Project records within the Building App provide timestamp metadata. Monthly estimating performance report compiled by Administration.

---

### KPI-E02: Error Rate in Hardware Specifications

**Definition:**
The percentage of line items in a hardware specification that contain an error upon first review. Errors include incorrect hardware codes, incorrect quantities, missing items, incorrect hardware set assignments, and specification mismatches against project documentation.

**Measurement Method:**
Count the number of error corrections made during the internal review phase and during client-facing revision cycles. Errors identified by the client or by the project manager during delivery are weighted more heavily as they represent downstream impact errors. Track using the revision log within the Building App.

**Baseline (Pre-Implementation):**
In the pre-implementation state, hardware specification errors were common due to manual data entry and the absence of a validated hardware library. Internal review sessions on Excel-based schedules typically identified 3 to 8 errors per 100 line items. Client-identified errors averaged 1 to 3 per project, and in some cases errors were not discovered until goods were delivered to site, resulting in return freight, re-order delays, and damaged client relationships.

**Target:**
Reduce internal specification errors to below 1 per 100 line items. Reduce client-identified errors to zero per project. Eliminate site-level discovery of specification errors entirely.

**Measurement Frequency:**
Per project. Monthly aggregate reporting.

**Responsible Party:**
Estimating Team for first-line quality. Project Management Team for site-level error tracking. General Manager for aggregate performance review.

**Reporting Mechanism:**
Revision log within the Building App captures all changes with timestamps and user attribution. Monthly error rate report extracted from revision log data and compiled by Administration.

---

### KPI-E03: Time to Generate a Bill of Quantities

**Definition:**
The elapsed time from the point at which the door and hardware schedule is complete through to the production of a formatted, client-ready Bill of Quantities (BOQ) document, in any of the required formats (cost schedule, sell schedule, unpriced schedule, or combined).

**Measurement Method:**
Measure the time taken by estimating staff to generate, review, and finalise a BOQ document using the Building App's report generation module. Compare against self-reported and file-timestamp evidence from the pre-implementation Excel-based process.

**Baseline (Pre-Implementation):**
Generating a BOQ from an Excel costing workbook was a multi-step manual process. Estimators needed to consolidate data from multiple worksheets, apply pricing from supplier lists, calculate margins, format the document for client presentation, and check totals. This process typically consumed 3 to 6 hours per project, with additional time required for corrections following internal review. For larger projects the BOQ preparation process could extend to 10 or more hours.

**Target:**
BOQ generation via the Building App report module should be achievable in under 15 minutes of active staff time, with the system performing all calculations, formatting, and document assembly automatically. Staff time should be limited to selecting the report type, verifying output, and distributing the document.

**Measurement Frequency:**
Per project. Monthly aggregate review.

**Responsible Party:**
Estimating Team. Oversight by General Manager.

**Reporting Mechanism:**
Report generation events are logged within the Building App. Monthly summary compiled by Administration showing average BOQ generation time by project type and size.

---

### KPI-E04: Time to Produce a Purchase Order

**Definition:**
The elapsed time from the decision to place an order for hardware items through to the production of a formatted, complete purchase order document ready for submission to a supplier.

**Measurement Method:**
Measure the time from initiating a purchase order within the Building App's ordering module through to the export or transmission of the finalised PO document. Pre-implementation baseline derived from estimator and project manager interviews and process observation.

**Baseline (Pre-Implementation):**
In the pre-implementation state, purchase orders were prepared manually. Staff needed to identify which hardware items were required, determine the appropriate supplier for each item, compile order quantities, type up a PO document (often using a Word or Excel template), verify totals, and obtain approval before sending. This process typically took 2 to 4 hours per order for a standard project. Projects with multiple suppliers required multiple separate POs, each requiring the same manual process.

**Target:**
Reduce PO preparation time to under 20 minutes per order using the Building App's ordering module, which automatically groups selected items by supplier and generates formatted PO documents.

**Measurement Frequency:**
Per order. Monthly aggregate reporting.

**Responsible Party:**
Estimating Team and Project Management Team. Oversight by General Manager.

**Reporting Mechanism:**
PO creation events logged in the Building App. Monthly procurement performance report compiled by Administration.

---

### KPI-E05: Number of Revision Cycles Per Quote

**Definition:**
The average number of formal revision cycles a hardware schedule or BOQ goes through before final client acceptance. A revision cycle is defined as a round of client-requested changes followed by a revised document submission.

**Measurement Method:**
Track revision events per project using the Building App's revision log module. Revision log captures each revision with user attribution and change details. Pre-implementation baseline derived from project file histories and estimator interviews.

**Baseline (Pre-Implementation):**
Pre-implementation revision management was conducted via email threads and manual version control of Excel files. The average project went through 2 to 4 revision cycles, with some complex or contentious projects exceeding 6 revision cycles. Version confusion and accidental use of outdated files contributed to additional unnecessary revision cycles.

**Target:**
Reduce the average number of revision cycles to 1 to 2 per project through improved specification accuracy and cleaner initial submissions. Eliminate revision cycles caused by internal version control errors entirely.

**Measurement Frequency:**
Per project. Quarterly aggregate review.

**Responsible Party:**
Estimating Team. Reviewed by General Manager.

**Reporting Mechanism:**
Revision log in the Building App. Quarterly revision cycle report compiled by Administration.

---

## Category 2: Project Management KPIs

### KPI-PM01: Time to Update a Variation

**Definition:**
The elapsed time from the identification of a variation (change in scope, specification, or quantity) through to the variation being formally recorded, valued, and reflected in project documentation.

**Measurement Method:**
Measure the time from a variation event being identified (by site, client, or internal staff) through to it being fully entered and approved within the Building App's variations module. Pre-implementation baseline from project manager interviews and historical project files.

**Baseline (Pre-Implementation):**
In the pre-implementation environment, variations were tracked in separate spreadsheets or documents maintained outside the main project file. Project managers reported spending 1 to 3 hours per variation to locate the relevant information, calculate the value, update the tracking document, and communicate the variation to the client. High volumes of variations on large projects created significant administrative burden, and variations were sometimes missed or incorrectly valued due to the complexity of manual tracking.

**Target:**
Reduce variation recording time to under 30 minutes per variation using the Building App's variations module, which pre-populates project data and provides structured entry fields for variation details.

**Measurement Frequency:**
Per variation event. Monthly aggregate reporting.

**Responsible Party:**
Project Management Team (Hassan Jamal, John Pearson). Oversight by General Manager.

**Reporting Mechanism:**
Variations tab in the Building App. Monthly variation management performance report.

---

### KPI-PM02: Accuracy of Supply Tracking

**Definition:**
The percentage of supply deliveries correctly recorded in the system at the time of receipt, with accurate quantities, door numbers, and delivery details. Accuracy is defined as the proportion of delivery records that require no subsequent correction.

**Measurement Method:**
Count the number of delivery records created and the number of those records that are subsequently amended. Track amendment reasons. Pre-implementation baseline derived from warehouse and project manager interviews.

**Baseline (Pre-Implementation):**
Supply tracking was conducted using paper-based records or informal notes, with periodic manual entry into spreadsheets. Delivery records were often incomplete or entered retrospectively, leading to discrepancies between recorded and actual stock levels. Errors in supply tracking were a frequent cause of payment claim disputes and over- or under-ordering.

**Target:**
Achieve 98% or greater accuracy in supply tracking records as measured by the amendment rate. Reduce retrospective entry (entry more than 24 hours after delivery) to below 5% of all delivery records.

**Measurement Frequency:**
Weekly. Monthly aggregate review.

**Responsible Party:**
Warehouse/Supply Staff with oversight from Project Management Team.

**Reporting Mechanism:**
Supply module in the Building App. Weekly supply accuracy report reviewed by Project Manager.

---

### KPI-PM03: Time to Process a Delivery Record

**Definition:**
The elapsed time from the physical receipt of goods at the warehouse or on site through to the completion of the delivery record in the Building App's supply module.

**Measurement Method:**
Compare the delivery receipt timestamp with the system record creation timestamp in the supply module. Pre-implementation baseline from warehouse staff interviews.

**Baseline (Pre-Implementation):**
In the pre-implementation state, delivery records were processed manually. Warehouse staff received goods, checked against a paper delivery docket, and then manually recorded the delivery in a spreadsheet at a later time. Processing time was typically 30 to 60 minutes per delivery, and entries were sometimes delayed by 24 to 48 hours or more, particularly during busy periods.

**Target:**
Delivery records to be processed within 15 minutes of receipt using the Building App's supply module, with mobile-friendly browser access enabling real-time entry at the warehouse.

**Measurement Frequency:**
Per delivery event. Weekly aggregate review.

**Responsible Party:**
Warehouse/Supply Staff. Oversight from Project Management Team.

**Reporting Mechanism:**
Supply module timestamps in the Building App. Weekly delivery processing report.

---

### KPI-PM04: Time to Prepare a Payment Claim

**Definition:**
The elapsed time from the decision to submit a progress payment claim through to the production of a complete, accurate payment claim document ready for submission to the client or head contractor.

**Measurement Method:**
Measure the time from initiating the payment claim preparation process through to claim finalisation. In the pre-implementation state, baseline was derived from project manager and accounting staff interviews.

**Baseline (Pre-Implementation):**
Payment claim preparation was a labour-intensive manual process requiring the project manager to review supply records, calculate the value of goods delivered, reconcile against previous claims, and prepare the claim document. This process typically took 3 to 6 hours per claim on a typical project, and up to 10 to 12 hours for large or complex projects with multiple supply stages. Errors in claim preparation were a source of disputes and delayed payment.

**Target:**
Reduce payment claim preparation time to under 1 hour by utilising the Building App's supply tracking and reporting modules, which provide an accurate, real-time view of deliveries made against the project schedule.

**Measurement Frequency:**
Per claim event. Monthly aggregate review.

**Responsible Party:**
Project Management Team and Accounting/Finance. Oversight by General Manager.

**Reporting Mechanism:**
Supply and reporting modules in the Building App. Monthly financial performance review.

---

### KPI-PM05: Project Visibility Score

**Definition:**
A composite measure of the ability of a project manager to access accurate, real-time project status information without requiring manual data compilation or requests to other team members. Scored on a scale of 1 to 10.

**Measurement Method:**
Assessed via a structured self-evaluation survey completed by project managers, measuring the ease of accessing: current schedule status, outstanding hardware items, delivery status, variation total, project financial position, and revision history. Survey conducted quarterly.

**Baseline (Pre-Implementation):**
Pre-implementation project visibility was rated at approximately 3 out of 10. Project managers needed to open multiple Excel files, contact estimators for schedule updates, review emails for variation records, and consult warehouse staff for supply status. Achieving a complete picture of a project's status could take 30 to 60 minutes of information gathering.

**Target:**
Achieve a project visibility score of 9 out of 10 or greater, with all key project data accessible from the project dashboard within the Building App in under 2 minutes.

**Measurement Frequency:**
Quarterly.

**Responsible Party:**
Project Management Team. Oversight by General Manager.

**Reporting Mechanism:**
Quarterly PM survey. Results compiled by Administration and presented to General Manager.

---

## Category 3: Administration and Executive KPIs

### KPI-AE01: Time to Get a Full Cross-Project Financial Overview

**Definition:**
The elapsed time for a General Manager or senior administrator to obtain an accurate, current financial overview spanning all active projects, including total project values, variation totals, supply values, and claim status.

**Measurement Method:**
Time the process of accessing the Admin Console in the Building App and generating or reviewing the cross-project financial summary. Pre-implementation baseline from General Manager interviews.

**Baseline (Pre-Implementation):**
Before the Building App, obtaining a cross-project financial overview required the General Manager or an administrator to open each individual project's Excel file, extract relevant financial figures, and manually consolidate them into a summary. This process took 2 to 4 hours and was typically performed only weekly or fortnightly due to the time burden. The resulting overview was often partially out of date by the time it was completed.

**Target:**
Cross-project financial overview to be accessible within the Admin Console in under 5 minutes, updated in real time as project data is modified.

**Measurement Frequency:**
Weekly access expected. KPI reviewed quarterly.

**Responsible Party:**
Administration Team (Adam Sultan, George Phillips, John Assaf). General Manager (Ali Tawfiek).

**Reporting Mechanism:**
Admin Console usage logs. Quarterly operational review.

---

### KPI-AE02: Reporting Turnaround Time

**Definition:**
The elapsed time from a request for a specific project report (BOQ, DXD, supply report, variation report, or similar) through to the delivery of the report to the requester.

**Measurement Method:**
Measure the time from report request initiation within the Building App through to export completion and distribution. Pre-implementation baseline from staff interviews.

**Baseline (Pre-Implementation):**
Report requests in the pre-implementation environment required staff to open the relevant project files, manually compile or format the required information, and prepare the document for distribution. Standard reports took 1 to 3 hours to prepare. Complex reports combining data from multiple projects or requiring specific formatting could take 4 to 8 hours.

**Target:**
Automated reports to be generated and available for export within 2 minutes of the report request. Staff distribution time not to exceed 10 minutes.

**Measurement Frequency:**
Per report event. Monthly aggregate review.

**Responsible Party:**
Administration Team. General Manager for oversight.

**Reporting Mechanism:**
Report generation log in the Building App. Monthly reporting performance summary.

---

### KPI-AE03: User Onboarding Time for New Staff

**Definition:**
The time required for a new staff member to achieve basic operational proficiency in the Building App - defined as the ability to independently navigate their primary role functions, enter data accurately, and generate relevant reports without requiring assistance.

**Measurement Method:**
Track the time from first login to operational independence, assessed via supervisor observation and self-evaluation. Measure against a defined proficiency checklist.

**Baseline (Pre-Implementation):**
New staff learning the pre-implementation Excel-based system required extensive informal mentoring. The combination of multiple workbook templates, complex formula structures, and undocumented workflows meant that new estimators typically required 4 to 8 weeks to achieve independent proficiency. New project managers required a similar timeline to understand the supply and variation tracking processes.

**Target:**
New staff to achieve operational proficiency in their primary role functions within 2 to 3 weeks, supported by structured training materials and role-based access that limits initial complexity.

**Measurement Frequency:**
Per new staff onboarding event.

**Responsible Party:**
Administration Team for training coordination. General Manager for oversight.

**Reporting Mechanism:**
Onboarding completion record. Aggregate review at quarterly operational meeting.

---

### KPI-AE04: Support Ticket Resolution Time

**Definition:**
The average time from the submission of a support request (relating to the Building App) through to resolution and closure of the request.

**Measurement Method:**
Track support requests submitted to the Administration Team or to the development partner. Categorise by type (user error, bug, feature request, data issue) and measure resolution time for each category.

**Baseline (Pre-Implementation):**
Pre-implementation system issues were handled informally. Excel-related issues were typically resolved by more experienced staff helping colleagues, taking 30 minutes to several hours. Issues with the legacy Door Detailer desktop application often required external vendor support and could remain unresolved for days or weeks.

**Target:**
User error and navigation questions resolved within 4 business hours. Data issues resolved within 1 business day. Bug reports escalated to development partner within 1 business day and resolved within 5 business days for non-critical issues.

**Measurement Frequency:**
Per ticket. Monthly aggregate review.

**Responsible Party:**
Administration Team (primary). Development partner for technical issues.

**Reporting Mechanism:**
Support ticket log maintained by Administration. Monthly support performance report reviewed by General Manager.

---

## Category 4: Operational and System KPIs

### KPI-OP01: System Uptime

**Definition:**
The percentage of scheduled business hours during which the Building App is accessible and fully functional for all users.

**Measurement Method:**
Monitor application availability through periodic uptime checks and user-reported outage logs. Calculate as the proportion of scheduled business hours with confirmed availability.

**Baseline (Pre-Implementation):**
Legacy systems (Desktop Door Detailer and local Excel files) experienced periodic issues including software crashes, file corruption, and network share unavailability, with no formal uptime tracking. Estimated availability was approximately 90 to 95% based on staff recollections of downtime incidents.

**Target:**
99.5% or greater uptime during business hours. Planned maintenance windows to be scheduled outside business hours and communicated at least 48 hours in advance.

**Measurement Frequency:**
Continuous monitoring. Monthly reporting.

**Responsible Party:**
Development partner (Wrappr Technologies / AIT) for infrastructure. Administration for incident tracking.

**Reporting Mechanism:**
Monthly uptime report from development partner. Incident register maintained by Administration.

---

### KPI-OP02: Page Response Times

**Definition:**
The average time for key pages and functions within the Building App to load and respond to user interactions, measured under typical concurrent usage conditions.

**Measurement Method:**
Measure page load times for key workflows (project dashboard, schedule view, report generation, supply entry) using browser performance tools and development partner monitoring. Assess under single-user and multi-user concurrent conditions.

**Baseline (Pre-Implementation):**
Not applicable in a direct comparative sense. However, legacy desktop application load times for complex projects were noted to be 30 seconds to over 2 minutes for large datasets. Excel file open times for large workbooks were 1 to 3 minutes.

**Target:**
Key page load times to be under 3 seconds under normal single-user conditions. Report generation to complete within 10 seconds for projects up to 500 doors. Concurrent multi-user performance to remain within acceptable response time thresholds during peak usage.

**Measurement Frequency:**
Weekly automated monitoring. Monthly review.

**Responsible Party:**
Development partner for monitoring and performance tuning. Administration for reporting.

**Reporting Mechanism:**
Monthly performance monitoring report from development partner. Performance incidents logged in the support register.

---

### KPI-OP03: Data Entry Error Rates

**Definition:**
The rate at which data entered into the Building App requires subsequent correction, whether due to user error, system validation failure, or data quality issues.

**Measurement Method:**
Track record amendments across key modules (schedule, supply, orders, variations). Count the number of records created versus the number subsequently amended within 48 hours (indicating an entry error). Distinguish between intentional revisions and corrections.

**Baseline (Pre-Implementation):**
Data entry error rates in the Excel-based environment were not formally tracked but were acknowledged to be significant. Formula errors, copy-paste mistakes, and incorrect version file use were common contributors to data quality problems. Estimated error rate of 5 to 10% of manual entries required correction.

**Target:**
Reduce data entry error rate to below 2% of all entries through system validation, dropdown selection, and structured data entry forms in the Building App. Eliminate formula-related errors entirely as the system performs all calculations.

**Measurement Frequency:**
Monthly.

**Responsible Party:**
All users for their respective modules. Administration for aggregate reporting.

**Reporting Mechanism:**
Monthly data quality report compiled from Building App record amendment logs.

---

### KPI-OP04: Number of Manual Workaround Steps Eliminated

**Definition:**
A cumulative count of discrete manual process steps that have been identified as eliminated through the implementation of the Building App, relative to the pre-implementation workflow.

**Measurement Method:**
Process mapping exercise conducted pre-implementation and post-implementation for each major workflow. Count the number of manual steps (data re-entry, document formatting, cross-referencing multiple files, manual calculation, physical filing) that no longer exist in the post-implementation workflow.

**Baseline (Pre-Implementation):**
Comprehensive process mapping identified over 180 discrete manual steps across the six major workflows (project setup, BOQ generation, purchase order creation, variation tracking, payment claim preparation, and cross-project overview). Many of these steps involved re-keying data already captured elsewhere, reformatting documents, or manually reconciling figures.

**Target:**
Eliminate a minimum of 120 of the 180 identified manual steps (67% reduction) in Stage 1 implementation. Remaining manual steps to be reviewed for potential elimination in Stage 2.

**Measurement Frequency:**
Assessed at end of each major project phase. Annual full review.

**Responsible Party:**
Administration and General Manager, with input from all user groups.

**Reporting Mechanism:**
Annual process improvement report compiled by Administration. Presented to General Manager and used to inform Stage 2 development priorities.

---

## KPI Summary Table

| KPI Code | KPI Name | Category | Baseline | Target | Frequency | Owner |
|---|---|---|---|---|---|---|
| KPI-E01 | Time to produce door and hardware schedule | Estimating | 12-18 hrs | 6-9 hrs | Per project | Estimating Team |
| KPI-E02 | Error rate in hardware specifications | Estimating | 3-8 per 100 items | <1 per 100 items | Per project | Estimating Team |
| KPI-E03 | Time to generate a BOQ | Estimating | 3-6 hrs | <15 mins | Per project | Estimating Team |
| KPI-E04 | Time to produce a purchase order | Estimating/PM | 2-4 hrs | <20 mins | Per order | Est/PM Teams |
| KPI-E05 | Revision cycles per quote | Estimating | 2-4 cycles | 1-2 cycles | Per project | Estimating Team |
| KPI-PM01 | Time to update a variation | Project Mgmt | 1-3 hrs | <30 mins | Per variation | PM Team |
| KPI-PM02 | Accuracy of supply tracking | Project Mgmt | Untracked | >=98% | Weekly | Warehouse/PM |
| KPI-PM03 | Time to process a delivery record | Project Mgmt | 30-60 mins | <15 mins | Per delivery | Warehouse |
| KPI-PM04 | Time to prepare a payment claim | Project Mgmt | 3-6 hrs | <1 hr | Per claim | PM Team |
| KPI-PM05 | Project visibility score | Project Mgmt | 3/10 | >=9/10 | Quarterly | PM Team |
| KPI-AE01 | Cross-project financial overview time | Admin/Exec | 2-4 hrs | <5 mins | Weekly | Admin/GM |
| KPI-AE02 | Reporting turnaround time | Admin/Exec | 1-8 hrs | <2 mins | Per report | Admin |
| KPI-AE03 | User onboarding time | Admin/Exec | 4-8 weeks | 2-3 weeks | Per hire | Admin/GM |
| KPI-AE04 | Support ticket resolution time | Admin/Exec | Untracked | <4 hrs (user) | Per ticket | Admin |
| KPI-OP01 | System uptime | Operational | ~90-95% | >=99.5% | Monthly | Dev Partner |
| KPI-OP02 | Page response times | Operational | 30s-2 mins | <3 secs | Weekly | Dev Partner |
| KPI-OP03 | Data entry error rate | Operational | 5-10% | <2% | Monthly | All Users |
| KPI-OP04 | Manual workaround steps eliminated | Operational | 180 steps | 120+ steps | Annual | Admin/GM |

---

## Governance and Review

The KPI framework is owned by the General Manager (Ali Tawfiek) with day-to-day coordination responsibility held by the Administration Team. The framework is to be reviewed in its entirety at least once per year, with interim reviews triggered by significant changes to the application, business processes, or organisational structure.

KPI results are to be reported to the General Manager monthly in summary form, with full detail available on request. Significant deviations from target (defined as performance more than 20% below target for two consecutive measurement periods) are to be escalated to the General Manager for investigation and corrective action.

All KPI data and supporting records are to be retained as part of the company's R&D documentation archive.
