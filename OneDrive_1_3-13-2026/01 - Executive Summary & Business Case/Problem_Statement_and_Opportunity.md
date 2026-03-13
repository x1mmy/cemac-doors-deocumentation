# Problem Statement and Opportunity: Building App

**Cemac Doors and Hardware**
Unit 9, 7-29 Bridge Road, Stanmore NSW Australia
PO Box 4, Petersham NSW 2049

---

## Table of Contents

1. [Introduction](#introduction)
2. [Operational Context](#operational-context)
3. [Detailed Problem Analysis](#detailed-problem-analysis)
   - 3.1 Managing Hundreds of Doors Per Project
   - 3.2 Hardware Specification Errors
   - 3.3 Manual BOQ Preparation
   - 3.4 No Centralised Project Visibility
   - 3.5 Managing Multiple Concurrent Projects
   - 3.6 Supplier Communication Inefficiencies
   - 3.7 Payment Claim Preparation Challenges
   - 3.8 QA and ITP Tracking
   - 3.9 Master Keying Schedule Management
   - 3.10 Variation Tracking Failures
   - 3.11 Purchase Order Management
   - 3.12 Product and Supplier Data Management
   - 3.13 Architect and Client Management
   - 3.14 User Access and Role Management
4. [Cumulative Operational Impact](#cumulative-impact)
5. [The Opportunity](#the-opportunity)
6. [Summary of Requirements Arising from Problems](#summary-of-requirements)

---

## 1. Introduction

This document provides a detailed analysis of the operational problems that Cemac Doors and Hardware faced prior to the development of the Building App. Each problem is examined in terms of its nature, the specific operational activities it affected, the root causes that gave rise to it, and the quantified or estimated operational impact it had on the business.

The purpose of this analysis is twofold. First, it establishes the genuine business need that justified the investment in bespoke software development. Second, it provides a clear mapping between the problems identified and the capabilities delivered by the Building App, demonstrating that the development was driven by real, documented operational necessity rather than speculative or discretionary investment.

The problems documented here were identified through a structured requirements gathering process involving multiple rounds of interviews and workshops with Cemac staff across all relevant roles, including the General Manager (Ali Tawfiek), Estimators (including David Farr), Project Managers, and administrative staff (including Adam Sultan). This research phase was a significant and deliberate component of the overall development investment, requiring substantial time from both internal Cemac staff and the development partner.

---

## 2. Operational Context

### 2.1 Nature of Cemac's Business

Cemac Doors and Hardware is a specialist commercial door hardware supplier operating in the Australian construction industry. The company's core business involves:

- **Tendering and estimation:** Reviewing architectural drawings and schedules to prepare competitive tenders for door hardware supply on commercial construction projects
- **Project management:** Managing the delivery of awarded contracts from schedule preparation through to supply and installation
- **Hardware scheduling and specification:** Preparing detailed door schedules that specify the precise hardware required for each door opening on a project
- **Supplier procurement:** Sourcing hardware products from specialist suppliers and managing purchase orders, deliveries, and returns
- **Master keying:** Designing and managing key suite systems for commercial buildings, coordinating with key system suppliers
- **Reporting and documentation:** Preparing Bills of Quantities, DXD reports, variation summaries, and other documentation required by clients, architects, and principal contractors
- **Compliance documentation:** Managing fire door compliance records and other certification requirements

### 2.2 Project Scale and Complexity

Commercial door hardware projects managed by Cemac vary significantly in scale, from small fitout projects with fewer than 50 door openings to major commercial or institutional projects with 400 or more door openings. A typical medium-to-large project involves:

- 150 to 400 individual door openings
- 5 to 20 distinct hardware sets, each specifying multiple items
- 10 to 40 different hardware product categories per set
- 3 to 10 different supplier relationships for a single project
- Multiple stages of purchase orders and deliveries
- 5 to 30 variations over the life of the project
- A master keying schedule with multiple key suites and dozens of individual key codes

Managing this volume of data and coordination accurately across multiple concurrent projects using manual tools was the fundamental challenge facing the business.

---

## 3. Detailed Problem Analysis

### 3.1 Problem: Managing Hundreds of Doors Per Project

**Nature of the Problem:**

Each door opening on a commercial project is an individual specification unit requiring precise hardware definition. Attributes that must be tracked for each door include:

- Door number and location
- Door type (fire, acoustic, standard, access-controlled, etc.)
- Frame type and material
- Door size, thickness, and weight
- Finish and colour specifications
- Hardware set assignment
- Individual hardware item overrides where the standard set does not apply
- Fire rating requirements
- Access control requirements
- Notes and special instructions

In a project with 300 door openings, this represents thousands of individual data points that must be entered, checked, and maintained accurately throughout the project lifecycle.

**Legacy Approach and Its Failures:**

The legacy approach used a Microsoft Excel spreadsheet with one row per door opening and one column per hardware attribute or item. Managing this spreadsheet presented multiple challenges:

- **Data entry volume:** Entering all attributes for 300 doors is a substantial data entry task prone to fatigue-related errors. A single missed cell or miskeyed value could result in a misspecified door.

- **Formula complexity:** Hardware items had to be calculated against hardware set definitions using complex spreadsheet formulas. As the schedule grew larger and more complex, these formulas became increasingly fragile.

- **Bulk editing limitations:** If a hardware specification needed to change for a group of doors (e.g., changing the door closer model for all fire doors in a particular zone), each door had to be individually updated in the spreadsheet. There was no bulk editing capability.

- **Search and filter limitations:** Finding all doors of a specific type, or all doors assigned to a particular hardware set, required manual filtering in Excel, which was cumbersome and unreliable on large files.

**Operational Impact:**

The time required to set up and maintain a door schedule for a large project in Excel was estimated at 20 to 40 hours for initial entry, plus ongoing maintenance time as the project evolved. Errors discovered late in the project lifecycle (at delivery or installation) cost an average of $200 to $500 each to rectify, and a large project might have 10 to 30 such errors, representing a direct cost of $2,000 to $15,000 per project.

**Opportunity:**

The Building App's core scheduling module addresses this problem directly with a dedicated door entry interface, a centralised hardware set system, bulk editing capabilities, and comprehensive search and filter functionality.

---

### 3.2 Problem: Hardware Specification Errors

**Nature of the Problem:**

Hardware specification errors occur when an incorrect product is specified for a door opening. Common error types include:

- **Wrong product:** Specifying a product that is technically incorrect for the door type (e.g., a non-fire-rated closer on a fire door)
- **Wrong variant:** Specifying the correct product category but the wrong model, size, finish, or function
- **Missing item:** Omitting a required hardware item from the specification
- **Duplicate item:** Specifying the same item type twice
- **Set mismatch:** Applying the wrong hardware set to a door, so the entire complement of hardware is incorrect

**Root Causes:**

Hardware specification errors in the legacy system arose from multiple root causes:

- Manual data entry in a spreadsheet environment with no validation against a product catalogue
- Copying and pasting between cells introducing errors in bulk operations
- Out-of-date hardware set definitions in the spreadsheet not reflecting current product availability
- Inconsistent product naming conventions between different staff members
- No system-enforced check that specified products existed in the supplier catalogue
- Difficulty performing a complete review of a large spreadsheet to identify anomalies

**Operational Impact:**

Hardware specification errors had the following direct operational impacts:

- **Incorrect purchase orders:** An error in the schedule flowed through to incorrect purchase orders, resulting in the wrong products being ordered from suppliers
- **Delivery of incorrect products:** Incorrect products ordered and delivered to site had to be returned and replaced, incurring freight, supplier restocking fees, and administrative costs
- **Installation delays:** If the correct products were not available when the installation crew arrived on site, installation had to be delayed, potentially creating contractual consequences
- **Client relationship damage:** Repeated specification errors damaged Cemac's professional reputation with architects and principal contractors
- **Variation disputes:** If an error was identified after variations had been raised, it could be difficult to distinguish genuine variation items from correction of original specification errors, creating billing disputes

**Estimated Annual Cost:**

Conservatively estimating 10 specification errors per medium project, 20 projects per year, and an average rectification cost of $250 per error, the estimated annual cost of specification errors was $50,000. The Building App's centralised product catalogue and structured entry interface were designed to substantially reduce this figure.

---

### 3.3 Problem: Manual BOQ Preparation

**Nature of the Problem:**

A Bill of Quantities (BOQ) is a document that lists all materials required for a project stage, along with quantities, prices, and totals. In the commercial door hardware context, a BOQ is submitted with payment claims to justify the claimed amounts, and may also be submitted to architects and clients for approval of supply scope.

**The Manual Process:**

The manual BOQ preparation process involved:

1. Taking the completed door schedule spreadsheet as the source document
2. Identifying all unique hardware items across all door openings
3. Calculating the total quantity of each item required across the entire project
4. Entering these quantities into a separate BOQ template spreadsheet
5. Applying pricing to each item from a separate price list document
6. Calculating extended prices (quantity multiplied by unit price) for each line item
7. Calculating section totals and the overall project total
8. Formatting the BOQ document for professional presentation
9. Reviewing the entire document for errors before submission

For a project with 200 to 400 doors and 15 to 30 unique hardware item categories, this process involved creating a BOQ with 200 to 600 individual line items. Manual preparation took 12 to 20 hours per BOQ, and projects typically required multiple BOQs at different project stages and in different format variants.

**Specific BOQ Variants Required:**

Cemac was required to produce multiple variants of the BOQ and related reports:

- **BOQ Cost:** Showing cost pricing for internal use
- **BOQ Sell:** Showing sell pricing for client submission
- **BOQ Unpriced:** For architectural review without pricing disclosure
- **DXD Cost, DXD Sell, DXD Unpriced:** Door-by-door format variants of the same data
- **Combined Cost, Combined Sell, Combined Unpriced:** Aggregated variants combining BOQ and DXD formats
- **Variation equivalents of each:** Showing the impact of variations in each report format

Producing all of these variants manually was completely impractical. In practice, only selected variants were produced, and the manual effort required to do so was still substantial.

**Operational Impact:**

The excessive time required for manual BOQ preparation had the following operational impacts:

- **Delayed payment claims:** Slow BOQ preparation delayed the submission of payment claims, delaying revenue recognition and creating cash flow pressure
- **Limited submission variants:** The practical impossibility of producing all required report variants manually meant that Cemac could not always provide the specific format requested by architects and clients
- **Error risk in calculations:** Formula errors in manual spreadsheet calculations could result in incorrect amounts claimed or disclosed
- **Staff bottleneck:** BOQ preparation was a specialised skill concentrating significant effort on one or two staff members, creating a bottleneck and vulnerability to staff absence

---

### 3.4 Problem: No Centralised Project Visibility

**Nature of the Problem:**

Prior to the Building App, there was no single system through which management could obtain an overview of all active projects, their status, outstanding tasks, and key metrics. Project information was distributed across:

- Individual staff members' knowledge and workloads
- Multiple spreadsheet files on individual computers and shared drives
- Email threads in individual mailboxes
- Paper files in physical filing systems

**Operational Impact:**

The absence of centralised visibility had the following operational consequences:

- **Reactive management:** Management was unable to proactively identify at-risk projects. Problems became visible only when they escalated to a point where staff sought help, by which time significant cost or delay may already have occurred.

- **Inaccurate resourcing:** Without visibility into the workloads associated with each project, it was difficult to accurately plan staff allocation and identify when capacity was being exceeded.

- **Reporting overhead:** Preparing management reports on project status required gathering information from multiple individuals and consolidating it manually, consuming significant management and staff time.

- **Knowledge silos:** Project knowledge resided in individuals rather than in a system, making it difficult for management or a substitute staff member to quickly understand the status of a project that was normally managed by someone else.

- **Financial visibility gaps:** There was no systematic view of purchase order commitments, outstanding supplier payments, or supply progress across all projects, limiting the accuracy of cash flow planning.

---

### 3.5 Problem: Managing Multiple Concurrent Projects

**Nature of the Problem:**

Cemac typically manages 15 to 25 concurrent active projects at any given time, each at different stages of the project lifecycle. Managing this volume of concurrent projects using disconnected manual tools placed enormous coordination demands on management and project managers.

**Specific Coordination Challenges:**

- **Schedule coordination:** Different projects' door schedules were stored in different files with different formats and naming conventions, making it time-consuming to locate, open, and understand the status of any particular project
- **Deadline management:** Tracking submission deadlines, delivery dates, and payment claim milestones across 15 to 25 projects simultaneously was extremely challenging without a centralised system
- **Cross-project product consistency:** Applying consistent hardware specifications and supplier relationships across multiple projects was difficult when each project's schedule was managed in isolation
- **Priority management:** Balancing the competing demands of multiple projects in different stages, without a centralised view of workloads and deadlines, frequently led to reactive rather than planned work patterns

**Operational Impact:**

The difficulty of managing multiple concurrent projects was a significant constraint on Cemac's growth ambitions. The administrative overhead of maintaining manual systems for a large project portfolio was consuming an increasing proportion of staff time, leaving less capacity for new business development and client service activities. The Building App's multi-project dashboard and centralised project management capability directly address this constraint.

---

### 3.6 Problem: Supplier Communication Inefficiencies

**Nature of the Problem:**

Commercial door hardware projects involve purchasing from multiple specialist suppliers. A typical project may require procurement from 5 to 15 suppliers including:

- Lockset and lock cylinder suppliers
- Door closer suppliers
- Hinge suppliers
- Exit device suppliers
- Door seal and acoustic seal suppliers
- Access control equipment suppliers
- Master key system suppliers

Each of these supplier relationships requires specific procurement documents, delivery coordination, and return management.

**Legacy Approach and Its Failures:**

In the legacy environment, supplier procurement was managed through:

- Manual purchase order documents prepared in Word or Excel and sent by email
- Verbal and email communication to track delivery timing
- Paper-based delivery dockets matched against orders upon delivery
- Manual tracking of back-orders and incomplete deliveries

This approach failed in several important respects:

- There was no system-level visibility into what had been ordered from which supplier, in what quantity, and at what stage of delivery
- Purchase order documents were prepared by manually transferring quantities from the door schedule spreadsheet, introducing transcription error risk
- When schedule changes occurred mid-project, purchase orders that had already been sent needed to be manually reviewed and updated, creating risk of over-ordering, under-ordering, or ordering the wrong products
- There was no automated mechanism to alert management when a purchase order had not been fulfilled by its expected delivery date

---

### 3.7 Problem: Payment Claim Preparation Challenges

**Nature of the Problem:**

Payment claims in construction projects must be substantiated by detailed documentation showing the work performed or materials supplied and the amounts claimed. For Cemac, payment claims are typically supported by BOQ and DXD reports showing the hardware supplied in the relevant period, along with variation claims for any approved changes to the original scope.

**The Manual Process and Its Challenges:**

Preparing a payment claim in the legacy environment required:

1. Identifying all hardware supplied in the claim period from delivery records and spreadsheet data
2. Reconciling supply records against the schedule to determine what percentage of each line item had been supplied
3. Manually calculating the claim amounts for each line item
4. Preparing the BOQ report showing quantities and values
5. Preparing variation summaries for any variations approved during the period
6. Formatting all documentation for submission to the principal contractor

This process was extremely time-consuming, typically requiring 8 to 16 hours of combined effort from estimating and project management staff. Errors in the process could result in under-claiming (leaving revenue unrecovered) or over-claiming (creating compliance and relationship risks). The absence of a reliable audit trail for variations made variation claims particularly challenging to substantiate.

---

### 3.8 Problem: QA and ITP Tracking

**Nature of the Problem:**

Fire doors and other safety-critical door types require compliance documentation demonstrating that the specified hardware meets the required performance standards under the relevant Australian Standards. This documentation must be maintained and available for inspection by building certifiers.

**The Legacy Challenge:**

In the legacy environment, fire door compliance and ITP documentation was managed through a combination of paper records, product technical data sheets, and notes in spreadsheets. There was no systematic approach to:

- Recording which doors had fire rating requirements
- Tracking which compliance certificates applied to which products specified on which doors
- Generating compliance reports for building certifier submission
- Flagging when a specified product change might affect fire compliance

The absence of integrated compliance tracking created risk that non-compliant hardware might be specified or supplied without triggering an appropriate review, potentially exposing Cemac to liability and clients to building certification problems.

---

### 3.9 Problem: Master Keying Schedule Management

**Nature of the Problem:**

Master keying systems for commercial buildings are sophisticated security systems in which individual keys, master keys, grand master keys, and site keys are designed to operate specific combinations of cylinders. A complex commercial building may have:

- A site key (operates all cylinders)
- One or more grand master keys (operates all cylinders in a section)
- Multiple master keys (operates all cylinders in a sub-section or floor)
- Dozens to hundreds of individual key codes (operates one or a limited number of cylinders)

Each door with a keyed cylinder must be assigned a key code, and the relationship between key codes, master keys, and grand master keys must be designed to meet the security requirements of the building. This design is documented in a master keying schedule.

**The Legacy Challenge:**

Master keying schedules were managed in separate documents (typically Word tables or Excel spreadsheets) disconnected from the main door schedule. This created the following problems:

- **Synchronisation errors:** When a door was added, removed, or renumbered in the main schedule, the corresponding update to the master keying schedule had to be made manually. Synchronisation failures meant the keying schedule could be out of date with the door schedule.

- **No audit trail:** Changes to the keying schedule were not tracked with timestamps or user attribution, making it impossible to determine the history of keying decisions.

- **Complexity management:** For large projects with 50 or more distinct key codes, managing the schedule in a spreadsheet or Word table became very difficult, increasing the risk of conflicts or errors in key code assignments.

- **Supplier coordination:** The keying schedule had to be translated into a format suitable for submission to the key system supplier, which required manual reformatting and checking.

The Building App's dedicated Master Keying module addresses these challenges by managing the keying schedule as an integrated part of the project data, linked to the door schedule.

---

### 3.10 Problem: Variation Tracking Failures

**Nature of the Problem:**

Project variations are changes to the original scope of supply agreed in the contract. In commercial construction, variations are extremely common, with large projects routinely accumulating 20 to 50 or more variation events over the project lifecycle. Each variation must be:

- Identified and documented at the time the change is made
- Costed for the price impact (additional cost or credit)
- Submitted to the architect or principal contractor for approval
- Applied to the schedule when approved
- Included in payment claims at the appropriate time
- Tracked cumulatively to provide a complete picture of scope changes

**The Legacy Approach and Its Failures:**

Variation tracking in the legacy environment was managed through a combination of:

- Narrative emails to architects and clients
- Notes in the project spreadsheet
- Separate variation log spreadsheets maintained by project managers

This approach failed because:

- **No immutable record:** Changes to the schedule spreadsheet overwrote previous versions, making it impossible to reconstruct the original scope or the history of changes
- **Disconnected variation log:** The variation log was maintained separately from the schedule, requiring manual synchronisation and creating risk of divergence
- **No automatic costing:** Variation impacts had to be manually calculated by cross-referencing the original and revised specifications
- **Approval tracking gaps:** There was no systematic mechanism to track whether a submitted variation had been approved, rejected, or was awaiting response
- **Cumulative variation errors:** Across a project with many variations, the cumulative cost impact was difficult to calculate accurately from manual records, leading to payment claim disputes

**Operational Impact:**

Variation tracking failures had significant financial consequences. A single disputed variation on a large project could represent $5,000 to $50,000 in contested revenue. Without a reliable audit trail, resolving these disputes required significant management time and sometimes resulted in Cemac conceding valid claims it could not substantiate.

---

### 3.11 Problem: Purchase Order Management

**Nature of the Problem:**

Generating and tracking purchase orders was a labour-intensive manual process that created multiple risks:

- **Transcription errors:** Quantities transcribed manually from the door schedule to the purchase order document introduced the risk of error, potentially resulting in incorrect quantities ordered
- **Missed updates:** When schedule changes occurred after purchase orders were sent, the orders needed to be reviewed and updated. Without a system linking the schedule to the orders, changes were sometimes missed.
- **No visibility into order status:** There was no system-level view of which purchase orders had been sent, which had been fulfilled, and which had outstanding items
- **Supplier reference management:** Managing supplier product codes across multiple orders to multiple suppliers simultaneously was cumbersome and error-prone

---

### 3.12 Problem: Product and Supplier Data Management

**Nature of the Problem:**

Cemac's product catalogue comprises hundreds of hardware products from dozens of suppliers. Each product has multiple attributes including:

- Product code and description
- Supplier and supplier product code
- Pricing (cost and sell)
- Product category and type
- Applicable door types and use cases
- Finish options and variants

Managing this product data consistently across multiple projects, in a manual spreadsheet environment, was extremely difficult. Product data in one project's spreadsheet might be out of date with current supplier pricing, creating pricing inconsistencies across projects. New products added by a supplier would need to be manually added to every future project's spreadsheet, creating significant duplication of effort.

---

### 3.13 Problem: Architect and Client Management

**Nature of the Problem:**

Cemac works with dozens of architects and client organisations across its project portfolio. Managing contact records for these external stakeholders was handled informally through individual address books and email history. This created:

- **Inconsistent contact data:** Different staff members might have different versions of an architect's contact details, leading to documents being sent to incorrect addresses
- **No project linkage:** There was no systematic way to identify all projects associated with a specific architect or client
- **Historical record gaps:** When staff left the business, their contact records and communication history for architect and client relationships left with them

---

### 3.14 Problem: User Access and Role Management

**Nature of the Problem:**

As Cemac's business grew, the number of staff members who needed to access project data increased. Managing what information different staff members could access, and ensuring that access was appropriate to their role, was not possible in a spreadsheet environment. All staff with access to the shared network drive could access all project spreadsheets, with no ability to restrict access based on role or project assignment.

This created:

- **Data security risk:** Sensitive commercial information (pricing, contract terms) was accessible to all network users
- **Data integrity risk:** Any user could inadvertently or deliberately modify data in any project file
- **No accountability:** There was no way to determine which user had made a particular change to a shared spreadsheet

---

## 4. Cumulative Operational Impact

### 4.1 Aggregated Impact Assessment

The problems documented above did not operate in isolation. They interacted and compounded each other to create a cumulative operational burden significantly greater than any individual problem in isolation. Consider a typical scenario:

A project manager receives a notification from an architect that a block of 40 doors needs to have the hardware set changed due to a design revision. The project manager must:

1. Locate the current version of the door schedule spreadsheet (risk: version control issues)
2. Filter the relevant doors in Excel (risk: filter errors)
3. Manually update the hardware specification for all 40 doors (risk: data entry errors)
4. Update the BOQ spreadsheet to reflect the changed quantities (risk: formula errors)
5. Calculate the variation cost manually (risk: calculation errors)
6. Prepare a variation submission document (time: 2 to 3 hours)
7. Email the variation to the architect (no tracking of approval status)
8. Update the master keying schedule if key requirements changed (risk: synchronisation errors)
9. Review and potentially update affected purchase orders (risk: missed updates)
10. Update the variation log (risk: divergence from schedule)

Each of these steps was manual, error-prone, and time-consuming. The Building App's integrated approach collapses this workflow to a small fraction of the time and eliminates the structural causes of most of the identified error risks.

### 4.2 Total Estimated Annual Impact

Summing the estimated annual operational impact of the documented problems:

| Problem Area | Estimated Annual Cost |
|---|---|
| Specification error rectification | $45,000 to $75,000 |
| Excess BOQ preparation time | $25,000 to $40,000 |
| Excess purchase order preparation time | $10,000 to $20,000 |
| Variation tracking and dispute resolution | $20,000 to $50,000 |
| Management reporting overhead | $10,000 to $20,000 |
| Data retrieval and version control waste | $10,000 to $20,000 |
| **Total estimated annual cost** | **$120,000 to $225,000** |

Against this estimated annual cost, the one-time development investment of $54,400 to $64,600 represents an extremely strong business case.

---

## 5. The Opportunity

### 5.1 The Case for Transformation

The scale and nature of the operational problems documented above established a compelling case for transformation. The specific opportunity that the Building App addresses is:

**To replace a collection of disconnected, error-prone, manual tools and processes with a single integrated, cloud-based platform that manages the full lifecycle of a commercial door hardware project, eliminating the root causes of the identified operational problems and enabling Cemac to manage a larger, more complex project portfolio with greater accuracy, efficiency, and professionalism.**

### 5.2 Why Bespoke Development Was Required

The opportunity could not be captured through any combination of off-the-shelf software products. As documented in the Competitor Analysis and Market Research documents, no existing product provided an integrated solution to the full range of operational problems identified. The most relevant available product (Doors by LSC) addressed some scheduling aspects but left major gaps in project management, reporting, purchase order management, and multi-user collaboration.

Bespoke development was the only approach capable of:

- Addressing all identified operational problems in an integrated platform
- Reflecting Cemac's specific workflows and business rules
- Providing the specific reporting formats (BOQ, DXD, Combined, in Cost/Sell/Unpriced variants) required by Cemac's clients and architects
- Supporting the role-based access control structure appropriate to Cemac's business
- Providing the scalability required to support Cemac's growth ambitions

---

## 6. Summary of Requirements Arising from Problems

The problems documented in this analysis gave rise to the following high-level requirements for the Building App:

| Problem | Primary Requirement | Delivered Module |
|---|---|---|
| Managing hundreds of doors per project | Structured door entry with validation and bulk editing | Schedule Layout, Schedule Actions for Doors |
| Hardware specification errors | Centralised product catalogue with structured entry | Product List, Admin Console - Inventory |
| Manual BOQ preparation | Automated multi-variant report generation | Supply Module (BOQ/DXD/Combined) |
| No centralised project visibility | Multi-project dashboard with real-time status | Main Dashboard, Project Dashboard |
| Managing concurrent projects | Centralised project management | My Projects, Admin Console - All Projects |
| Supplier communication inefficiencies | Integrated purchase order management | Purchase Orders |
| Payment claim preparation | Automated BOQ and variation reporting | Supply Module, Variations Tab |
| QA and ITP tracking | Door attribute tracking with compliance fields | Schedule Layout |
| Master keying management | Dedicated keying schedule module | Master Keying |
| Variation tracking | Immutable variation audit trail | Variations Tab, Revision Log |
| Purchase order management | Direct generation from schedule data | Purchase Orders |
| Product data management | Centralised admin-managed product catalogue | Admin Console - Inventory, Suppliers |
| Architect and client management | Centralised contact management modules | Admin Console - Architect/Client Management |
| User access and role control | Role-based access control system | Admin Console - User Roles, User Management |

This mapping demonstrates that each of the 25 major modules delivered by the Building App was motivated by documented operational problems identified through the requirements research process.

---

*Cemac Doors and Hardware*
*Unit 9, 7-29 Bridge Road, Stanmore NSW Australia*
*PO Box 4, Petersham NSW 2049*
