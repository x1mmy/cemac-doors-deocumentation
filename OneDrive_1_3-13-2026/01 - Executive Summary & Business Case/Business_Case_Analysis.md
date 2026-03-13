# Business Case Analysis: Building App - Bespoke Door Scheduling and Hardware Management System

**Cemac Doors and Hardware**
Unit 9, 7-29 Bridge Road, Stanmore NSW Australia
PO Box 4, Petersham NSW 2049

**Application:** Building App - app.building.com.au
**Development Partner:** Wrappr Technologies Pty Ltd (ABN 16 617 165 152)
**Engaged via:** All in IT Solutions (AIT, ABN 46 158 826 414)

---

## Table of Contents

1. [Purpose of This Document](#purpose)
2. [Current State Analysis](#current-state)
3. [Future State Vision](#future-state)
4. [Quantified Benefits Analysis](#quantified-benefits)
5. [Cost Analysis](#cost-analysis)
6. [Risk Assessment](#risk-assessment)
7. [Options Considered](#options-considered)
8. [Strategic Alignment](#strategic-alignment)
9. [Decision Criteria](#decision-criteria)
10. [Recommendation and Justification](#recommendation)
11. [Implementation Approach](#implementation)
12. [Governance and Accountability](#governance)

---

## 1. Purpose of This Document

This Business Case Analysis documents the formal evaluation process undertaken by Cemac Doors and Hardware prior to commissioning the Building App bespoke software development programme. It establishes the business context, articulates the case for investment, evaluates the options considered, quantifies the expected benefits, identifies the costs and risks, and records the basis for the decision to proceed with bespoke development.

This document is intended to provide a comprehensive record of the business decision-making process and to support ongoing evaluation of the return on the investment made. It should be read in conjunction with the Executive Summary, Problem Statement and Opportunity document, and the ROI and Cost-Benefit Analysis.

---

## 2. Current State Analysis

### 2.1 Overview of Existing Systems and Processes

Prior to the Building App, Cemac Doors and Hardware operated its core project delivery and supply chain processes using a collection of disconnected tools, manual workflows, and paper-based approaches. This section documents the current state in detail, including each tool used, its role, its limitations, and the operational risk it created.

### 2.2 Microsoft Excel Spreadsheets

**Role in the Business:**
Excel spreadsheets were the primary tool for:
- Door schedule preparation (listing all door openings with their attributes)
- Hardware specification (recording which hardware items are specified for each door)
- Bill of Quantities (BOQ) preparation for payment claims
- Pricing and cost estimation
- Supplier comparison and purchase planning
- Variation tracking (limited)

**Known Limitations:**

- **Version control failures:** Multiple versions of the same project spreadsheet existed simultaneously on different users' computers and network drives. It was common for staff to work on outdated versions without realising they had not received the latest update. This caused significant rework when changes made by one person were not propagated to others.

- **Formula errors:** Complex spreadsheet formulas used to calculate quantities, costs, and totals were prone to error when rows were inserted, deleted, or moved. Formula references broke silently, producing incorrect totals that could go undetected until submitted to clients.

- **Manual re-entry:** Data entered in one spreadsheet was routinely re-entered manually into another, introducing transcription errors. For example, the door schedule prepared by the estimator had to be manually re-entered into the BOQ preparation template.

- **No audit trail:** There was no mechanism to determine what changes had been made to a spreadsheet, by whom, and when. This made managing variations extremely difficult and created disputes with clients and architects.

- **Limited concurrent access:** Only one user could meaningfully edit a spreadsheet at a time. If a file was open on one user's computer, others were locked out. This created queuing and handoff inefficiencies.

- **Performance degradation:** Large project spreadsheets with hundreds of door rows and numerous calculated columns became slow and unstable, causing Excel to crash or produce incorrect calculations.

- **Non-standardised formats:** Different staff members maintained their spreadsheets in different formats and styles, making it difficult for management to review and compare across projects.

- **No integration:** Spreadsheets could not communicate with each other or with any other business system. All cross-system data transfer was manual.

### 2.3 Door Detailer Desktop Application

**Role in the Business:**
The Door Detailer was a legacy desktop application used primarily for:
- Hardware estimation on individual doors
- Generating printed door detail documents
- Maintaining a reference database of hardware products and sets

**Known Limitations:**

- **No web access:** The Door Detailer was a standalone desktop application that could only be run on a specific physical machine. This prevented remote work, limited access for multiple simultaneous users, and created a single point of failure if that machine experienced hardware or software problems.

- **Outdated technology:** The Door Detailer was based on older technology that was no longer receiving active development or support. This created an increasing risk of compatibility issues as the underlying operating system evolved.

- **Limited output formats:** The Door Detailer produced printed outputs and basic data exports that had to be manually processed to extract useful information for other business purposes.

- **No project management capability:** The Door Detailer provided only door-level hardware specification functionality. It had no capability for project management, purchase order generation, supply tracking, variation management, or reporting.

- **No integration:** Like the spreadsheets, the Door Detailer operated in complete isolation from other business systems.

- **Data duplication:** Data entered into the Door Detailer had to be manually re-entered into Excel spreadsheets for BOQ preparation, creating a significant duplication of effort.

### 2.4 Paper-based Processes

Several important business processes were managed entirely on paper, including:

- Variation approval workflows requiring physical signatures
- Delivery docket management and filing
- QA documentation and ITP (Inspection and Test Plan) records
- Supplier communication records
- Installation sign-off documentation

Paper-based processes created the following operational risks:

- **Document loss:** Physical documents could be misfiled, lost, or damaged. Recovering lost documentation was often impossible or extremely time-consuming.

- **Retrieval inefficiency:** Finding a specific paper document from months or years earlier required physical searching through filing systems, often taking an hour or more for a single document.

- **Geographic limitations:** Paper documents were only accessible from the physical location where they were stored, preventing remote access by project managers on site or management working from different locations.

- **No searchability:** Paper documents cannot be text-searched, requiring linear review to find specific information.

- **No backup:** Paper documents are inherently vulnerable to loss through fire, flood, or physical damage, with no automatic backup mechanism.

### 2.5 Email-based Communication and Coordination

All external communication with architects, clients, and suppliers was managed through individual email threads on personal and shared email accounts. This approach created:

- **Lost communication history:** When staff left or changed roles, their email history frequently became inaccessible, causing loss of project communication records.

- **No centralised tracking:** There was no way to view all outstanding queries, approval requests, or open items across all projects in one place.

- **Inconsistent documentation standards:** Different staff members prepared and submitted documents in different formats and styles, creating an inconsistent professional image.

- **Approval tracking gaps:** Whether an architect had approved a submitted schedule, whether a client had signed off on a variation, and what the outcome of a supplier negotiation was could only be determined by searching through individual email threads.

### 2.6 Current State Summary: Key Metrics

The following metrics characterise the operational impact of the current state:

| Metric | Current State Estimate |
|---|---|
| Time to prepare a BOQ for a 200-door project | 12 to 20 hours |
| Time to prepare a purchase order set | 4 to 8 hours per project stage |
| Error rate in hardware specifications | Estimated 5 to 15% requiring correction post-delivery |
| Time to locate a specific project document | 15 minutes to 2 hours depending on age |
| Time to produce a variation cost summary | 2 to 6 hours |
| Number of concurrent projects manageable | Limited by coordination complexity |
| Management visibility into project status | Reactive (requires requesting updates from staff) |

---

## 3. Future State Vision

### 3.1 Vision Statement

The future state vision for Cemac Doors and Hardware is a digitally integrated business in which all project data is captured once, managed centrally, and accessible to all authorised staff from any location. The Building App realises this vision by providing a single platform that manages the full lifecycle of a door hardware project, from initial estimation through to final delivery and reporting.

### 3.2 Future State Capabilities

In the future state enabled by the Building App, Cemac will have the capability to:

**Scheduling and Specification:**
- Create and maintain a door and hardware schedule for any project size entirely within the Building App, with no need for Excel-based scheduling
- Apply hardware specifications consistently using the centralised product catalogue
- Import existing schedules from Excel templates for projects that are mid-stream at the time of system adoption
- Perform bulk editing operations on hundreds of doors simultaneously with full data integrity

**Reporting and BOQ:**
- Generate BOQ Cost, BOQ Sell, BOQ Unpriced, DXD Cost, DXD Sell, DXD Unpriced, and Combined variants of all supply reports in minutes rather than hours
- Produce professional, consistently formatted reports that can be submitted directly to clients and architects
- Generate variation reports showing the cumulative impact of all schedule changes

**Purchase Order Management:**
- Generate purchase orders directly from the schedule, eliminating manual re-entry
- Track purchase orders through approval, issue, and delivery stages
- Maintain a clear view of outstanding purchase order liability across all active projects

**Master Keying:**
- Manage master key schedules for complex commercial keying systems directly within the application
- Maintain an accurate key code database linked to the door schedule
- Generate keying schedule documentation for submission to locksmiths and key system suppliers

**Variation Management:**
- Record and track all schedule variations with a full audit trail
- Generate variation cost summaries for client submission
- Maintain a complete revision log showing the history of every change made to the project schedule

**Project and Portfolio Management:**
- Manage all active projects from a single dashboard
- View the status, progress, and key metrics of each project at a glance
- Assign staff to projects with appropriate role-based access controls

**Supplier and Product Management:**
- Maintain a centralised product catalogue with supplier linkages
- Manage supplier records centrally across all projects
- Track product options and pricing for consistent use across the business

**Architect and Client Management:**
- Maintain centralised records of architect and client contacts
- Link architects and clients to projects for consistent document addressing and professional presentation

### 3.3 Future State Operating Model

In the future state, the operating model for project delivery changes fundamentally:

- **Single source of truth:** All project data exists in one place, accessible to all authorised users simultaneously, with no version control issues or data duplication
- **Real-time collaboration:** Multiple staff members can work on the same project simultaneously from different locations
- **Automated reporting:** Reports that previously required hours of manual preparation are generated automatically from schedule data in minutes
- **Proactive management:** The project dashboard enables proactive management of the portfolio rather than reactive responses to individual project queries
- **Complete audit trail:** Every change to every project is recorded with a timestamp and user identity, providing a complete and reliable history for variation management, payment claims, and dispute resolution

---

## 4. Quantified Benefits Analysis

### 4.1 Time Savings - Estimating Function

The estimating function benefits most directly from the scheduling and BOQ preparation capabilities of the Building App.

**BOQ Preparation Time Savings:**

Prior to the Building App, preparing a complete BOQ for a medium-to-large project (200 to 400 doors) required 12 to 20 hours of manual spreadsheet work. This involved cross-referencing the door schedule with hardware specifications, manually calculating quantities, checking for errors, and formatting the output for client submission.

With the Building App, the same report is generated automatically from the schedule data in a matter of minutes. Assuming an average BOQ preparation saving of 14 hours per project (midpoint of the 8-20 hour saving range) and an estimator cost rate of $65 per hour:

| Metric | Value |
|---|---|
| Average BOQ time saving per project | 14 hours |
| Estimator cost rate | $65/hr |
| Cost saving per project (BOQ alone) | $910 |
| Projects per year (assumed) | 15 to 25 |
| Annual saving from BOQ efficiency | $13,650 to $22,750 |

**Schedule Preparation Time Savings:**

Manual door schedule preparation in Excel, including formula setup, formatting, and data entry, required substantial time investment. The Building App's streamlined entry interface and centralised product catalogue reduce this significantly. Estimated saving: 6 to 10 hours per project.

**Variation Cost Summary Time Savings:**

Preparing a variation cost summary from a manually maintained spreadsheet required 2 to 6 hours depending on the number and complexity of variations. The Building App's variation tracking and automated reporting reduces this to under 30 minutes per variation summary. Estimated saving: 2 to 5 hours per variation event, with multiple variation events per project.

### 4.2 Time Savings - Project Management Function

**Purchase Order Preparation:**

Manual purchase order preparation from schedule data required 4 to 8 hours per project stage. Direct generation from the Building App schedule reduces this to under an hour. Saving: 3 to 7 hours per purchase order cycle.

**Supplier Communication:**

The centralised supplier management and purchase order system reduces time spent on supplier communication and follow-up. Estimated saving: 2 to 4 hours per project per month during active project phases.

**Status Reporting:**

Preparing project status reports for management previously required gathering information from multiple spreadsheets and individuals. The Building App's project dashboard provides real-time status visibility without requiring staff to prepare separate reports. Estimated saving: 1 to 3 hours per project per month.

### 4.3 Error Reduction Value

**Hardware Specification Errors:**

The most significant financial risk in the legacy system was hardware specification errors that were only discovered at delivery or installation. A misspecified door closer, incorrect lock cylinder, or wrong hinge size can result in:

- Supplier return and replacement costs ($50 to $500+ per item depending on the product)
- Project delay costs if the correct item must be re-ordered and delivered
- Installation rework costs if incorrect hardware was partially fitted
- Client relationship damage and potential contract penalty exposure

Estimating conservatively that specification errors affected 5% of door openings on an average project, and that each error cost an average of $200 to $400 to rectify (supply, return freight, administration time, and installation delay), the annual cost of specification errors on a portfolio of 15 to 25 projects with an average of 200 doors each was substantial:

| Metric | Value |
|---|---|
| Average doors per project | 200 |
| Error rate (estimated) | 5% |
| Errors per project | 10 |
| Average cost per error | $300 |
| Error cost per project | $3,000 |
| Projects per year | 15 to 25 |
| Annual error cost | $45,000 to $75,000 |

Even a 50% reduction in specification error rates through the Building App's centralised product catalogue and structured entry interface would represent an annual saving of $22,500 to $37,500.

**BOQ Calculation Errors:**

Spreadsheet formula errors in BOQ calculations could result in incorrect payment claims being submitted, either leaving money on the table or creating disputes with clients. The Building App's automated calculation eliminates this class of error entirely.

### 4.4 Staff Productivity Improvements

Beyond direct time savings on specific tasks, the Building App delivers broader productivity improvements through:

- **Reduced context switching:** Staff no longer need to navigate between multiple disconnected tools (spreadsheets, Door Detailer, paper files, email) to complete a single work task
- **Faster information retrieval:** Any project record is findable in seconds through the application's search functionality
- **Reduced rework:** Errors that previously required substantial rework are prevented at the point of entry
- **Improved coordination:** Real-time multi-user access eliminates handoff delays and version control conflicts

Quantifying these broader productivity improvements conservatively at an additional 20% improvement in overall project administration efficiency, and applying this to the estimated total administrative labour cost of managing 15 to 25 projects per year, yields a significant additional annual benefit.

### 4.5 Intangible Benefits

In addition to quantified financial benefits, the Building App delivers important intangible benefits:

- **Enhanced professional reputation:** Consistent, professional documentation and reports strengthen Cemac's reputation with architects and clients
- **Staff satisfaction and retention:** Staff working with modern, fit-for-purpose tools are more satisfied and less likely to leave the business
- **Scalability:** The Building App can support significant growth in project volume without proportional increases in administrative staff
- **Risk reduction:** The complete audit trail and centralised documentation reduce Cemac's legal and contractual risk exposure
- **Knowledge retention:** Project knowledge is captured in the system rather than residing in individual spreadsheets or staff memories, reducing the impact of staff turnover

---

## 5. Cost Analysis

### 5.1 Development Investment

| Category | Hours Range | Cost Range (at $85/hr) |
|---|---|---|
| Solution Design and Discovery | 90 to 110 hrs | $7,650 to $9,350 |
| Database Design | 80 to 100 hrs | $6,800 to $8,500 |
| Software Development | 400 to 460 hrs | $34,000 to $39,100 |
| Training and Testing | 40 to 50 hrs | $3,400 to $4,250 |
| Project Management | 30 to 40 hrs | $2,550 to $3,400 |
| **Total** | **640 to 760 hrs** | **$54,400 to $64,600** |

*Note: A 15% early-order discount was offered, reducing the effective investment.*

### 5.2 Internal Labour Costs

In addition to the direct development investment, Cemac incurred internal labour costs associated with the development programme, including:

- Staff time spent in requirements workshops and interviews
- Time spent reviewing and providing feedback on design prototypes and development builds
- Time spent participating in user acceptance testing
- Time spent in training sessions
- Management time spent overseeing the programme

These internal labour costs are estimated at 80 to 120 hours of combined staff time across all individuals involved, at an average blended cost rate of approximately $55 per hour, representing an additional $4,400 to $6,600 of internal investment.

### 5.3 Ongoing Operational Costs

Following the initial development investment, ongoing operational costs for the Building App are expected to include:

- **Hosting and infrastructure costs:** Cloud hosting for the application and database
- **Maintenance and support:** Periodic maintenance, bug fixes, and minor enhancements
- **Future development:** Planned Stage 2 and potential Stage 3 enhancements

These ongoing costs are modest relative to the development investment and the operational benefits delivered.

### 5.4 Opportunity Cost

The development programme required the involvement of key Cemac staff in requirements gathering, review, and testing activities. During the development period, these staff members' time was partially diverted from other productive activities. However, this opportunity cost was judged to be outweighed by the need to ensure the application was built correctly and would meet real operational needs.

---

## 6. Risk Assessment

### 6.1 Risks of NOT Building the Application

The decision to commission the Building App was in part driven by the escalating risks associated with maintaining the status quo. The following risks were identified for the scenario in which no action was taken:

**Operational Risk - Escalating Error Rates:**
As Cemac's project portfolio grows, the volume of manual data entry required in the spreadsheet-based workflow grows proportionally. Error rates were expected to increase rather than decrease as project complexity and volume grew, leading to increasing costs of specification errors, rework, and client disputes.

**Operational Risk - Capacity Constraints:**
The manual, spreadsheet-based approach was approaching its practical limits in terms of the number of concurrent projects that could be managed effectively. Without investment in a better system, Cemac's growth would be constrained by administrative capacity rather than market demand.

**Financial Risk - Payment Claim Errors:**
BOQ calculation errors in manual spreadsheets created a risk of under-claiming on payment claims, leaving revenue unrecovered. A single under-claimed BOQ on a major project could represent a loss of tens of thousands of dollars.

**Strategic Risk - Competitive Disadvantage:**
If Cemac's competitors adopted more advanced project management and scheduling tools while Cemac continued with manual approaches, the competitive gap in efficiency, speed, and professional presentation would widen over time.

**People Risk - Staff Knowledge Loss:**
Critical project knowledge embedded in individual spreadsheets and the tacit knowledge of staff members represented a significant vulnerability. The departure of a key staff member could result in significant loss of project knowledge that was not captured in any centralised system.

**Technology Risk - Legacy System Failure:**
The Door Detailer legacy desktop application was operating on ageing technology with no active maintenance. A hardware failure, software incompatibility, or operating system upgrade could render it non-functional with no clear path to recovery, potentially disrupting Cemac's estimating capability at a critical time.

### 6.2 Risks of Building the Bespoke Application

The following risks were identified for the development project itself and assessed with proposed mitigations:

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Development cost overrun | Medium | Medium | Fixed-rate engagement with clear scope; change control process |
| Delivery delay | Medium | Medium | Phased delivery approach (Stage 1 and Stage 2); milestone-based progress tracking |
| Requirements mismatch | Medium | High | Intensive requirements engineering upfront; iterative review during development |
| User adoption resistance | Low | Medium | Early involvement of key staff in requirements; training programme |
| Data migration complexity | Medium | Medium | Excel template import capability developed to support migration |
| Third-party dependency | Low | Medium | Development partner assessed as financially stable and technically capable |
| Technology obsolescence | Low | Low | Web-based architecture on modern, widely-supported technology stack |

### 6.3 Risk Comparison

Comparing the two risk profiles, the risks of not building the application were assessed as materially higher than the risks of proceeding with development. The escalating operational risks of the status quo, combined with the strategic risks of competitive disadvantage and capacity constraints, presented a more significant threat to Cemac's business than the manageable development and adoption risks associated with the Building App project.

---

## 7. Options Considered

### 7.1 Option 1: Status Quo - Continue with Existing Tools

**Description:** Continue operating with Excel spreadsheets, the Door Detailer, and paper-based processes with no significant change.

**Assessment:** Rejected. The status quo was assessed as unsustainable given the growth trajectory of Cemac's project portfolio. Error rates, coordination inefficiencies, and the escalating risk of the legacy Door Detailer application were assessed as creating unacceptable operational and financial risk.

### 7.2 Option 2: Enhanced Spreadsheet Approach

**Description:** Invest in developing more sophisticated Excel spreadsheets, potentially with macros and VBA automation, to reduce manual effort and improve data consistency.

**Assessment:** Rejected. While enhanced spreadsheets could address some specific pain points, they could not resolve the fundamental limitations of the approach: no concurrent multi-user access, no centralised project visibility, no integration, no audit trail, and the inherent fragility of large, complex spreadsheet workbooks. The investment required to develop and maintain sophisticated spreadsheets would be significant, with limited long-term benefit.

### 7.3 Option 3: Generic Construction Management Software

**Description:** Adopt a commercially available generic construction management software platform such as those used widely in the Australian construction industry.

**Assessment:** Rejected. Generic construction management platforms are designed for builders, contractors, and project managers, not for specialist subcontractors and suppliers in the door hardware domain. They provide no specialised door scheduling, hardware specification, master keying, or BOQ/DXD reporting capabilities. Significant customisation would be required to approximate the functionality needed, at a cost comparable to or exceeding bespoke development, while still not fully meeting Cemac's specific requirements.

### 7.4 Option 4: Doors by LSC (Domain-Specific Off-the-Shelf)

**Description:** Adopt Doors by LSC, a commercially available door management software product that was the most directly relevant off-the-shelf option identified during market research.

**Assessment:** Evaluated in depth and ultimately rejected. While Doors by LSC provided relevant domain functionality (door entry, keying, quote preparation, variation summary), it was found to be insufficient for Cemac's specific operational requirements in several key respects:

- Limited web-based access capability
- Insufficient multi-user and multi-project management functionality
- Reporting capabilities that did not match Cemac's BOQ/DXD reporting requirements
- Limited ability to customise to Cemac's specific workflows
- Insufficient supplier integration capability
- No purchase order management capability meeting Cemac's requirements
- Licensing and cost structure that did not represent value relative to bespoke development

Full details of the Doors by LSC evaluation are documented in the Competitor Analysis and Reference Software Evaluation Report.

### 7.5 Option 5: Bespoke Development (Selected)

**Description:** Commission the development of a bespoke, cloud-based web application built specifically for Cemac's operational requirements.

**Assessment:** Selected. Bespoke development was assessed as the only option capable of delivering all of Cemac's requirements in an integrated platform that would support long-term growth and operational efficiency. The investment was justified by the quantified operational benefits and the strategic value of a proprietary platform.

---

## 8. Strategic Alignment

### 8.1 Alignment with Business Goals

The Building App is directly aligned with Cemac Doors and Hardware's core business goals:

- **Operational excellence:** The application delivers the tools required to manage commercial door hardware projects efficiently, accurately, and professionally
- **Business growth:** By removing administrative capacity constraints, the application enables Cemac to grow its project portfolio without proportional increases in administrative overhead
- **Client service quality:** Faster, more accurate reporting and more professional documentation improve the service experience for architects, clients, and builders
- **Staff capability:** Equipping staff with modern, purpose-built tools improves their capability, efficiency, and job satisfaction
- **Risk management:** The comprehensive audit trail and centralised data management reduce operational, financial, and legal risk

### 8.2 Alignment with Industry Trends

The Building App aligns with broader trends in the Australian construction industry:

- **Digital transformation:** The construction industry is undergoing significant digital transformation, with increasing adoption of cloud-based project management, digital documentation, and integrated data systems
- **BIM and digital design:** Growing use of Building Information Modelling in the design phase creates opportunities for digital data exchange that the Building App positions Cemac to participate in
- **Client expectations:** Architects, principal contractors, and end clients increasingly expect digital, traceable, and professionally presented documentation from their subcontractors and suppliers

---

## 9. Decision Criteria

The decision to proceed with bespoke development of the Building App was evaluated against the following criteria:

| Criterion | Weighting | Assessment |
|---|---|---|
| Meets all functional requirements | Critical | Only bespoke development meets all requirements |
| Financially justified | Critical | Quantified benefits significantly exceed investment |
| Technically feasible | High | Web-based development well within the capability of the engaged development partner |
| Implementable within the business | High | Phased implementation with training programme manages adoption risk |
| Scalable for future growth | High | Cloud-based architecture scales readily |
| Delivers competitive advantage | Medium | Proprietary platform provides lasting advantage |
| Manages key risks | High | Risk profile of bespoke development superior to status quo |

All critical criteria were met by the bespoke development option. The business case was assessed as sound and the decision to proceed was made.

---

## 10. Recommendation and Justification

### 10.1 Recommendation

The recommendation to commission the Building App as a bespoke, cloud-based web application, developed by Wrappr Technologies Pty Ltd through All in IT Solutions at an investment of $54,400 to $64,600, was assessed as the correct business decision and was proceeded with.

### 10.2 Justification

The justification for this recommendation rests on the following key pillars:

1. **No adequate off-the-shelf alternative exists.** A thorough market research and evaluation process confirmed that no commercially available product could meet Cemac's specific operational requirements. The most relevant domain-specific product, Doors by LSC, was evaluated and found insufficient. The investment in bespoke development is therefore justified by the absence of a satisfactory alternative.

2. **The quantified financial benefits substantially exceed the investment.** Conservative estimates of time savings in estimating, project management, and reporting alone indicate that the investment is recoverable within the first two years of operation. Error reduction savings and productivity improvements strengthen the financial case further.

3. **The risks of not acting are greater than the risks of acting.** The escalating operational risks of the status quo, including error rates, capacity constraints, and legacy system vulnerability, were assessed as presenting a more significant threat to the business than the manageable development risks.

4. **The investment creates lasting strategic value.** A proprietary, purpose-built platform is a strategic asset that delivers competitive advantage, supports business growth, and retains value over the long term.

5. **The development approach is sound.** The phased development approach, the intensive requirements engineering process, and the involvement of experienced construction industry software specialists give confidence that the application will meet requirements and be delivered to a high quality standard.

---

## 11. Implementation Approach

### 11.1 Phased Delivery

The Building App was delivered in two stages:

**Stage 1 - Core Application:**
All core scheduling, reporting, purchase order, master keying, variation management, project management, and administration modules.

**Stage 2 - Enhanced Features:**
Notifications and Preferences modules providing enhanced user experience and configurability.

This phased approach allowed the core operational benefits to be realised quickly, while managing scope and investment across the programme.

### 11.2 Change Management

Staff adoption of the Building App required a considered change management approach:

- Key staff were involved in requirements definition and iterative review throughout the development process, building ownership and familiarity with the application before it went live
- Training sessions were provided to all users as part of the Training and Testing phase
- The development partner provided ongoing support during the initial adoption period
- The integrated Technical Support module (support tickets and live chat) provides ongoing in-application assistance

### 11.3 Data Migration

Legacy project data migration was addressed through the Full Schedule Import module, which accepts data from standardised Excel templates. This allowed existing project schedules to be migrated into the Building App without complete data re-entry, reducing the cost and disruption of transition.

---

## 12. Governance and Accountability

### 12.1 Programme Governance

The Building App development programme was governed by:

- **Sponsor:** Ali Tawfiek, General Manager, Cemac Doors and Hardware
- **Key business representatives:** George Phillips (george@building.com.au) and John Assaf (john@building.com.au), providing operational guidance and review
- **Development partner:** Wrappr Technologies Pty Ltd (ABN 16 617 165 152), engaged through All in IT Solutions (AIT, ABN 46 158 826 414)

### 12.2 Progress Oversight

Progress was tracked against agreed milestones, with regular review meetings between Cemac representatives and the development partner. Scope changes were managed through a formal change control process to maintain budget and schedule discipline.

### 12.3 Quality Assurance

Quality assurance was addressed through:

- Systematic testing against documented requirements during the Training and Testing phase
- User acceptance testing with Cemac staff prior to go-live
- Defect tracking and resolution before acceptance of each development phase

---

*Cemac Doors and Hardware*
*Unit 9, 7-29 Bridge Road, Stanmore NSW Australia*
*PO Box 4, Petersham NSW 2049*
