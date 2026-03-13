# R&D Activity Log
## Cemac Doors and Hardware - Building App
### Wrappr Technologies Pty Ltd via AIT

---

## Document Purpose

This log records all research and development activities undertaken during the design, prototyping, and development of the Building App (app.building.com.au) for Cemac Doors and Hardware, Stanmore NSW. Each entry documents the systematic and investigative nature of the work performed, the hypotheses tested, the findings derived, and the impact those findings had on the final delivered system.

This document serves as a primary record of genuine R&D effort, demonstrating that the project involved substantial technical uncertainty, experimentation, iteration, and the acquisition of new knowledge - not merely the application of existing techniques.

---

## Activity Index

| Activity ID | Category | Title | Time Invested |
|-------------|----------|-------|---------------|
| RDA-001 | Research | Initial Needs Assessment and Requirements Gathering | 48 hrs |
| RDA-002 | Evaluation | Competitive Software Evaluation - Doors by LSC | 24 hrs |
| RDA-003 | Research | Broader Competitive Landscape Review | 16 hrs |
| RDA-004 | Research | Australian Construction Industry Workflow Research | 32 hrs |
| RDA-005 | Research | BOQ and DXD Terminology and Format Research | 20 hrs |
| RDA-006 | Research | ITP, QA, and Payment Claim Process Research | 12 hrs |
| RDA-007 | Experiment | Database Schema Design - Approach A (Flat Table) | 16 hrs |
| RDA-008 | Experiment | Database Schema Design - Approach B (Strict Normalisation) | 20 hrs |
| RDA-009 | Experiment | Database Schema Design - Approach C (Hybrid Many-to-Many) | 28 hrs |
| RDA-010 | Prototype | Schedule Grid Interface - Iteration 1 | 36 hrs |
| RDA-011 | Prototype | Schedule Grid Interface - Iteration 2 (Revised Layout) | 32 hrs |
| RDA-012 | Prototype | Schedule Grid Interface - Iteration 3 (Final Approach) | 28 hrs |
| RDA-013 | Experiment | Excel Import Library Evaluation | 24 hrs |
| RDA-014 | Experiment | Excel Import Parsing Logic Development | 32 hrs |
| RDA-015 | Experiment | Report Generation - Template Engine Approach | 20 hrs |
| RDA-016 | Experiment | Report Generation - Dynamic Generation Approach | 28 hrs |
| RDA-017 | Experiment | Bulk Operation Performance Testing | 24 hrs |
| RDA-018 | Design | User Role and Permission Model Design | 20 hrs |
| RDA-019 | Experiment | Authentication and Session Management Evaluation | 16 hrs |
| RDA-020 | Evaluation | UI Framework and Component Library Evaluation | 24 hrs |
| RDA-021 | Experiment | Performance Optimisation for Large Datasets | 32 hrs |
| RDA-022 | Design | Master Keying Schedule Logic Design | 24 hrs |
| RDA-023 | Design | Purchase Order Generation Approach Design | 20 hrs |
| RDA-024 | Design | Supply Tracking Workflow Design | 16 hrs |
| RDA-025 | Research | Fire Door Compliance and Regulatory Research | 12 hrs |
| RDA-026 | Experiment | Variation Audit Trail Architecture | 20 hrs |
| RDA-027 | Experiment | PDF Generation and Export Approach | 16 hrs |
| RDA-028 | Research | Master Keying Industry Standards Research | 12 hrs |

**Total Documented R&D Time: 652 hours**

---

## Detailed Activity Records

---

### RDA-001: Initial Needs Assessment and Requirements Gathering

**Activity ID:** RDA-001
**Category:** Research
**Time Invested:** 48 hours

#### Description
A structured programme of discovery sessions was conducted with key Cemac Doors and Hardware personnel across all user roles. This included on-site workshops at the Stanmore office, observation of existing workflows, document analysis, and structured interviews. The goal was to build a sufficiently detailed picture of current-state processes, pain points, and capability aspirations before any technical design work commenced.

#### Objective
To understand the true scope and depth of what Cemac required, which was not fully articulable by Cemac at project inception. It was understood from the outset that Cemac staff knew their processes intuitively but had not previously been required to document or rationalise them for software development purposes. The research objective was to extract implicit knowledge and translate it into explicit requirements.

#### Approach
- Conducted four structured workshops with estimators, project managers, and administrative staff
- Observed live usage of the existing Excel-based workflow for a complete door schedule job
- Observed usage of the legacy "Door Detailer" desktop application and documented its limitations
- Collected all existing Excel templates used for door schedules, hardware pricing, purchase orders, and BOQ reports
- Mapped existing data flows between Excel workbooks and manual hand-off processes
- Conducted open-ended interviews with the General Manager regarding strategic goals for the application
- Documented all identified pain points in a structured register
- Validated findings with Cemac staff via written summary and in a follow-up session

#### Findings
- Cemac's existing process involved at least five separate Excel workbooks per project, with manual data entry replicated across multiple files - creating significant duplication and error risk
- The Excel-based schedule lacked referential integrity; hardware quantities could be manually entered incorrectly without any validation
- Estimators were spending estimated 3-5 hours per project re-keying data that already existed in other parts of the workflow
- The "Door Detailer" legacy application lacked the ability to handle the full range of hardware types that Cemac now specifies, and had not been updated in many years
- Project managers had no reliable visibility into supply status without physically asking estimators or checking individual spreadsheets
- Purchase orders were generated manually in Word, re-typing data from Excel
- BOQ and DXD reports were generated by custom Excel macros that regularly broke when file formats changed
- The master keying schedule was managed entirely in a separate spreadsheet with no link to the door schedule
- No audit trail existed for changes to a schedule once a project commenced - variations were tracked in a separate log with no automated calculation
- Users expressed frustration with the manual calculation of variation costs, which was a source of disputes with clients
- The existing tools provided no mechanism to track whether ordered hardware had been delivered
- Admins had no centralised view of all projects and their statuses

#### Outcome
A comprehensive requirements register was produced, categorising 78 distinct functional requirements and 14 non-functional requirements. This document became the foundation for all subsequent design and development work. Several requirements that Cemac had not articulated at project commencement were identified through observation and surfaced for validation, resulting in scope refinement.

---

### RDA-002: Competitive Software Evaluation - Doors by LSC

**Activity ID:** RDA-002
**Category:** Evaluation
**Time Invested:** 24 hours

#### Description
A detailed technical and functional evaluation of "Doors by LSC", the most commonly referenced specialist door scheduling software package available in the Australian market. This evaluation was conducted to determine whether an off-the-shelf solution could meet Cemac's requirements, or whether bespoke development was justified.

#### Objective
To produce an evidence-based determination of whether "Doors by LSC" could be adopted by Cemac, and to identify any gaps that would prevent adoption. This was necessary to justify the significant investment in bespoke development.

#### Approach
- Obtained a trial licence for Doors by LSC and conducted a structured evaluation against the 78 requirements identified in RDA-001
- Attempted to replicate two representative Cemac jobs within the software to test real-world usability
- Documented all capability gaps, usability issues, and workflow mismatches
- Investigated the vendor's road map and support arrangements
- Assessed the import/export capabilities against Cemac's existing data formats
- Assessed the reporting output against Cemac's standard BOQ and DXD formats
- Consulted with another user of Doors by LSC to gather independent feedback

#### Findings
- Doors by LSC could not produce reports in the format that Cemac's clients and internal processes required. The BOQ and DXD output formats were proprietary and not configurable to match Cemac's established templates
- The software's hardware schedule approach was designed around a different workflow model - hardware was specified at the door type level rather than at the individual door level with exceptions, which did not match Cemac's practice
- No Excel import capability was present; all data must be entered manually within the application
- The purchase order module was rudimentary and did not support the multi-supplier, multi-project aggregation that Cemac required
- Master keying scheduling was not a feature of the product
- The variation tracking capability was minimal - it recorded that a variation existed but did not calculate variation costs automatically
- The supply tracking module was absent entirely
- The user interface was not web-based, requiring desktop installation on each machine - incompatible with Cemac's desire for a cloud-accessible solution
- The vendor's support was based in the United Kingdom, with no local Australian support arrangement
- The software was designed primarily for the UK and US markets; Australian-specific terminology and compliance requirements were not addressed
- Licence costs for multiple users would have been substantial on an ongoing basis, without resolving the capability gaps

#### Outcome
Doors by LSC was formally rejected as a solution for Cemac. A detailed gap analysis was produced documenting 31 specific capability gaps across the 78 requirements. This analysis directly supported the decision to proceed with bespoke development and formed part of the project business case. The evaluation also provided useful reference for what the bespoke system should avoid (the LSC workflow model) and what it should improve upon.

---

### RDA-003: Broader Competitive Landscape Review

**Activity ID:** RDA-003
**Category:** Research
**Time Invested:** 16 hours

#### Description
Following the rejection of Doors by LSC, a broader review of the market for construction-adjacent scheduling and hardware management software was conducted, examining general construction project management tools, specification software, and adjacent categories to determine whether any existing platform could be adapted or integrated.

#### Objective
To ensure that the decision to build a fully bespoke solution was grounded in a thorough understanding of the available market, and to identify any components that could be reused rather than built from scratch.

#### Approach
- Researched specification software platforms used in the Australian commercial construction sector
- Evaluated general-purpose project management tools (Aconex, Procore, and similar) for their applicability to door hardware scheduling
- Researched Excel add-in tools and macro solutions that could extend existing spreadsheet workflows
- Investigated whether any API-accessible platforms could provide a foundation for a custom front-end

#### Findings
- Large construction project management platforms such as Procore and Aconex were designed for overall project coordination and documentation management, not for the granular hardware specification and scheduling that Cemac required. The cost of such platforms was also disproportionate to the use case
- No existing platform provided the specific combination of door scheduling, hardware specification, BOQ/DXD reporting, purchase order management, supply tracking, and master keying scheduling in an integrated, web-based, Australian-market tool
- Excel macro solutions were fundamentally unsuitable because they perpetuated the data integrity and accessibility problems that Cemac sought to resolve
- API-accessible platforms capable of serving as a foundation would still require substantial bespoke development and would introduce an ongoing dependency on a third-party platform's pricing and availability decisions
- The market gap confirmed that bespoke development was the only viable path to meeting Cemac's requirements

#### Outcome
The broader competitive review reinforced the conclusion of RDA-002 and gave the project team confidence that the investment in bespoke development was warranted. The review also identified that the absence of a suitable Australian product represented an opportunity that the Building App could potentially serve for other companies in the sector in future.

---

### RDA-004: Australian Construction Industry Workflow Research

**Activity ID:** RDA-004
**Category:** Research
**Time Invested:** 32 hours

#### Description
Detailed research into the workflows, terminology, documentation standards, and regulatory environment of the Australian commercial construction industry as it pertains to door hardware supply and installation. This research was necessary because the development team needed to build accurate domain knowledge before designing a system that would be used by experienced industry professionals.

#### Objective
To ensure that the development team had sufficient domain knowledge to design a system that matched actual industry practice, used correct terminology, and produced outputs that would be accepted by Cemac's clients and subcontractors without modification.

#### Approach
- Reviewed Australian Standards relevant to door hardware, fire doors, and access control
- Studied sample project documentation provided by Cemac including specifications, schedules, and contract documents
- Researched standard commercial construction documentation workflows (RFIs, shop drawings, ITPs, payment claims)
- Interviewed Cemac estimators to understand the sequential workflow of a project from initial tender through to final supply
- Researched the role of door hardware suppliers and distributors in the Australian market
- Reviewed sample BOQ documents from multiple Cemac projects to understand the expected format and content

#### Findings
- The Bill of Quantities (BOQ) in the Australian construction context is a formal document summarising quantities and costs of all items to be supplied, used for both pricing and progress payment claims
- The Door-by-Door (DXD) report is specific to Cemac's practice (also referred to in the industry as a door schedule or hardware set schedule) - a door-level breakdown showing every hardware item specified for each individual door
- Variations in the Australian construction context are formally defined changes to the contracted scope, each requiring documentation, approval, and cost adjustment - the Building App needed to handle this at the schedule level, tracking which specific doors and hardware items changed
- The Inspection and Test Plan (ITP) is a quality assurance document referenced in many commercial construction contracts; while not directly generated by the app, the supply tracking module needed to support ITP-adjacent documentation workflows
- Payment claims under the Building and Construction Industry Security of Payment Act require documentation of completed and supplied items; the supply tracking module needed to support this
- Fire door hardware specification is governed by AS 1905 and related standards, with specific hardware compatibility requirements - the system needed to support compliance notes and flagging
- The master keying schedule is a security document that specifies how all keyed hardware in a building relates to the master key hierarchy - this required specialist logic separate from the standard hardware schedule

#### Outcome
The domain research produced an internal knowledge base document of 22 pages covering Australian construction terminology, regulatory references, and workflow standards. This document was used throughout the design phase to ensure that field names, report labels, workflow steps, and system behaviour matched industry expectations. Several requirement updates were made as a result of this research, including the addition of fire door compliance flagging and enhanced supply tracking reporting.

---

### RDA-005: BOQ and DXD Terminology and Format Research

**Activity ID:** RDA-005
**Category:** Research
**Time Invested:** 20 hours

#### Description
Specific, detailed research into the format, content, and calculation rules for BOQ (Bill of Quantities) and DXD (Door-by-Door) reports, which are the primary outputs of the Building App's reporting module. This research was distinct from the broader industry workflow research in RDA-004, focusing specifically on the data structure, layout, and calculation logic of these reports.

#### Objective
To fully understand the structure and calculation rules of all 14+ report variants that the Building App needed to generate, prior to designing the report generation engine.

#### Approach
- Collected 12 historical BOQ and DXD reports from Cemac projects across a range of project types and sizes
- Analysed each report to identify common structure, column definitions, calculation logic, and formatting conventions
- Interviewed estimators who produce these reports to understand any manual adjustments that were regularly applied
- Documented the differences between Cost (showing purchase cost), Sell (showing client-facing sell price), and Unpriced (showing quantities only without pricing) variants
- Documented the differences between standard BOQ/DXD and Variation-only BOQ/DXD
- Documented the Combined variant that merges both standard and variation items
- Identified the aggregation rules for BOQ (grouping by product code across all doors) and the door-level detail rules for DXD

#### Findings
- The BOQ report aggregates hardware items by product code across all doors in the schedule, summing quantities and calculating line-item totals. Cost and Sell variants differ only in which price field is used for calculations
- The DXD report lists each door as a section, with all hardware items for that door listed below it. Each door section shows door attributes and each hardware line shows item, quantity, and (in priced variants) cost or sell value
- The Variation BOQ and DXD follow the same structure but include only items that are part of recorded variations, with an additional column showing variation reference numbers
- The Combined variant presents standard items and variation items in the same report, with variation items clearly distinguished by a column or row indicator
- Unpriced variants are used for tendering purposes and include quantity information only, without exposing pricing to the recipient
- Some reports require subtotalling at the door group level, and some require grand totals only
- Hardware items that appear on multiple doors should appear as a single aggregated line in the BOQ, but as separate door-level lines in the DXD
- Labour items, if included, are handled differently from supply items in the calculation - some projects include both, some include only supply
- Formatting conventions for report headers, footers, project identification, and page numbering needed to match Cemac's established standards to avoid client-facing document redesign

#### Outcome
A detailed report specification document was produced for all 14 report variants, defining every column, calculation, subtotal, and formatting requirement. This document was used to design the report generation engine and served as the acceptance criteria for report testing.

---

### RDA-006: ITP, QA, and Payment Claim Process Research

**Activity ID:** RDA-006
**Category:** Research
**Time Invested:** 12 hours

#### Description
Research into the Inspection and Test Plan (ITP) process, quality assurance documentation requirements, and payment claim processes as they affect Cemac's supply operations and the design of the Building App's supply tracking module.

#### Objective
To ensure that the supply tracking module could support Cemac's obligations under commercial construction contracts, particularly in relation to documenting delivery, inspection, and payment milestones.

#### Approach
- Reviewed sample ITP documents from Cemac projects
- Reviewed sample payment claim documents prepared by Cemac
- Interviewed the project manager role holder regarding the documentation requirements of their role
- Researched the Security of Payment Act requirements for construction supply documentation

#### Findings
- Cemac's supply tracking obligations required the ability to record: when an order was placed, when it was delivered, when it was inspected, and whether it passed inspection
- Payment claims required a summary of delivered and accepted items by value, grouped by project
- The ITP process required that each hardware item or batch be traceable to a specific order and delivery record
- The supply tracking module needed to support partial deliveries - not all items in a purchase order would typically arrive at once
- Suppliers sometimes substitute products; the system needed to support recording of approved substitutions against original specifications

#### Outcome
Additional requirements were added to the supply tracking module specification, including partial delivery recording, inspection status fields, and approved substitution recording. These requirements were incorporated into the project's requirements register and subsequently developed.

---

### RDA-007: Database Schema Design - Approach A (Flat Table)

**Activity ID:** RDA-007
**Category:** Experiment
**Time Invested:** 16 hours

#### Description
The first approach to database schema design explored a flat-table model in which the relationship between doors and hardware items was represented as a single wide table, with columns for each possible hardware category. This approach was evaluated for its simplicity and query performance.

#### Objective
To test whether a flat-table schema could adequately represent the door-hardware relationship in a way that supported all required queries, reports, and bulk operations.

#### Approach
- Designed a flat-table schema with a single "door_schedule" table containing columns for door attributes and columns for each hardware category (door closer, hinges, lock, etc.)
- Prototyped queries for BOQ aggregation, DXD report generation, and bulk hardware updates
- Analysed the schema against a representative dataset of 150 doors with 40 hardware categories
- Identified data integrity risks and schema evolution challenges

#### Findings
- The flat-table approach resulted in an extremely wide table (150+ columns for a comprehensive hardware category set) that was difficult to maintain and query
- Adding a new hardware category required an ALTER TABLE operation that could impact application availability
- Hardware items that appeared on only a small number of doors resulted in a very sparse table with many null values
- The schema could not accommodate multiple quantities of the same hardware category per door without additional columns or row duplication
- Aggregate queries for BOQ generation were complex and required dynamic SQL, making them fragile and difficult to maintain
- The approach offered no flexibility for hardware items that didn't fit predefined categories
- Data integrity enforcement at the database level was inadequate - there was no natural way to validate that hardware specifications were complete

#### Outcome
Approach A was abandoned after 16 hours of investigation. The findings clearly demonstrated that a flat-table model was inappropriate for the complexity and flexibility required by the Building App's hardware schedule. The learnings directly informed Approach B.

---

### RDA-008: Database Schema Design - Approach B (Strict Normalisation)

**Activity ID:** RDA-008
**Category:** Experiment
**Time Invested:** 20 hours

#### Description
The second approach to database schema design applied strict third-normal-form normalisation, representing the door-hardware relationship through a pure many-to-many junction table with no denormalisation.

#### Objective
To test whether strict normalisation could meet the performance and query requirements of the Building App without the drawbacks of the flat-table approach.

#### Approach
- Designed a fully normalised schema: projects, doors, hardware_items, and a door_hardware_assignments junction table
- Implemented the schema in a test database and populated it with a representative dataset
- Prototyped all required queries including BOQ aggregation, DXD generation, bulk edits, and variation detection
- Benchmarked query performance for datasets of 100, 300, and 500 doors

#### Findings
- The normalised schema was conceptually clean and enforced referential integrity effectively
- BOQ and DXD queries required complex multi-table joins, and for large datasets (500+ doors with 50+ hardware items) query times were longer than acceptable for an interactive web application
- The junction table approach made bulk operations (applying a hardware change across many doors) extremely verbose in SQL
- Variation detection - comparing two states of the schedule - required either historical snapshots or a complex temporal table design
- The schema was not naturally suited to recording the "exception" model that Cemac used: hardware defaults at the door type level with individual door-level overrides
- Index tuning could improve query performance but not to the level required without significant additional complexity

#### Outcome
Approach B was partially adopted and partially abandoned. The normalised structure for entities (projects, doors, hardware items) was retained, but the pure many-to-many junction approach was augmented with denormalisation and caching strategies. The findings from both Approach A and Approach B directly informed the design of Approach C.

---

### RDA-009: Database Schema Design - Approach C (Hybrid Many-to-Many with Caching)

**Activity ID:** RDA-009
**Category:** Experiment
**Time Invested:** 28 hours

#### Description
The third and final database schema approach combined the referential integrity benefits of normalisation with targeted denormalisation and pre-computed aggregates to address the performance limitations identified in Approach B. This approach was validated as the basis for the production schema.

#### Objective
To design a database schema that could represent the full complexity of the door-hardware relationship while meeting performance requirements for all required queries and operations.

#### Approach
- Designed a hybrid schema incorporating a normalised core (projects, doors, hardware items, door_hardware assignments) with additional tables for pre-computed aggregates and cached schedule states
- Implemented indexed views for common BOQ and DXD query patterns
- Designed a temporal/audit table structure to support variation detection and revision history
- Tested the schema against all 78 functional requirements
- Benchmarked performance for datasets at the expected scale (up to 500 doors, 60 hardware items per door)
- Validated the schema with the development team and with Cemac to ensure it could represent all real-world scenarios encountered in Cemac's project history

#### Findings
- The hybrid approach achieved BOQ query times under 800ms for a 500-door schedule - within acceptable range for an interactive report
- DXD query times for the same dataset were under 1.2 seconds, also acceptable
- The audit table design provided a complete, immutable record of all schedule changes, supporting variation detection and revision log generation
- The exception model (defaults at door type level, overrides at door level) was representable through a priority-based resolution query
- Bulk operations could be implemented efficiently using set-based SQL rather than row-by-row processing
- The schema was sufficiently flexible to accommodate new hardware categories without structural changes

#### Outcome
Approach C was adopted as the production database schema. The schema design took significantly longer than initially estimated due to the complexity of the domain, but the investment was validated by the performance and flexibility achieved. The final schema underpins all modules of the Building App.

---

### RDA-010: Schedule Grid Interface - Iteration 1

**Activity ID:** RDA-010
**Category:** Prototype
**Time Invested:** 36 hours

#### Description
The first prototype of the schedule grid interface - the central UI component of the Building App - was built and presented to Cemac estimators for evaluation. The grid was designed as a spreadsheet-like interface with doors as rows and hardware categories as columns.

#### Objective
To test whether a spreadsheet-like grid could be implemented in a web browser that would be usable and acceptable to Cemac estimators who were accustomed to working in Excel.

#### Approach
- Implemented a prototype grid using a standard data table library with frozen row and column headers
- Populated the prototype with representative data from a medium-sized Cemac project
- Conducted usability sessions with two estimators, observing their interaction with the prototype without guidance
- Collected structured feedback on layout, navigation, editing experience, and missing features

#### Findings
- Estimators found the basic grid concept familiar and navigable
- The prototype's cell editing experience was significantly slower than Excel due to the overhead of individual API calls for each cell edit
- The frozen header implementation broke down when the grid was scrolled diagonally, with visual artefacts appearing at the header intersection
- The prototype could not display more than approximately 200 rows before browser performance degraded noticeably
- Estimators expected keyboard navigation (tab to next cell, enter to next row) that was not present in the library's default implementation
- The prototype did not handle the "door group" concept, which clusters related doors for display and editing
- Column visibility toggling was absent - estimators wanted to hide hardware categories not relevant to the current project
- Cell content was too small to read on standard monitor sizes when the full schedule was visible

#### Outcome
Iteration 1 was rejected as a basis for the production UI. However, the usability sessions generated 24 specific UI requirements that were added to the requirements register. The prototype validated the concept of a grid-based interface while identifying the specific technical and UX improvements required.

---

### RDA-011: Schedule Grid Interface - Iteration 2

**Activity ID:** RDA-011
**Category:** Prototype
**Time Invested:** 32 hours

#### Description
The second prototype of the schedule grid addressed the issues identified in Iteration 1. It introduced a different grid library, server-side pagination for large datasets, keyboard navigation, and column management features.

#### Objective
To test whether the identified improvements could resolve the usability and performance issues of Iteration 1 while maintaining the core grid metaphor.

#### Approach
- Evaluated and selected a different grid rendering library with better performance characteristics for large datasets
- Implemented server-side pagination to prevent the browser from loading the full dataset at once
- Added keyboard navigation (Tab, Enter, arrow keys) with configurable behaviour
- Implemented column show/hide and column reordering
- Implemented a door group display model with collapsible group headers
- Conducted a second round of usability sessions with the same estimators

#### Findings
- Performance improved significantly - the grid was responsive for datasets up to 400 rows with server-side pagination active
- Keyboard navigation was well received; estimators could work faster through the grid
- Column management was positively received but the implementation of column reordering introduced layout instability
- Server-side pagination introduced a UX issue: estimators could not easily see the full schedule at once, and scrolling through paginated results felt disjointed compared to the continuous scroll they expected
- The door group model was considered correct in concept but the visual grouping was not prominent enough
- Estimators requested the ability to quickly add a new door at any position in the schedule (not just at the end), which the prototype did not support
- The inline editing experience was improved but still felt slightly laggy on complex rows with many hardware items

#### Outcome
Iteration 2 was a significant improvement but not yet production-ready. The pagination approach was identified as the wrong trade-off - Cemac needed continuous scroll with virtualisation rather than pagination. This finding drove the architectural decision for Iteration 3.

---

### RDA-012: Schedule Grid Interface - Iteration 3

**Activity ID:** RDA-012
**Category:** Prototype
**Time Invested:** 28 hours

#### Description
The third prototype implemented virtual scrolling - a technique where only the visible rows of the grid are rendered in the DOM, but the user experiences seamless continuous scroll through the full dataset. This approach was evaluated as the resolution to the performance versus continuity trade-off identified in Iteration 2.

#### Objective
To validate that virtual scrolling could provide the continuous-scroll experience that estimators expected while maintaining performance for large schedules.

#### Approach
- Implemented a custom virtual scrolling wrapper around the grid component
- Tested with synthetic datasets of 100, 300, and 500 doors
- Measured scroll performance, edit performance, and visual correctness across dataset sizes
- Conducted a third round of usability sessions including a broader group of Cemac staff

#### Findings
- Virtual scrolling resolved the pagination UX issue - estimators experienced continuous, smooth scroll through the full schedule
- Performance at 500 doors was acceptable, with scroll frame rates above 30fps on standard hardware
- Insert-at-position functionality was successfully implemented
- The visual design was refined to more clearly delineate door groups
- Estimators were satisfied with the interaction model and gave positive feedback in usability sessions
- One remaining issue was the behaviour of horizontal scroll synchronisation between the frozen row header area and the data area - this required a custom implementation

#### Outcome
Iteration 3 was accepted as the production basis for the schedule grid. The custom virtual scrolling implementation became a key technical component of the Building App. Total prototype investment across all three grid iterations was 96 hours.

---

### RDA-013: Excel Import Library Evaluation

**Activity ID:** RDA-013
**Category:** Experiment
**Time Invested:** 24 hours

#### Description
Evaluation of available server-side libraries for parsing and processing Excel files (.xlsx format) as part of designing the bulk import capability for the Building App.

#### Objective
To select a library capable of reliably reading Cemac's existing Excel templates and extracting the structured data needed for import, handling the variety of formatting and structural conventions present in real-world Cemac files.

#### Approach
- Collected a set of 15 representative Excel files from Cemac's archives, spanning different project types, ages, and authors
- Identified three candidate libraries for server-side Excel parsing
- Tested each library against all 15 representative files, measuring: correct data extraction, handling of merged cells, handling of formulae (reading computed values), handling of multiple worksheets, handling of date values, and robustness to formatting variations
- Documented any failures or incorrect readings for each library against each file

#### Findings
- Library A could read basic cell values but failed on merged cell ranges, which are common in Cemac's schedule templates for grouping door types
- Library B handled merged cells correctly and could read formula results (computed values), but had a significant memory overhead when processing large files
- Library C provided the best balance of feature support, memory efficiency, and robustness - correctly processing 14 of 15 test files; the one failure was an extremely old file with a non-standard internal structure
- None of the libraries could handle 100% of edge cases without additional pre-processing logic
- A pre-processing step was designed to normalise incoming files before library parsing, addressing the common edge cases identified

#### Outcome
Library C was selected as the primary Excel parsing library. A pre-processing normalisation layer was designed and implemented to handle edge cases. This combination was tested and validated in RDA-014.

---

### RDA-014: Excel Import Parsing Logic Development

**Activity ID:** RDA-014
**Category:** Experiment
**Time Invested:** 32 hours

#### Description
Following the library selection in RDA-013, the parsing logic for each of the three import templates (door import, hardware import, and full schedule import) was designed, implemented, and tested against representative real-world files.

#### Objective
To develop and validate the parsing logic required to reliably extract structured data from Cemac's Excel templates and transform it into the data structures required by the Building App's database.

#### Approach
- Designed a parser for each template type that identified header rows, data rows, and footer rows
- Implemented logic to handle variations in column order (estimators sometimes reordered columns in their working copies)
- Implemented validation logic to detect and report missing required fields, invalid values, and out-of-range quantities
- Tested each parser against 20 real-world files per template type
- Documented all parsing failures and iterated on the parser logic to address them

#### Findings
- Column reordering was more common than expected; the parser needed to identify columns by header label rather than position
- Some files had additional columns inserted by individual estimators that were not part of the template - the parser needed to ignore unknown columns gracefully
- Date fields were stored in multiple formats across different files (serial numbers, text strings, and formatted date cells)
- Some files had blank rows within the data section (used by estimators as visual separators) that needed to be skipped without terminating the parse
- Validation rules needed to be comprehensive enough to catch genuine errors but not so strict as to reject minor formatting variations
- A structured validation report was needed so that users could understand and correct any import errors before re-attempting the import

#### Outcome
Robust parsers for all three import templates were developed and validated. The validation report feature was added to the import module specification. The parsers successfully processed all 60 real-world test files after iteration.

---

### RDA-015: Report Generation - Template Engine Approach

**Activity ID:** RDA-015
**Category:** Experiment
**Time Invested:** 20 hours

#### Description
The first approach to the report generation engine used a template engine, where each report variant was defined as a document template with placeholders that were populated with data from the database at generation time.

#### Objective
To test whether a template-based approach could generate all 14+ report variants efficiently and with sufficient formatting control to match Cemac's established report standards.

#### Approach
- Designed templates for each of the 14 report variants using a document template library
- Implemented data extraction queries to populate each template
- Tested generation time for small (50 doors), medium (200 doors), and large (500 doors) datasets
- Assessed the visual output against Cemac's sample reports

#### Findings
- Template engines provided straightforward layout control for simple tabular reports
- Conditional sections (showing or hiding variation columns) were cumbersome to implement in template syntax
- Nested repeating sections (project > door groups > doors > hardware items) required complex template nesting that was difficult to debug
- For large datasets (500 doors), generation time using the template approach was 8-12 seconds, which exceeded the acceptable limit of 5 seconds
- Templates could not easily handle dynamic column headers (which vary based on which hardware categories are present in a given schedule)
- Maintenance of 14 separate template files would create significant ongoing maintenance burden when formatting changes were required

#### Outcome
The template engine approach was abandoned in favour of the dynamic generation approach researched in RDA-016. The findings from RDA-015 provided clear success criteria that the dynamic approach needed to meet.

---

### RDA-016: Report Generation - Dynamic Generation Approach

**Activity ID:** RDA-016
**Category:** Experiment
**Time Invested:** 28 hours

#### Description
The second approach to report generation built the report document programmatically in code, constructing each section, table, and cell through an API rather than populating a static template. This approach was evaluated as a resolution to the limitations identified in RDA-015.

#### Objective
To test whether programmatic document generation could produce correctly formatted reports in acceptable time for large datasets, with sufficient flexibility to handle all 14+ variants from shared logic.

#### Approach
- Implemented a report builder class with a shared data extraction layer and variant-specific formatting logic
- Designed the report generation to use streamed output where possible to reduce memory overhead
- Implemented shared rendering logic for common report sections, with variant-specific modules for Cost, Sell, Unpriced, and Variation differences
- Tested generation time against the same small, medium, and large datasets as RDA-015
- Tested all 14 report variants for correctness of output against sample reports

#### Findings
- Programmatic generation gave precise control over every element of the report document
- Generation time for a 500-door schedule was reduced to 2.8-3.5 seconds, within the acceptable threshold
- Shared rendering logic significantly reduced code duplication across variants; most logic was shared across all 14 variants with only the data selection and column configuration differing
- Streaming output reduced peak memory usage by approximately 60% compared to building the full document in memory
- The approach made it straightforward to add new report variants in future without rearchitecting the engine
- All 14 variants produced output that matched Cemac's sample reports after iteration

#### Outcome
The dynamic generation approach was adopted as the production report generation engine. The investment in designing a shared rendering layer paid dividends in the consistency and maintainability of all 14 report variants.

---

### RDA-017: Bulk Operation Performance Testing

**Activity ID:** RDA-017
**Category:** Experiment
**Time Invested:** 24 hours

#### Description
Performance testing of bulk data operations - specifically bulk edit of hardware across multiple doors, bulk delete, and bulk status updates - to ensure that these operations completed in acceptable time and with guaranteed data integrity.

#### Objective
To validate that bulk operations on large selections (up to 500 doors) could complete within acceptable time limits and that no partial-update scenarios could occur due to errors or interruptions.

#### Approach
- Implemented candidate bulk operation handlers using three different approaches: row-by-row processing, batch SQL with transactions, and optimistic batch with conflict detection
- Tested each approach against operations on 50, 200, and 500 door records
- Simulated interrupted operations (connection loss, timeout) to test integrity behaviour
- Measured operation times and database lock contention

#### Findings
- Row-by-row processing was unacceptably slow for large selections (500 doors took 45+ seconds)
- Batch SQL with transactions provided both acceptable performance (under 3 seconds for 500 doors) and guaranteed atomicity - either all records updated or none
- Optimistic batch with conflict detection added complexity without significant benefit for this use case, given that concurrent editing of the same records by multiple users was not a common scenario
- Database lock contention during large batch operations was observed; a short-interval delay between batches of 100 records resolved this without significantly impacting total operation time

#### Outcome
Batch SQL with transactions was adopted as the standard approach for all bulk operations. The delay-between-batches approach was implemented to manage lock contention. These findings were documented as implementation standards for all development involving bulk data manipulation.

---

### RDA-018: User Role and Permission Model Design

**Activity ID:** RDA-018
**Category:** Design
**Time Invested:** 20 hours

#### Description
Research and design of the user role and permission model for the Building App, mapping the actual Cemac organisational structure to a technical permission system.

#### Objective
To design a permission model that accurately reflected how Cemac organised access to project data and system functions, without over-simplifying to the point where role assignments didn't match reality, or over-complicating to the point where administration became burdensome.

#### Approach
- Interviewed all role types at Cemac (estimators, project managers, admins, GM) about what they needed access to and what they should not be able to access or modify
- Mapped each function of the Building App to a permission requirement
- Designed three initial permission models (flat role-based, hierarchical, and attribute-based) and evaluated each against Cemac's structure
- Validated the preferred model with Cemac stakeholders through a structured review session

#### Findings
- Cemac's structure was best described by three primary roles: Admin (full system access including user management and global settings), Project Manager (project-level access including supply and variations), and Estimator (schedule editing, read-only on supply and financials)
- A simple flat role-based model was sufficient for the current Cemac organisation size and structure
- Attribute-based access control (per-project assignment) was required in addition to role-based control, as users should only access projects they are assigned to
- Several edge cases required specific permission decisions: who can lock a revision, who can delete a door, who can approve a variation
- The Admin role needed a super-admin variant for the Cemac GM who manages all users and settings
- The model needed to support adding new users at the project level without granting them system-wide access

#### Outcome
A documented permission matrix was produced mapping every system function to the roles permitted to perform it. The permission model was implemented as a combination of role-based access control and per-project assignment, providing the flexibility Cemac required within a manageable administrative framework.

---

### RDA-019: Authentication and Session Management Evaluation

**Activity ID:** RDA-019
**Category:** Experiment
**Time Invested:** 16 hours

#### Description
Evaluation of authentication and session management approaches for the Building App, including assessment of token-based authentication, server-side session management, and third-party authentication providers.

#### Objective
To select an authentication approach that was secure, compatible with the chosen server-side framework, and provided a good user experience for Cemac staff who are not highly technical users.

#### Approach
- Evaluated JWT (JSON Web Token) based stateless authentication
- Evaluated server-side session management with secure cookies
- Evaluated integration with a third-party authentication provider (Auth0, Cognito)
- Assessed each approach against criteria: security, complexity of implementation, session timeout behaviour, password reset flow, multi-device support

#### Findings
- JWT stateless authentication was appropriate for API-first architectures but added complexity for the session invalidation requirements (forcing logout on password change or admin deactivation)
- Server-side session management with secure cookies was simpler to implement, naturally supported server-side session invalidation, and was well supported by the chosen framework
- Third-party authentication providers added external dependency and ongoing cost that was not justified given the relatively simple authentication requirements
- The password reset flow needed to support email-based reset with time-limited tokens, which was well supported by the server-side session approach
- Session timeout after inactivity was a requirement from Cemac for security reasons; server-side sessions made this straightforward to implement

#### Outcome
Server-side session management with secure, HTTP-only cookies was selected. A complete authentication flow including login, logout, password reset, and session timeout was designed and subsequently implemented.

---

### RDA-020: UI Framework and Component Library Evaluation

**Activity ID:** RDA-020
**Category:** Evaluation
**Time Invested:** 24 hours

#### Description
Evaluation of front-end UI frameworks and component libraries for the Building App, assessing their suitability for the complex, data-intensive interface required.

#### Objective
To select a front-end technology stack that could deliver the required UI components (schedule grid, forms, modals, navigation) efficiently and with a professional appearance appropriate for a business application.

#### Approach
- Evaluated three major front-end frameworks against project requirements
- Assessed component libraries available for each framework
- Built prototype implementations of key UI components (schedule grid header, sidebar navigation, modal form) in each framework
- Assessed developer productivity, bundle size, and community support

#### Findings
- All three evaluated frameworks were technically capable of implementing the required UI
- The framework with the largest ecosystem and community support was preferred by the development team for its alignment with existing expertise, reducing learning curve and risk
- Component library selection was driven by the availability of a grid component that could be extended for virtual scrolling, and form components that supported complex validation requirements
- The selected component library provided a design system that could be customised to match Cemac's brand colours and typography without significant effort

#### Outcome
The selected framework and component library were adopted and have been used consistently throughout the development of the Building App. The prototype investment in this evaluation prevented later rework that would have occurred if the wrong framework had been adopted.

---

### RDA-021: Performance Optimisation for Large Datasets

**Activity ID:** RDA-021
**Category:** Experiment
**Time Invested:** 32 hours

#### Description
A dedicated performance optimisation phase addressing identified performance bottlenecks in the Building App across schedule rendering, report generation, search/filter operations, and data loading.

#### Objective
To bring all measured performance metrics within the non-functional requirements thresholds established in the project specification.

#### Approach
- Profiled all major user workflows to identify specific bottlenecks
- Applied database query optimisation (index tuning, query rewriting, pre-aggregation)
- Implemented server-side caching for schedule data that doesn't change frequently
- Implemented client-side data caching to reduce redundant API calls
- Optimised the bundle size and initial load time of the front-end application
- Implemented lazy loading for modules not required at initial page load
- Retested all workflows after optimisation to validate improvements

#### Findings
- The largest performance gains came from database query optimisation, particularly for BOQ and DXD generation queries
- Server-side caching for schedule data reduced average API response times by 65% for cache hits
- Bundle size was reduced by 38% through code splitting and tree shaking
- Search and filter operations were the most challenging to optimise due to the multi-column, full-text nature of the search requirements; database full-text search indexing provided acceptable results
- All performance metrics reached their NFR thresholds after two rounds of optimisation

#### Outcome
Performance optimisation was completed and all NFR performance thresholds were met. The optimisation techniques applied were documented as implementation standards for ongoing development.

---

### RDA-022: Master Keying Schedule Logic Design

**Activity ID:** RDA-022
**Category:** Design
**Time Invested:** 24 hours

#### Description
Research and design of the master keying schedule logic, which manages the hierarchical key system for a building's keyed hardware and its representation within the Building App.

#### Objective
To design a data model and user interface approach for master keying that was technically accurate to industry practice and usable by Cemac staff without specialist security knowledge.

#### Approach
- Researched master keying hierarchy systems used in Australian commercial construction (grand master, master, sub-master, change key levels)
- Reviewed sample master keying schedules from multiple Cemac projects
- Consulted with a Cemac estimator who specialises in master keying specifications
- Designed data model options for representing the keying hierarchy and its relationship to individual door locks
- Designed a simplified user interface for entering and visualising the master keying schedule

#### Findings
- Master keying in Australian commercial construction typically has four or five hierarchy levels: Grand Master Key, Master Key, Sub-Master Key, Change Key (and occasionally an Emergency Master)
- Each keyed hardware item on each door is assigned to a position in the key hierarchy
- The master keying schedule output is a table showing all doors, their keyed hardware, and the key designations at each level
- The relationship between the master keying schedule and the main hardware schedule needed to be maintained - if a door was added to or removed from the schedule, the master keying schedule should update accordingly
- Cemac estimators did not need the Building App to calculate the keying hierarchy itself (that was done by the locksmith supplier); they needed to record and display it within the project context

#### Outcome
A master keying data model was designed that linked key designation records to door-hardware assignment records. The interface design allowed estimators to enter key designations door-by-door or to import a pre-defined hierarchy from a supplier document. The master keying schedule report was added to the reporting module.

---

### RDA-023: Purchase Order Generation Approach Design

**Activity ID:** RDA-023
**Category:** Design
**Time Invested:** 20 hours

#### Description
Research and design of the purchase order generation module, which aggregates hardware items from the schedule by supplier and generates formatted purchase orders.

#### Objective
To design a purchase order workflow that correctly aggregated hardware items by supplier, handled multi-supplier projects, and generated purchase orders in a format acceptable to Cemac's suppliers.

#### Approach
- Reviewed sample purchase orders from multiple Cemac projects
- Interviewed the project manager role regarding the purchase order approval and transmission process
- Designed the data model for purchase orders, purchase order lines, and their relationship to the hardware schedule
- Designed the supplier-aggregation logic that groups hardware items from the schedule by their designated supplier
- Evaluated whether purchase orders should be generated as PDF documents or as structured data records

#### Findings
- Purchase orders in Cemac's practice are formal documents sent to suppliers, requiring: project reference, delivery address, list of items with codes/descriptions/quantities, unit prices, line totals, and a total order value
- Hardware items in the schedule each have a designated supplier; the purchase order generation needed to group items by supplier across all selected doors
- Some hardware items (particularly locks and cylinders) are supplied by one supplier but specified in conjunction with a hardware set that also contains items from other suppliers
- The purchase order needed to support partial orders - ordering hardware for a subset of doors at a time
- Purchase orders needed a status lifecycle: Draft, Issued, Partially Received, Fully Received

#### Outcome
The purchase order module was designed with a clear data model and workflow. The aggregation logic design was subsequently documented in the algorithm and logic development documentation. The module was implemented in Stage 1 of the Building App.

---

### RDA-024: Supply Tracking Workflow Design

**Activity ID:** RDA-024
**Category:** Design
**Time Invested:** 16 hours

#### Description
Design of the supply tracking workflow, which monitors the delivery status of ordered hardware items from the point of purchase order issuance through to confirmed delivery at site.

#### Objective
To design a supply tracking workflow that gave project managers real-time visibility of delivery status without creating burdensome data entry requirements.

#### Approach
- Mapped the existing supply tracking process used by Cemac project managers (email confirmations, verbal updates, manual spreadsheet entries)
- Identified the minimum data capture required to provide meaningful supply status reporting
- Designed the delivery recording workflow, including partial delivery handling
- Designed the supply status views and reports

#### Findings
- Supply tracking in Cemac's current practice was highly manual and often lagged reality by several days
- The minimum data required for useful supply tracking was: purchase order reference, expected delivery date, actual delivery date, quantity received per line item
- Partial deliveries were common; the system needed to support recording a delivery against a purchase order without requiring all items to be delivered simultaneously
- The supply status view needed to show, at a glance, which items were outstanding, which were received, and which were overdue
- A summary supply status at the project level was required for the project manager's dashboard

#### Outcome
The supply tracking workflow was designed and documented, specifying the data capture fields, workflow states, and reporting views. The design was subsequently implemented as part of Stage 1.

---

### RDA-025: Fire Door Compliance and Regulatory Research

**Activity ID:** RDA-025
**Category:** Research
**Time Invested:** 12 hours

#### Description
Research into Australian fire door compliance requirements and how they should be represented within the Building App's door scheduling module.

#### Objective
To understand the regulatory requirements for fire door hardware specification in Australia and to design the appropriate data fields, validation rules, and reporting support.

#### Approach
- Reviewed relevant Australian Standards: AS 1905.1 (Components for the protection of openings in fire-resistant walls - Fire-resistant door sets), AS 1905.2, and related standards
- Reviewed NCC (National Construction Code) requirements for fire doors
- Interviewed Cemac estimators regarding their current practice for documenting fire door compliance
- Identified the data points that must be recorded for a fire door to be correctly specified

#### Findings
- Fire doors require specific hardware that must be tested and certified to Australian Standards
- Key data points for fire doors include: fire rating period (e.g., -/60/30), self-closing mechanism requirement, intumescent seals, smoke seals, and hardware compatibility with the door set certification
- Cemac estimators currently used a separate column in their Excel schedule to flag fire doors and record the rating
- The Building App needed to support fire rating as an attribute of each door record and to display fire door flags prominently in the schedule view
- Reports should indicate fire door status per door in the DXD output

#### Outcome
Fire door attributes were added to the door data model specification, and fire door flagging was incorporated into the schedule grid display design. Report templates were updated to include fire door indicators.

---

### RDA-026: Variation Audit Trail Architecture

**Activity ID:** RDA-026
**Category:** Experiment
**Time Invested:** 20 hours

#### Description
Design and experimentation with approaches to capturing a complete, immutable audit trail of all changes to a door schedule, supporting both the variation tracking and revision log features of the Building App.

#### Objective
To design an audit trail architecture that captured every change to the schedule with sufficient detail to support variation calculation, revision history display, and dispute resolution.

#### Approach
- Evaluated three approaches: database triggers writing to an audit log table, application-layer audit recording, and snapshot-based diffing
- Tested each approach for completeness (did it capture all change types?), performance overhead, and queryability
- Assessed the storage implications of each approach at scale

#### Findings
- Database trigger approach captured all changes including those made through direct database access, but the trigger logic was difficult to include meaningful context (which user made the change, what the business reason was)
- Application-layer audit recording could include full context but required discipline across all code paths to ensure no changes bypassed the audit mechanism
- Snapshot-based diffing stored periodic full snapshots of the schedule and compared them to detect changes, but missed fine-grained change details and had significant storage overhead
- A hybrid approach was most effective: application-layer recording for contextual audit entries, combined with database-level temporal tables for data integrity assurance
- The variation detection logic required knowing both the "before" and "after" state of each changed record, making the audit table structure critical

#### Outcome
A hybrid audit trail architecture was designed and documented. The application-layer recording approach was adopted with mandatory audit recording for all data modification operations, enforced through the application's data access layer. This architecture underpins both the Variation tab and the Revision Log module.

---

### RDA-027: PDF Generation and Export Approach

**Activity ID:** RDA-027
**Category:** Experiment
**Time Invested:** 16 hours

#### Description
Evaluation and testing of approaches for generating PDF output from the Building App's report generation module.

#### Objective
To select a PDF generation approach that produced professional, correctly formatted documents for all 14+ report variants, with acceptable performance and reliable output.

#### Approach
- Evaluated headless browser-based PDF generation (rendering HTML/CSS to PDF)
- Evaluated direct PDF generation using a code library (programmatic PDF construction)
- Tested each approach for: visual output quality, generation time, header/footer support, multi-page table handling, and correctness of table formatting for large datasets

#### Findings
- Headless browser-based generation produced visually attractive output but was slower (adding 2-4 seconds to generation time) and resource-intensive on the server
- Direct PDF generation via a library was faster but required more code to control layout, and table page-break handling required careful implementation
- Table page breaks (ensuring table rows don't split across pages) were correctly handled by the direct library approach but occasionally failed with the headless browser approach for very long tables
- Header and footer content (project name, page numbers, report variant indicator) was well supported by both approaches
- The chosen direct PDF library provided good multi-page table support and acceptable generation times within the 5-second NFR threshold

#### Outcome
Direct PDF generation using a code library was adopted. The implementation of page-aware table rendering was a specific technical challenge that required additional development effort but was resolved within the library's API.

---

### RDA-028: Master Keying Industry Standards Research

**Activity ID:** RDA-028
**Category:** Research
**Time Invested:** 12 hours

#### Description
Supplementary research into Australian and international standards for master keying systems, focusing on the terminology, notation conventions, and schedule formats used by locksmith suppliers that integrate with Cemac's projects.

#### Objective
To ensure that the Building App's master keying schedule used terminology and notation consistent with what Cemac's supplier partners would produce and recognise, avoiding the need for manual translation between systems.

#### Approach
- Researched ALOA (Associated Locksmiths of America) master keying standards referenced in Australian practice
- Reviewed supplier-provided master keying schedules from three of Cemac's key locksmith suppliers
- Identified the notation conventions for key levels (GMK, MK, SMK, CK) and suite designations
- Assessed the format of master keying schedules expected by Cemac's clients

#### Findings
- Australian locksmith suppliers consistently use a hierarchical notation based on the ALOA model adapted for local practice
- Key level notations: GMK (Grand Master Key), MK (Master Key), SMK (Sub-Master Key), CK (Change Key) are universally recognised among Cemac's supplier partners
- Suite designations use alphanumeric codes that relate to key cutting specifications
- The schedule format expected by Cemac's clients is a table listing all doors, their keyed hardware, and the key designation for each hardware item at each level in the hierarchy

#### Outcome
The master keying module terminology was aligned with Australian industry standards based on these findings. The schedule output format was designed to match the format expected by Cemac's clients.

---

## Summary Statistics

| Category | Number of Activities | Total Hours |
|----------|---------------------|-------------|
| Research | 7 | 132 hrs |
| Experiment | 12 | 264 hrs |
| Prototype | 3 | 96 hrs |
| Evaluation | 3 | 64 hrs |
| Design | 4 | 80 hrs |
| **Total** | **28** | **636 hrs** |

---

*This log is a living document maintained throughout the project lifecycle. All activities represent genuine research and development effort where technical outcomes were uncertain at the time of commencement.*
