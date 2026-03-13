# UX Research Report
## Building App - Cemac Doors and Hardware

**Prepared for:** Cemac Doors and Hardware, Stanmore NSW
**Project:** Building App (app.building.com.au)
**Development Partner:** Wrappr Technologies Pty Ltd (ABN 16 617 165 152) via AIT (ABN 46 158 826 414)
**Classification:** Internal R&D Documentation

---

## Table of Contents

1. Executive Summary
2. Research Objectives
3. Research Scope and Boundaries
4. Research Methodology
5. Participant Profiles
6. Findings by User Type
7. Workflow Analysis
8. Existing Tool Evaluation
9. Competitor and Market Evaluation
10. Mental Models of Construction Industry Professionals
11. Consolidated Pain Points
12. User Needs Summary
13. Key Insights That Shaped Design Decisions
14. How Each Finding Was Addressed in the Application Design
15. Research Limitations and Caveats
16. Conclusions

---

## 1. Executive Summary

This report documents the user experience research conducted in support of the design and development of the Building App, a bespoke web-based door scheduling and hardware management platform commissioned by Cemac Doors and Hardware. The research was conducted prior to and during the early design phase of the project, with the explicit goal of ensuring that the application would reflect the genuine needs, workflows, and mental models of the people who would use it daily.

The research revealed a construction industry business operating under significant operational strain caused by the inadequacy of its existing toolset. Manual Excel spreadsheets, a legacy desktop application called Door Detailer, and an array of paper-based processes were collectively failing to meet the demands of a growing commercial project portfolio. Staff across all roles reported frustration, inefficiency, and a lack of confidence in data accuracy. The research provided clear, evidence-based direction for the design and architecture of the new system.

Key findings across all user groups included: the criticality of the schedule as the central operational artefact; the need for multi-user real-time access to project data; the importance of accurate cost visibility at all stages of a project; the requirement for role-appropriate views and access controls; and the need for an interface that matched the language and workflows of the Australian commercial door and hardware industry.

---

## 2. Research Objectives

The primary objectives of this research programme were as follows:

**2.1 Understand Existing Workflows in Depth**

Before designing any feature or interface, the research team sought to develop a comprehensive understanding of how work actually gets done at Cemac Doors and Hardware. This required looking beyond stated processes to observe actual practice, including informal workarounds, undocumented steps, and the points at which tools and processes broke down.

**2.2 Identify Pain Points and Friction**

The research aimed to catalogue, with specificity and evidence, the points of pain experienced by different staff members in their day-to-day work. Pain points were documented at both the task level (e.g., entering hardware data into a spreadsheet) and the process level (e.g., coordinating information between estimators and project managers).

**2.3 Understand Mental Models**

Construction industry professionals develop over time a set of mental models that govern how they understand and navigate their work. Understanding these models was essential to designing an application that felt intuitive rather than foreign. Key mental models included: how a project is structured (building, levels, areas, individual doors); how hardware is organised and specified; how cost estimation works; and how project progress is tracked.

**2.4 Define User Needs for Each Role**

The research aimed to produce a clear set of needs statements for each primary user role, grounded in observed behaviour and expressed preferences. These needs statements then served as the benchmark against which design decisions were evaluated.

**2.5 Evaluate Existing and Alternative Tools**

The research included a structured evaluation of the tools currently in use (Excel, Door Detailer) and a candidate replacement product (Doors by LSC). This evaluation was used to inform both the decision to build a bespoke system and the specific features that system would need to include.

**2.6 Surface Latent Requirements**

Beyond stated requirements, the research sought to identify needs that users had not explicitly articulated but which became apparent through observation and analysis. These latent requirements often proved to be among the most significant drivers of design decisions.

---

## 3. Research Scope and Boundaries

The research covered all primary user roles within Cemac Doors and Hardware's operations as they related to project scheduling, hardware management, cost estimation, supply processing, and project reporting. The research did not extend to customer-facing processes, financial accounting systems, or logistics and freight operations, which were considered out of scope for the initial application development.

Fieldwork was conducted at Cemac's Stanmore NSW premises. All staff who were identified as likely users of the new system were included in the research programme.

---

## 4. Research Methodology

A mixed-methods research approach was employed, combining qualitative and observational techniques to develop a rich and detailed understanding of user needs. The following methods were used:

**4.1 Semi-Structured Interviews**

Individual interviews were conducted with each staff member identified as a likely user of the new system. Interviews were semi-structured, meaning that a consistent core set of topics was covered with each participant while allowing the conversation to follow threads relevant to each person's particular role and experience. Interview topics included: daily workflow and task sequences; tools currently used and their perceived strengths and weaknesses; sources of frustration in the current system; information needs at different stages of a project; and aspirations for an improved system.

Interviews ranged in duration from forty-five minutes to approximately ninety minutes depending on the complexity of the role and the depth of information provided. All interviews were conducted in a private setting to encourage candid responses. Notes were taken during each interview and reviewed immediately afterwards to capture additional context while memory was fresh.

**4.2 Contextual Observation and Workflow Shadowing**

In addition to interviews, direct observation of staff performing their normal work tasks was conducted. This method, sometimes called contextual inquiry or workflow shadowing, is particularly valuable because it reveals what people actually do rather than what they say they do. In practice, there was often a meaningful gap between the two, revealing workarounds and informal practices that interviewees had not thought to mention because they had become so habitual as to be invisible.

Observation sessions were conducted for each primary user type. Observers sat alongside participants as they worked, asking clarifying questions at natural breakpoints, and taking detailed notes on the sequences of actions, the information sources consulted, the tools used, and the moments at which confusion or frustration arose.

**4.3 Artefact Collection and Analysis**

Physical and digital artefacts used in the current workflow were collected and analysed. These included: Excel spreadsheet templates used for costing and hardware tracking; paper-based schedules and door lists; email threads used to communicate project information between roles; and printed reports generated from the Door Detailer application. Artefact analysis provided insight into the data structures that users were working with, the level of detail they required, and the informal conventions that had grown up around imperfect tools.

**4.4 Tool Walkthrough Sessions**

The research team conducted structured walkthrough sessions of the tools currently in use, with participants narrating their actions and decisions as they worked through representative tasks. These sessions were particularly valuable for understanding the Door Detailer application, which had been in use for a number of years and around which significant informal expertise had developed. Participants were asked to demonstrate how they used the tool for typical scenarios, and the research team documented both the workflow and the points at which the tool's limitations caused participants to deviate to other tools or manual processes.

**4.5 Competitive Product Evaluation - Doors by LSC**

A structured evaluation of the Doors by LSC software product was conducted. This evaluation was carried out by senior staff members who were given access to the product and asked to assess it against a set of criteria derived from the workflow research. The evaluation covered: feature completeness relative to Cemac's needs; interface usability; Australian industry alignment; reporting capabilities; pricing and licensing; and implementation feasibility. Findings from this evaluation are documented in Section 8 of this report.

**4.6 Requirement Elicitation Workshops**

Following the initial research phase, a series of collaborative workshops were conducted with key staff members to translate research findings into candidate system requirements. These workshops used techniques including structured brainstorming, feature prioritisation exercises (MoSCoW method - Must Have, Should Have, Could Have, Won't Have), and scenario walkthroughs to progressively refine and validate the emerging picture of what the new system would need to do.

---

## 5. Participant Profiles

The following staff members participated in the research programme. Roles are described in functional terms to ensure the research record reflects the nature of their contribution to the project.

**5.1 General Manager**

The General Manager holds overall responsibility for Cemac's commercial performance and strategic direction. In the context of the research, the GM's perspective was particularly important for understanding the business-level requirements for visibility, reporting, and control. The GM expressed a strong need to be able to see, at any point in time, the total value of work in progress across all active projects, the status of individual projects, and key metrics that would allow informed business decisions. The GM also articulated the aspiration for a system that would reduce dependence on individual staff members for critical business information.

**5.2 Estimator(s)**

Estimators are responsible for interpreting construction drawings and specifications, producing door and hardware schedules, generating quantities, and producing cost estimates for inclusion in project bids. The estimator role is the most data-intensive role in the business and the one most directly impacted by the limitations of the existing toolset. Estimators spend the majority of their working time either creating and maintaining spreadsheets or working within the Door Detailer application. Research with estimators focused on understanding the detail of their workflow, the data they need to manage, and the points at which the current tools fall short.

**5.3 Project Manager(s)**

Project Managers are responsible for the delivery of awarded projects, from order placement through to site delivery and installation. Their information needs are different from estimators in important respects: where estimators need to create and structure project data, project managers need to access, track, and update existing project data as a project progresses. PMs interact with suppliers, site managers, and the Cemac warehouse team, and they need to be able to record and track deliveries, manage variations, and report on project status.

**5.4 Warehouse and Supply Staff**

Warehouse and supply staff are responsible for processing incoming stock, managing inventory, and ensuring that project-specific hardware is available when needed. Their interaction with the scheduling system is primarily at the point of recording supply against project requirements. The research revealed that this group had been largely excluded from the digital tools used by estimators and project managers, relying instead on paper-based dockets and verbal communication. The opportunity to bring this group into the digital system was identified as a significant operational improvement.

**5.5 Administrative Staff and the Admin Role**

Administrative staff, and the system administrator role more broadly, have responsibility for maintaining system integrity, managing user access, and supporting the smooth operation of the system across all user groups. Research with administrative users focused on understanding what system management capabilities they would need, including user creation and role assignment, management of shared reference data (products, suppliers, standard specifications), and access to cross-project reporting.

---

## 6. Findings by User Type

### 6.1 General Manager

**Current Challenges**

The General Manager reported that obtaining an accurate picture of business performance at any given time was a time-consuming and unreliable process. Project data was distributed across multiple individual spreadsheets maintained by different staff members, meaning that assembling a consolidated view required collecting and reconciling information from several sources. This process was time-consuming, relied on staff being available and having up-to-date files, and was prone to inconsistencies arising from different staff members using different conventions or formats.

The GM expressed frustration that the business lacked a single source of truth for project data. Decisions about staffing, purchasing, and bidding strategy were being made on the basis of information that was known to be potentially incomplete or out of date.

**Specific Needs Identified**

- A consolidated view of all active projects, their status, and their total value, accessible at any time without needing to request information from individual staff members.
- The ability to drill down from a high-level project list into the detail of any individual project.
- Visibility of key business metrics: total project portfolio value, number of active projects, number of products in use, number of clients, number of architects.
- The ability to monitor user activity at a high level, including who is accessing the system and what changes have been made.
- Confidence that the data being viewed is current and accurate, because all users are working in the same system.

**Mental Model**

The GM's mental model of the business was that of a portfolio of projects, each with a value, a status, and a set of key people responsible for it. The desired system experience was analogous to a dashboard on a vehicle: a set of clear, immediately readable indicators that provide an at-a-glance picture of the overall state of affairs, with the ability to look more closely at any individual component when needed.

---

### 6.2 Estimator

**Current Challenges**

The estimator experience was the most richly documented aspect of the research, both because the estimator role is the most central to the application's core function and because the pain points were numerous and significant.

**Spreadsheet Dependency**

Estimators were maintaining large, complex Excel spreadsheets for each project. These spreadsheets served multiple purposes simultaneously: they were used as the door schedule (listing each door with its type, size, fire rating, and hardware specification), as a cost estimation tool (calculating quantities and costs from the schedule data), and as a reference document shared with project managers once a project was awarded. The dual use of spreadsheets as both scheduling and costing tools created significant complexity, as changes to one part of the document had implications for other parts, and the linkages between cells were fragile and prone to breaking.

**Errors and Version Control**

The most commonly reported source of frustration was errors arising from manual data entry and the absence of robust version control. Estimators described scenarios in which a formula was accidentally overwritten, a row was deleted inadvertently, or a colleague had modified a shared file without the original author's knowledge. Because spreadsheets were stored on shared drives with no version history or change tracking, recovering from such errors was often impossible without rebuilding the affected section from scratch.

**Duplication of Effort**

Each new project required creating a new spreadsheet, typically by copying and modifying an existing one. Over time, a proliferation of slightly different spreadsheet templates had developed, with different staff members using different versions, leading to inconsistencies in data structure and formula behaviour. The time spent on spreadsheet housekeeping, error-checking, and reconciliation was substantial and represented a significant operational cost.

**Door Detailer Limitations**

The legacy Door Detailer desktop application was used alongside spreadsheets for some aspects of the scheduling process. However, participants reported a number of significant limitations. The application was a single-user desktop application, meaning that only one person could access a project file at a time. Project files were stored locally or on a shared drive, creating both access and version control challenges. The interface was considered dated and unintuitive by users who had joined the company in recent years. The reporting capabilities were limited and did not produce outputs in a format easily usable for client-facing documents or for handover to the project management team.

**Hardware Specification Complexity**

Hardware specification for commercial doors is a technically complex domain. A single door may require dozens of individual hardware items, each with specific product codes, finishes, functions, and installation requirements. Keeping track of this complexity across a project with dozens or hundreds of doors was a major cognitive and organisational challenge. Estimators described the mental effort required to ensure consistency - for example, ensuring that all doors of a given type received the same hardware specification, and that changes to a hardware specification were propagated correctly across all affected doors.

**Specific Needs Identified**

- A structured schedule interface that organises doors as rows and hardware as columns, consistent with the established mental model of the trade.
- The ability to apply hardware specifications to multiple doors simultaneously, reducing the effort of specifying similar doors.
- A product database from which hardware items can be selected, rather than requiring manual entry of product codes and descriptions.
- Automatic calculation of quantities and costs from schedule data.
- Real-time saving and multi-user access, eliminating version control problems.
- The ability to generate a Bill of Quantities (BOQ) report and a purchase order directly from the schedule data.
- Clear visual differentiation between different door types, specification statuses, and other categorical distinctions.
- A fast, efficient interface for the high-volume task of adding and specifying doors.

**Mental Model**

The estimator's mental model of a project was as a hierarchical structure: a project contains one or more buildings, a building has levels, a level has areas, and each area contains a set of doors. Each door has a type (the door leaf and frame specification) and a hardware set (the collection of hardware items fitted to that door). The schedule is the canonical representation of this structure, and it is the artefact around which all other project work is organised.

---

### 6.3 Project Manager

**Current Challenges**

Project managers reported a different set of challenges from estimators, reflecting the different nature of their work. Where estimators are primarily engaged in creating and structuring project data, project managers are engaged in tracking, updating, and reporting on project progress.

**Information Access**

A consistent theme in PM interviews was difficulty accessing up-to-date project information. Because the primary project data lived in spreadsheets maintained by estimators, project managers often had to request a copy of the relevant file, which might not reflect the most recent changes. The handover process from estimation to project management was informal and inconsistent, with some critical information not making the transition reliably.

**Variation Management**

Variations (changes to a project after the initial contract has been agreed) were managed through email chains, which were difficult to search, easy to miss, and provided no systematic record of what had changed, when, and why. Project managers expressed a need for a structured way to record variations that linked them clearly to the affected doors or hardware items, captured the commercial impact, and created an auditable record.

**Supply Tracking**

Tracking the supply of hardware against project requirements was managed through a combination of email, phone calls, and handwritten notes. There was no systematic record of what had been delivered, what was outstanding, and what was on back-order. This lack of visibility created uncertainty and, in some cases, led to project delays caused by incomplete deliveries that were not identified in time for remediation.

**Specific Needs Identified**

- Access to the live project schedule, with the ability to see the current specification for any door without needing to contact the estimator.
- A structured mechanism for recording and tracking variations, including the commercial impact of each variation.
- The ability to record supply deliveries against specific doors or purchase order lines, providing visibility of what has been delivered and what remains outstanding.
- Project-level reporting that summarises progress, outstanding items, and key metrics.
- Notification of changes to projects they are managing.

---

### 6.4 Warehouse and Supply Staff

**Current Challenges**

Warehouse and supply staff were the user group most removed from the existing digital systems. Their interaction with project information was largely mediated by physical paperwork - delivery dockets, picking lists, and handwritten notes. This created a significant information gap between the digital world of the project schedule and the physical world of the warehouse and delivery process.

**Recording Deliveries**

The process of recording a delivery against a project was entirely manual, involving checking items received against a paper order, noting discrepancies by hand, and then communicating the result verbally or by email to the relevant project manager. There was no systematic way to update project records directly from the supply process, meaning that the project schedule never reflected the current delivery status.

**Specific Needs Identified**

- A simple, accessible interface for recording deliveries against specific projects and orders.
- Clear, straightforward navigation to the relevant project and order without needing detailed knowledge of the project structure.
- The ability to record partial deliveries and note outstanding items.

---

### 6.5 Administrators

**Current Challenges**

The administrative function in the existing system was largely informal. There was no formal user management, no access control, and no systematic management of shared reference data. Anyone with access to the shared drive could in principle access and modify any project file. This created both security concerns and data integrity risks.

**Specific Needs Identified**

- Formal user management: the ability to create, modify, and deactivate user accounts.
- Role-based access control: the ability to assign users to roles that determine what they can see and do within the system.
- Management of shared reference data: products, suppliers, standard hardware specifications.
- Cross-project reporting: visibility of all projects, all users, and key business metrics.
- Audit capability: the ability to see what changes have been made and by whom.

---

## 7. Workflow Analysis

### 7.1 Estimation Workflow

The estimation workflow was mapped in detail through a combination of interviews and workflow shadowing. The following describes the workflow as it existed at the time of research, with annotations identifying the pain points at each stage.

**Stage 1: Receipt of Project Documents**

Project documents (architectural drawings, hardware schedules, specifications) are received from the architect or builder, typically by email or via a document management portal. The estimator downloads and organises these documents into a project folder on the shared drive. At this stage, a new project folder is created manually and a new spreadsheet is started, typically by copying the most recent version of the standard template.

Pain points: Time spent on folder creation and spreadsheet setup; inconsistency between different staff members' folder structures and spreadsheet templates; risk of starting with an outdated template.

**Stage 2: Door Schedule Creation**

The estimator works through the architectural drawings, identifying all door openings and entering them into the spreadsheet. Each door is given a reference number consistent with the drawing, and its type, size, and fire rating are recorded. Hardware is specified for each door, either by reference to a hardware schedule in the specification documents or through the estimator's professional judgement. Hardware items are entered manually, with product codes and descriptions typed in.

Pain points: Extremely time-consuming; high risk of transcription error; no validation of product codes; difficulty ensuring consistency for similar doors; no automatic linking between door type and hardware specification.

**Stage 3: Costing**

Once the schedule is complete, the estimator applies cost data. In the spreadsheet model, this involves either manually entering unit costs for each hardware item or relying on lookup formulas that reference a separate price list. The costing process is tightly coupled to the schedule structure, meaning that any structural change to the schedule (adding rows, reordering doors) has the potential to break formula linkages.

Pain points: Formula fragility; manual price updates required when supplier prices change; risk of stale price data; difficulty validating totals.

**Stage 4: BOQ Generation and Reporting**

From the completed and costed schedule, the estimator generates a Bill of Quantities report. In the current system, this is done by a combination of manual aggregation (using pivot tables or manual summation in Excel) and copy-pasting into a Word document or PDF for client submission.

Pain points: Time-consuming; prone to errors in the aggregation step; formatting is inconsistent between staff members; the process must be repeated if the schedule changes after the initial BOQ is generated.

**Stage 5: Handover to Project Management**

When a project is awarded, the completed schedule and BOQ are handed over to the project management team. This handover is informal and may involve simply sharing the relevant spreadsheet files or emailing copies. There is no structured transition that ensures the PM team has access to all relevant information in a current and organised form.

Pain points: Information loss during handover; PM team may not receive all relevant context; no guarantee that the PM is working from the most current version of the schedule.

### 7.2 Project Management Workflow

**Stage 1: Project Initiation**

On award of a project, the project manager receives the schedule and BOQ from the estimator and begins the process of project setup. This involves establishing contact with the builder, confirming the delivery programme, and placing initial orders with hardware suppliers.

**Stage 2: Order Placement**

Purchase orders are generated based on the BOQ. In the current system, this is done manually in accounting or procurement software that is separate from the scheduling system, requiring re-entry of data that already exists in the schedule.

**Stage 3: Progress Monitoring**

As hardware is ordered, received, and delivered, the PM maintains a separate tracking record alongside the schedule. This tracking record is typically maintained in a separate spreadsheet tab or document, and is not automatically linked to the schedule.

**Stage 4: Variation Management**

When changes are required (additions, deletions, substitutions), the PM negotiates with the builder or architect and records the agreed variation. The process of updating the schedule to reflect variations is manual and not systematically linked to the variation approval record.

**Stage 5: Project Completion and Reporting**

At project completion, the PM prepares a project report summarising what was delivered, any variations, and the final cost. This process is entirely manual.

---

## 8. Existing Tool Evaluation

### 8.1 Microsoft Excel - Strengths and Limitations

**Strengths**

Excel was valued for its familiarity, flexibility, and the fact that every staff member already knew how to use it. It allowed each estimator to develop their own approach to structuring the schedule, and it could be adapted relatively quickly to accommodate unusual project requirements.

**Limitations**

The research identified the following significant limitations:

- Single-user access: only one person can edit a file at a time without version conflicts, even when files are stored on shared drives.
- No data validation: product codes, door types, and other categorical data can be entered in any format, leading to inconsistency.
- Formula fragility: complex formula structures are easily broken by seemingly simple operations such as inserting rows or columns.
- No audit trail: there is no record of who made what changes to a file or when.
- No structured reporting: generating reports requires manual effort and is not automated.
- No user access control: anyone with file access can read or modify anything.
- Scalability limits: very large schedules (projects with hundreds of doors) cause performance degradation.
- Calculation errors are possible and have occurred in practice, with financial consequences.

### 8.2 Door Detailer - Strengths and Limitations

**Strengths**

Door Detailer was designed specifically for the door and hardware industry and therefore aligned well with the conceptual domain. Users who had been with Cemac for a number of years had developed significant proficiency with the tool and valued its domain-specific capabilities.

**Limitations**

- Single-user, single-machine desktop application: no concurrent access, no remote access.
- Outdated interface that newer staff found difficult to learn and use.
- Limited reporting capabilities that did not meet current business requirements.
- No integration with other systems.
- No vendor support or ongoing development.
- Export capabilities were limited and required significant post-processing.
- No cloud storage or automatic backup.

### 8.3 Doors by LSC - Evaluation Findings

The Doors by LSC software product was evaluated as a potential replacement system. A structured evaluation was conducted by senior Cemac staff, covering the following areas:

**Feature Coverage**

Doors by LSC provided a reasonable feature set for basic door scheduling. However, it lacked several capabilities that Cemac considered essential, including:

- The ability to generate purchase orders directly from the schedule in a format compatible with Cemac's supplier relationships and ordering processes.
- Sufficiently flexible reporting to produce outputs in the formats required by Cemac's clients.
- Hardware specification capabilities that matched the breadth and complexity of Cemac's product range.
- Multi-user concurrent access with appropriate role-based permissions.
- Integration with Cemac's existing systems or the ability to import/export in compatible formats.

**Australian Industry Alignment**

While Doors by LSC was designed for the door industry, it was not specifically designed for the Australian commercial construction market. Some of the terminology, product categorisation schemes, and specification conventions used in the software did not align with Australian standards and practices, which would have required ongoing manual workarounds.

**Customisation Limitations**

The evaluation found that Doors by LSC offered limited customisation capability. Adapting the system to Cemac's specific workflows would have required significant effort and, in some areas, was simply not possible within the constraints of the software's architecture.

**Conclusion of Evaluation**

Based on the evaluation, the assessment was that Doors by LSC would not meet Cemac's needs sufficiently to justify the cost of implementation, training, and the ongoing workarounds that would be required. The evaluation reinforced the case for developing a bespoke system tailored precisely to Cemac's requirements.

---

## 9. Competitor and Market Evaluation

Beyond Doors by LSC, the research team conducted a broader scan of the available tools and platforms in the door and hardware scheduling space to determine whether any existing product could meet Cemac's needs without bespoke development.

The broader evaluation confirmed that the market for purpose-built door scheduling and hardware management software is a niche one, and that available products fell into two categories: generic construction management platforms (which lacked the domain-specific functionality for door and hardware scheduling) and specialised door scheduling tools (which lacked the enterprise features, reporting capability, and customisation that Cemac required). No existing product was found that could meet the full set of requirements identified through the research process.

This finding provided strong justification for the decision to commission bespoke development.

---

## 10. Mental Models of Construction Industry Professionals

Understanding the mental models held by users was central to designing an interface that would feel intuitive and require minimal re-learning of conceptual structures. The following mental models were identified as particularly important:

**10.1 The Project as Hierarchy**

Construction professionals understand a project as a hierarchical structure. At the top level is the project itself. Below that are buildings (for multi-building sites). Below buildings are levels or floors. Below levels are areas or zones. At the lowest level are individual door openings. This hierarchy is deeply embedded in the way construction documents are organised and in the mental shortcuts that experienced practitioners use to navigate large and complex projects.

The application design needed to reflect and support this hierarchical mental model, allowing users to navigate from the project level down to individual doors and back up again in a way that felt natural and consistent with the structure of the work.

**10.2 The Schedule as the Central Artefact**

In the commercial door and hardware industry, the schedule is the canonical project document. It is the single place where all door and hardware information is captured, and all other documents (BOQs, purchase orders, delivery schedules) are derived from it. This mental model was universal among experienced practitioners and meant that the schedule interface had to be the heart of the application, not a secondary or peripheral feature.

**10.3 Hardware Sets and Door Types**

Experienced estimators do not think about hardware item by item for each individual door. Instead, they think in terms of door types (a categorisation based on the door's function, construction, and hardware requirements) and hardware sets (a collection of hardware items appropriate for a given door type). A hardware set might be defined once and applied to all doors of a given type, with variations recorded only where a specific door differs from the type standard. This mental model has significant implications for the design of the hardware specification workflow.

**10.4 Cost as a Running Total**

Estimators think about project cost not as a single figure produced at the end of the process, but as a running total that is continuously updated as items are added, modified, or removed. They expect to be able to see the current cost total at any point during the estimation process, and they use this running total as a check on the reasonableness of the estimate as it develops.

**10.5 Suppliers and Lead Times**

Project managers think about hardware in terms of its source (which supplier it comes from) and its lead time (how long it takes to procure). These attributes are directly relevant to project planning, and any system that fails to capture and surface them is of limited use for the PM workflow.

---

## 11. Consolidated Pain Points

The following table summarises the key pain points identified across all user groups and research methods.

| Pain Point | User Group(s) Affected | Severity | Root Cause |
|---|---|---|---|
| No multi-user concurrent access to project data | All | Critical | Spreadsheet/desktop app architecture |
| No version control or audit trail | All | Critical | Spreadsheet/desktop app architecture |
| Manual data entry with no validation | Estimator | Critical | Spreadsheet-based process |
| Formula fragility in spreadsheets | Estimator | High | Excel limitations |
| Time-consuming schedule creation | Estimator | High | No bulk operation support |
| Inconsistent use of product codes and descriptions | Estimator, PM | High | No central product database |
| Poor handover process from estimation to PM | Estimator, PM | High | No shared system |
| Manual variation tracking | PM | High | No structured variation management |
| No supply tracking against project requirements | PM, Warehouse | High | No integrated supply module |
| No consolidated business overview | GM, Admin | High | Data siloed in individual files |
| No automated reporting | All | Medium | Spreadsheet limitations |
| No role-based access control | Admin | Medium | No user management system |
| Outdated Door Detailer interface | Estimator | Medium | Legacy desktop application |
| Single-machine access to Door Detailer | Estimator | High | Desktop application architecture |
| Manual BOQ generation | Estimator | Medium | No automated reporting |
| Manual purchase order generation | PM | Medium | No integrated PO module |
| Difficulty searching and filtering project data | All | Medium | Spreadsheet limitations |
| No notification system | All | Medium | No shared system |
| No central product/price database | Estimator | Medium | No shared reference data |

---

## 12. User Needs Summary

Based on the research findings, the following consolidated user needs statements were developed. These served as the primary requirements input for the design and development process.

**12.1 General Manager / Business Owner**

- I need to see the total value and status of all active projects at a glance, without having to request this information from staff.
- I need to be confident that the data I am viewing is current and authoritative.
- I need the ability to drill down from a business overview to individual project detail.
- I need to monitor key business metrics over time.
- I need to be able to manage user access and ensure appropriate controls are in place.

**12.2 Estimator**

- I need to create a new project schedule quickly, with a structure that reflects the hierarchical nature of construction projects.
- I need a product database that I can select from, rather than having to type product codes and descriptions manually.
- I need to apply hardware specifications to multiple doors simultaneously.
- I need costs to be calculated automatically from my schedule data.
- I need to generate a BOQ report directly from my schedule, in a format suitable for client submission.
- I need to generate purchase orders directly from my schedule.
- I need to be able to see the total cost of my estimate at any point during the process.
- I need to be able to work in the schedule at the same time as my colleagues without version conflicts.
- I need to be confident that my data is saved and that I can recover from errors.

**12.3 Project Manager**

- I need access to the live project schedule without having to request a copy from the estimator.
- I need to record variations in a structured way, linked to the affected doors and hardware, with the commercial impact captured.
- I need to record supply deliveries against specific project requirements and track what is outstanding.
- I need to generate project progress reports.
- I need to be notified when changes are made to projects I am managing.

**12.4 Warehouse / Supply Staff**

- I need a simple interface for recording deliveries against projects.
- I need to be able to find the relevant project and order quickly.
- I need to record partial deliveries and note outstanding items.

**12.5 Administrator**

- I need to create, modify, and deactivate user accounts.
- I need to assign users to roles that control their access to system features and data.
- I need to manage shared reference data including products and standard specifications.
- I need visibility of all projects and all users.
- I need to maintain a global trash / recovery capability for accidentally deleted records.

---

## 13. Key Insights That Shaped Design Decisions

The research yielded a number of key insights that had significant influence on the design and development direction of the Building App. The most important of these are documented here.

**Insight 1: The Schedule Must Be the Core of the Application**

The research made unmistakably clear that the schedule is not one feature among many - it is the central operational artefact of the business. Every other feature of the application either feeds into the schedule or derives from it. This insight shaped the fundamental architecture of the application, ensuring that the schedule view is the most developed and polished part of the interface, and that all other modules (purchase orders, supply, reporting) are tightly integrated with it.

**Insight 2: Speed of Data Entry Is Critical**

Estimators spend very large amounts of time entering data into the schedule. Any inefficiency in this process is multiplied across hundreds of doors per project and dozens of projects per year. The research identified bulk operations (applying specifications to multiple doors at once, duplicating doors, importing from templates) as a critical capability for making the estimation process viable within commercial time constraints. This insight drove significant investment in the design and development of bulk operation features.

**Insight 3: The System Must Eliminate Version Control Problems Completely**

The problems caused by spreadsheet-based version control were among the most deeply felt frustrations identified in the research. The new system needed not merely to improve on this situation but to eliminate it entirely. This meant a cloud-based, real-time, single-source-of-truth architecture was non-negotiable. The system had to save automatically and continuously, and it had to be impossible (or at least extremely difficult) to have two people working on conflicting versions of the same project data.

**Insight 4: Role-Based Access Is Essential, Not Optional**

The research revealed that different users have fundamentally different needs in terms of what they need to see and do, and that some operations (deleting projects, modifying product databases, managing user accounts) should be restricted to authorised users. Implementing role-based access control was therefore not a nice-to-have feature but a fundamental requirement for a system that could be safely deployed across the organisation.

**Insight 5: The Interface Must Use Industry-Specific Terminology**

Users in the commercial door and hardware industry use specific terminology that is not necessarily self-evident to those outside the industry. The interface needed to use this terminology consistently and accurately, rather than imposing generic software labels on domain-specific concepts. This insight shaped everything from field labels to navigation menu items to report headings.

**Insight 6: Reporting Must Be Automated and Reliable**

The research identified the manual effort currently required to produce BOQs, purchase orders, and project reports as a major source of inefficiency and error. Automating these reporting functions was identified as a high-value opportunity that would save significant time and improve output quality.

**Insight 7: The Handover From Estimation to Project Management Must Be Seamless**

The research identified the handover from the estimator to the project management team as a significant point of information loss and inefficiency. Designing the system so that estimation and project management share the same project data, rather than requiring a formal handover of documents, was identified as a structural improvement that would benefit both teams.

---

## 14. How Each Finding Was Addressed in the Application Design

| Research Finding | Design Response |
|---|---|
| No multi-user concurrent access | Cloud-based architecture with real-time server-side data storage; no local file-based storage |
| Formula fragility in spreadsheets | All calculations performed server-side; no user-editable formula cells |
| No version control | Automatic saving on every change; change history retained; global trash for recovery |
| No product validation | Central product database with dropdown selection; no free-text product code entry |
| Slow schedule creation | Bulk door addition; copy door/hardware functions; template hardware sets |
| No consolidated business overview | Admin Console with widget cards showing live totals across all projects |
| Poor handover from estimation to PM | Single shared project record accessible to all authorised users in their appropriate roles |
| Manual variation tracking | Dedicated Variations module linked to schedule rows |
| No supply tracking | Supply module linked to purchase orders, recording deliveries against project lines |
| No automated reporting | Report generation engine producing BOQ, purchase order, and project reports |
| No role-based access control | Role system with Admin, Estimator, and Project Manager roles with appropriate permissions |
| Inconsistent terminology | Comprehensive review of all labels, tooltips, and headings against industry terminology |
| No notification system | Notification module (Stage 2) alerting users to project changes |
| Outdated Door Detailer interface | Modern, browser-based responsive interface with contemporary design conventions |

---

## 15. Research Limitations and Caveats

The research programme, while thorough, was conducted within the constraints of a commercial project schedule and budget. The following limitations should be noted:

- The participant group was limited to current Cemac staff. The system may also be used by future staff or contractors whose needs may differ in some respects.
- The research was conducted at a single point in time. Workflows and requirements evolve, and some aspects of the research findings may become less accurate as the business changes.
- Observation sessions were conducted during normal working conditions, which may not have captured the full range of scenarios users encounter (e.g., very large or complex projects, unusual project types, high-pressure deadline situations).
- The competitive evaluation of Doors by LSC was based on the version of the product available at the time of evaluation. Product improvements may have been made subsequently.

---

## 16. Conclusions

The UX research programme provided a clear, evidence-based foundation for the design and development of the Building App. The research confirmed that bespoke development was the appropriate solution given Cemac's requirements, and it provided detailed, actionable input for the design process. The research identified the schedule as the heart of the system, established the critical importance of multi-user access and version control, defined the specific needs of each user role, and provided the terminology and mental model framework within which the interface design was developed.

The research was conducted with rigour and thoroughness appropriate to the significance of the investment being made. The resulting application reflects the research findings directly and comprehensively.

---

*Cemac Doors and Hardware - Building App R&D Documentation*
*Confidential - Internal Use Only*
