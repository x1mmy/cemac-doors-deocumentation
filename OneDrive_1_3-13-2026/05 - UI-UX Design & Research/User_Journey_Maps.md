# User Journey Maps
## Building App - Cemac Doors and Hardware

**Prepared for:** Cemac Doors and Hardware, Stanmore NSW
**Project:** Building App (app.building.com.au)
**Development Partner:** Wrappr Technologies Pty Ltd (ABN 16 617 165 152) via AIT (ABN 46 158 826 414)
**Classification:** Internal R&D Documentation

---

## Table of Contents

1. Introduction and Methodology
2. Journey Map 1 - Estimator: Full Project Estimation Workflow
3. Journey Map 2 - Project Manager: Project Delivery and Progress Monitoring
4. Journey Map 3 - Admin / General Manager: System Administration and Business Oversight
5. Cross-Journey Touchpoints and Handoffs
6. Opportunities Identified from Journey Mapping
7. Journey Map Validation Process

---

## 1. Introduction and Methodology

User journey maps document the sequence of steps, interactions, and experiences that a user goes through when completing a goal within a system. They capture not only the functional steps (what the user does) but also the system's responses, the user's thoughts and emotional state at each stage, the pain points that existed in the previous system, and the opportunities that the new system creates.

Journey maps were developed through a combination of the UX research findings (interviews, observation sessions, workflow analysis) and collaborative workshops with Cemac staff. The maps represent composite journeys drawn from multiple users within each role, capturing the common patterns while acknowledging that individual journeys will vary.

The maps presented in this document use the following format for each stage:

- **Stage Name**: The high-level phase of the journey
- **User Action**: What the user does at this stage
- **System Response**: How the Building App responds to the user's action
- **User Thoughts and Feelings**: The user's cognitive and emotional state
- **Pain Point Addressed**: The specific problem in the previous system that this stage resolves
- **Opportunity**: Additional value the system creates at this stage

---

## 2. Journey Map 1 - Estimator: Full Project Estimation Workflow

### Journey Overview

**User:** Estimator (e.g., Adam Sultan, George Phillips)
**Goal:** Receive project drawings, create a complete door and hardware schedule, generate a BOQ cost report, and generate a purchase order ready for project managers.
**Starting Point:** Receipt of project documents from architect or builder
**End Point:** Completed schedule, BOQ report, and purchase order saved and accessible to the project management team

---

### Stage 1 - Receiving and Reviewing Project Documents

**User Action**

The estimator receives an email from a builder or architect containing project documents: architectural floor plans, door schedules (sometimes handwritten or low quality), hardware specifications, and site information. The estimator reviews these documents to understand the scope of the project - how many doors, how many buildings, how many levels, and what types of doors are specified.

**System Response**

The Building App is not yet involved at this stage. The estimator is working outside the system, reading documents and forming a mental picture of the project scope.

**User Thoughts and Feelings**

The estimator is mentally mapping the project structure: "This is a five-level commercial building with approximately eighty door openings. There appear to be four main door types. The hardware specification calls for a master key system across all floors." At this stage there is a mixture of professional engagement with the challenge and some anxiety about the volume of data entry that lies ahead.

**Pain Point Addressed**

In the previous system, the estimator would at this point be opening a copy of the Excel spreadsheet template and beginning a manual setup process that could take thirty minutes to an hour before any meaningful data entry could begin.

**Opportunity**

The Building App will substantially reduce the time between receiving documents and having a functional project structure ready for data entry, because project setup is guided and template-based rather than manual.

---

### Stage 2 - Creating a New Project

**User Action**

The estimator navigates to the My Projects section of the Building App and clicks the "New Project" button. They complete the new project form, entering the project name, selecting the client from the client list (or creating a new client record), selecting the architect, entering site details (site name, address), and setting the project status. They complete the sub-sections for client contact details and architect contact details.

**System Response**

The system displays the new project form with clearly labelled sections: Project Details, Client Details, Site Details, Architect Details. Required fields are indicated. As the estimator types in the client name, the system offers matching suggestions from the existing client database, allowing selection of an existing client rather than re-entering client details. On submission, the system creates the project record, assigns it a project ID, and navigates to the new project's dashboard.

**User Thoughts and Feelings**

The estimator appreciates the structured form that guides them through all the necessary information. "I can see exactly what needs to be filled in. The client name autocomplete means I don't have to type out the full client details again - it remembered them from the last project we did for this client."

**Pain Point Addressed**

In the previous system, setting up a new project required creating a new folder structure on the shared drive, copying a spreadsheet template (risking starting from an outdated version), and manually entering all project details into the spreadsheet header area in an unvalidated, unstructured way.

**Opportunity**

All project details entered at this stage are immediately available to any authorised user in the system. The project manager assigned to this project (if it is awarded) will not need to be separately briefed on client and site details.

---

### Stage 3 - Setting Up the Project Structure

**User Action**

From the new project's dashboard, the estimator navigates to the Schedule section and begins setting up the project hierarchy. They add building(s) to the project, add levels to each building, and add areas to each level. For a simple project this might be a single building with five levels; for a complex project it might be multiple buildings with many levels and zones.

**System Response**

The system presents the project structure setup interface, allowing buildings, levels, and areas to be added with clear labels. The hierarchy is represented visually, making the structure immediately comprehensible. Shortcut options are available for common structures (e.g., "Add five levels to this building" as a single operation).

**User Thoughts and Feelings**

"The hierarchy makes sense. I can see the whole project structure at once and I can tell immediately if it matches what the drawings show." The estimator feels in control of the project structure and confident that the data they are about to enter will be organised logically.

**Pain Point Addressed**

In the spreadsheet system, project structure was implicit in how rows and sections were organised on the spreadsheet, with no formal hierarchy enforced. This led to inconsistency between estimators and made it difficult to generate level-by-level or area-by-area reports.

**Opportunity**

The formal project hierarchy enables automatic grouping and sub-totalling by building, level, and area in reports, providing a level of analytical granularity that was not available in the previous system.

---

### Stage 4 - Adding Doors to the Schedule

**User Action**

The estimator begins adding doors to the schedule. For a section of the project with many identical doors (for example, thirty standard fire-rated office doors on a commercial floor), the estimator uses the "Add Multiple Doors" function, specifying the quantity, the door type, and the shared attributes (fire rating, size, finish) in a single operation. For individual doors with unique specifications, the estimator adds them one at a time using the single door entry form.

**System Response**

The system adds the specified doors to the schedule grid, creating a row for each door with the shared attributes pre-populated. The doors are assigned reference numbers in sequence consistent with the drawing numbering convention. The schedule grid updates in real time as doors are added, showing the growing list of doors with their current specification status.

**User Thoughts and Feelings**

"Adding thirty doors at once is a huge time saver. I used to have to copy a row thirty times in the spreadsheet and then check each one to make sure the copy worked correctly. Now I just specify the quantity and it's done."

The estimator feels productive and in flow, able to move through the project's door list at a much higher rate than was previously possible.

**Pain Point Addressed**

Row-by-row entry in the spreadsheet system was the single most time-consuming aspect of the estimation process. The bulk entry capability directly addresses this.

**Opportunity**

Faster door entry means that more time can be spent on the higher-value aspects of the estimation: verifying hardware specifications, cross-checking against the drawings, and reviewing the completed schedule for consistency.

---

### Stage 5 - Specifying Hardware for Doors

**User Action**

The estimator selects a group of doors that share the same hardware specification and applies a hardware set template. The template pre-populates all the hardware fields for those doors with the standard items for that door type. The estimator then reviews the populated specification for accuracy and makes any door-specific variations (for example, a particular door on the fire escape route requires a different closer).

For doors where no applicable template exists, the estimator adds hardware items individually, selecting each product from the product database using an autocomplete search.

**System Response**

When a hardware set template is applied, the system updates all selected doors simultaneously, populating the hardware specification columns in the schedule grid. The update is immediate and visible. Individual hardware items can then be added, modified, or removed from specific doors without affecting the other doors in the group.

The product database autocomplete returns matching products as the estimator types, showing product code, description, and current price. Selecting a product populates the hardware field and automatically includes the current price in the cost calculations.

**User Thoughts and Feelings**

"The hardware set templates are exactly what I needed. I've set up templates for all the standard door types we use, and now specifying hardware for a typical commercial project takes a fraction of the time it used to. The product database autocomplete means I never have to look up a product code or worry about whether I've typed it correctly."

The estimator feels empowered by the combination of templates for common cases and a searchable product database for exceptions.

**Pain Point Addressed**

Repetitive manual entry of hardware specifications was the primary source of errors in the previous system. Hardware set templates eliminate the repetition, and product database selection eliminates the transcription errors.

**Opportunity**

Hardware set templates can be curated and maintained by a senior estimator, ensuring that all estimators are working from the same approved standard specifications rather than each developing their own conventions.

---

### Stage 6 - Reviewing and Validating the Completed Schedule

**User Action**

With all doors added and hardware specified, the estimator performs a systematic review of the schedule. They scan through all doors, checking that the specification is complete and consistent. The system's filtering capabilities allow them to filter by door type or hardware specification to quickly identify any doors that may have been missed or incorrectly specified.

They compare the total door count in the schedule against the count from the drawings to verify completeness.

**System Response**

The system displays the schedule with all current data. A summary panel shows the total number of doors, the number of hardware items, and the running cost total. Filters can be applied to show only doors of a specific type, or doors that lack a particular hardware specification. The system highlights any doors that are missing required specifications.

**User Thoughts and Feelings**

"The filter functionality is really useful for checking the schedule. I can filter to show only the fire-rated doors and then check that they all have the correct closers and seals. I couldn't do that kind of targeted check easily in the old spreadsheet."

The estimator feels confident in the completeness and accuracy of the schedule because the system supports structured validation.

**Pain Point Addressed**

Schedule validation in the spreadsheet system relied entirely on the estimator's diligence and memory. There was no systematic way to check for missing specifications or to filter by attribute.

**Opportunity**

Systematic validation at this stage reduces the risk of costly errors making it through to the BOQ and purchase order stages, where the consequences of errors (wrong products ordered, incorrect quantities) are more significant.

---

### Stage 7 - Generating the Bill of Quantities Report

**User Action**

Satisfied that the schedule is complete, the estimator navigates to the Reports section and selects "Generate BOQ". They select the scope (full project or specific buildings/levels) and the format options (grouping by level, by door type, etc.) and initiate the report.

**System Response**

The system generates the BOQ report from the current schedule data. The report is displayed in a preview panel showing all hardware items aggregated by product, with quantities, unit costs, and line totals clearly presented. A project total is shown at the bottom of the report. The report is branded with the Cemac logo and project details and is formatted in a manner consistent with Australian industry conventions.

The estimator can download the report as a PDF or export it in other available formats.

**User Thoughts and Feelings**

"The BOQ is generated automatically from the schedule. It's accurate, it's well formatted, and it took about three seconds. Compared to the forty-five minutes I used to spend manually building a BOQ in Word, this is extraordinary."

**Pain Point Addressed**

Manual BOQ generation was one of the most time-consuming steps in the previous workflow, and was also one of the most error-prone because it required manual aggregation of quantities and costs.

**Opportunity**

Because the BOQ is generated directly from the live schedule, it can be regenerated at any point if the schedule is updated. There is no risk of the BOQ being out of sync with the schedule.

---

### Stage 8 - Generating a Purchase Order

**User Action**

With the BOQ confirmed, the estimator (or the project manager, once the project is awarded) navigates to the Purchase Orders section and creates a new purchase order. They select the supplier, confirm the items from the BOQ that are to be included, review the purchase order line items, and submit.

**System Response**

The system generates a formatted purchase order document with all relevant details: supplier information, Cemac's company details, project reference, line items (product code, description, quantity, unit price, line total), total value, and any special instructions or terms. The purchase order is available for printing, emailing, or export.

**User Thoughts and Feelings**

"The purchase order pulls everything through from the schedule and the BOQ automatically. I just confirm it and it's ready to send. No copy-pasting, no reformatting."

**Pain Point Addressed**

Purchase order creation in the previous system required re-entering data from the schedule into a separate purchase order template in a different application, a process that was both time-consuming and a source of transcription errors.

**Opportunity**

Purchase orders are linked to the project in the system, so the project manager can track which orders have been placed, what has been delivered, and what is outstanding, all within the same system.

---

### Stage 9 - Handover to Project Management

**User Action**

With the schedule, BOQ, and initial purchase orders complete, the estimator formally sets the project status to "Awarded" and assigns the project to the relevant project manager. A notification is sent to the project manager.

**System Response**

The system updates the project status, records the project manager assignment, and sends a notification to the project manager. The project manager now has full access to the project record, including the schedule, BOQ, and purchase orders, all in their current state.

**User Thoughts and Feelings**

"The handover is now just a status change and a click. The project manager can see everything I've done, in the current state, without me having to email them copies of files or explain where to find anything."

**Pain Point Addressed**

The informal and often incomplete handover from estimator to project manager in the previous system was identified in the research as a significant source of information loss and project risk.

**Opportunity**

The seamless handover ensures continuity of project data from estimation through to delivery, with a complete history of the project available at all stages.

---

## 3. Journey Map 2 - Project Manager: Project Delivery and Progress Monitoring

### Journey Overview

**User:** Project Manager (e.g., John Assaf, David Farr)
**Goal:** Take on a newly awarded project, manage the procurement and delivery process, record variations, and generate a project progress report.
**Starting Point:** Notification that a project has been assigned to the PM
**End Point:** Project completed, all deliveries confirmed, final report generated

---

### Stage 1 - Project Assignment and Initial Review

**User Action**

The project manager receives a notification that a new project has been assigned to them. They navigate to the project from the notification link and review the project details: client, site, architect, scope (number of doors), total value, and the schedule created by the estimator.

**System Response**

The notification directs the PM directly to the project dashboard. The project dashboard displays a summary of all key project information, with links to the schedule, purchase orders, supply records, and reports. The project value and status are prominently displayed.

**User Thoughts and Feelings**

"I can see the entire project at a glance. The schedule is already built - I can see every door, every piece of hardware, and the costs. I can start working immediately without having to ask the estimator to explain what they've done."

**Pain Point Addressed**

In the previous system, project handover often involved a meeting between the estimator and PM, transfer of spreadsheet files, and a period of familiarisation before the PM could confidently understand the project scope.

**Opportunity**

Immediate access to complete project data allows the PM to start managing the project from the moment of assignment, reducing the time between project award and commencement of supply activities.

---

### Stage 2 - Reviewing and Confirming Purchase Orders

**User Action**

The PM reviews the purchase orders created during the estimation process. They verify that the orders are complete and accurate, make any adjustments needed (additional items, updated quantities based on confirmed drawings), and confirm or send the orders to suppliers.

**System Response**

The purchase order list for the project is displayed with each order's status (draft, confirmed, sent, partially received, complete). The PM can open each order to review its line items, edit if necessary, and change the status to confirmed when ready to send.

**User Thoughts and Feelings**

"I can see exactly what has been ordered and what hasn't. I can check each order against the schedule to confirm it's correct. Previously I had to cross-reference between the spreadsheet and a separate purchase order document - now it's all in one place."

**Pain Point Addressed**

Disconnected purchase order management in a separate system required double-handling of data and made it difficult to maintain a clear picture of what had been ordered versus what was still required.

**Opportunity**

Integrated purchase order management allows the PM to see the relationship between schedule requirements and purchasing activity, identifying gaps or duplicate orders at a glance.

---

### Stage 3 - Monitoring Supply and Deliveries

**User Action**

As hardware is received at the Cemac warehouse or delivered to site, the PM (or warehouse staff) records the delivery against the relevant purchase order in the Supply section of the project. They record the quantity received for each line item, note any discrepancies (short deliveries, wrong product, damaged goods), and flag outstanding items.

**System Response**

The system updates the supply status of each purchase order line item. The project dashboard reflects the updated delivery status, showing what percentage of the project's hardware has been received. Outstanding items are highlighted so the PM can identify and chase up shortfalls.

**User Thoughts and Feelings**

"I can see at a glance that we're 73% supplied on this project. I can click through to see exactly which items are outstanding and which supplier they're coming from. I know immediately who to call and what to ask about."

**Pain Point Addressed**

Supply tracking in the previous system was entirely manual, relying on physical dockets, handwritten notes, and memory. There was no systematic way to know the current supply status of a project.

**Opportunity**

Real-time supply visibility allows the PM to proactively identify supply problems before they become site delays, improving on-time delivery performance.

---

### Stage 4 - Processing a Variation

**User Action**

The builder contacts the PM to request a variation: two additional doors have been added to one floor, and the hardware specification on three existing doors needs to change. The PM reviews the request, discusses it with the estimator if needed, agrees on the commercial terms, and records the variation in the system.

The PM navigates to the Variations section of the project, creates a new variation record, adds the affected doors, and records the changes: two new doors added (with their specifications), hardware changes on three existing doors, and the agreed variation price. The schedule is updated to reflect the variation.

**System Response**

The system creates a variation record linked to the project, listing all changes with their commercial impact. The schedule is updated to include the new doors and the modified specifications. The project total value is updated automatically to include the variation. A notification is sent to the estimator and the GM.

**User Thoughts and Feelings**

"Recording a variation is now structured and systematic. I know I've captured everything: which doors are affected, what changed, and what it's worth commercially. I have a clear record that I can refer back to if there's ever a dispute about what was agreed."

**Pain Point Addressed**

Variation management in the previous system relied on email chains that were difficult to search and provided no systematic linkage between the variation description and the affected schedule items.

**Opportunity**

A structured variation register provides a clear commercial history of the project, supporting invoicing accuracy and enabling post-project analysis of variation patterns.

---

### Stage 5 - Communicating with Site and Clients

**User Action**

The PM needs to provide the site manager with an updated delivery schedule and confirm the specification for a particular door that the site manager has queried. They access the project, find the relevant door, and confirm the specification. They generate an updated project report to share with the site manager.

**System Response**

The system provides access to the current schedule for the specific door. The PM can view the full specification for that door, including all hardware items. A project report reflecting the current state of the project (including any variations) can be generated and shared.

**User Thoughts and Feelings**

"I can answer questions on the spot. If someone calls me about door D-205, I can pull it up immediately and see exactly what's specified. Previously I would have had to call someone in the office to look it up in the spreadsheet."

**Pain Point Addressed**

Remote access to project data was impossible with the previous desktop and spreadsheet-based system. Project managers had to be at their desks or rely on others to look up information.

**Opportunity**

Cloud-based access means PMs can access project information from anywhere, enabling faster responses to site queries and reducing the dependency on being physically present in the office.

---

### Stage 6 - Generating a Project Progress Report

**User Action**

The PM is required to provide a project progress report to the client and to the GM. They navigate to the Reports section of the project and generate a project progress report.

**System Response**

The system generates a report summarising the current state of the project: total doors, hardware items, project value, supply status (percentage delivered), outstanding purchase orders, variations recorded (number and value), and any items flagged for follow-up. The report is formatted with Cemac branding and is ready for printing or emailing.

**User Thoughts and Feelings**

"The report is generated from live data, so it's accurate as of right now. I don't have to spend an hour compiling data from different sources and manually calculating percentages. It's done in seconds."

**Pain Point Addressed**

Progress reporting in the previous system required manual compilation of information from multiple sources (spreadsheet, email, phone notes), was time-consuming, and could not always be guaranteed to reflect the current state of the project.

**Opportunity**

Automated, on-demand reporting enables more frequent and more accurate project communication, improving client satisfaction and internal visibility.

---

### Stage 7 - Project Completion

**User Action**

With all hardware delivered and the project complete, the PM marks all purchase orders as complete, confirms all supply lines are fully delivered, records the final project status, and generates a final project report.

**System Response**

The system confirms all orders and supply lines are marked as complete. The project status is updated to "Complete". A final project report is generated, providing a complete record of the project: all doors and hardware, all purchase orders, all supply confirmations, all variations, and the final project value.

**User Thoughts and Feelings**

"Closing out a project is now a formal and complete process. I have a comprehensive record of everything that happened on this project, and I know it's accurate because everything was recorded in the system as it happened."

**Pain Point Addressed**

Project close-out in the previous system was informal, with no systematic process for confirming completion and no guaranteed comprehensive record.

**Opportunity**

Comprehensive project records enable post-project review and analysis, supporting continuous improvement of processes and pricing.

---

## 4. Journey Map 3 - Admin / General Manager: System Administration and Business Oversight

### Journey Overview

**User:** Administrator / General Manager (e.g., Ali Tawfiek, Jason Prasad)
**Goal:** Onboard a new user, monitor all project values, manage inventory, and review overall business performance.
**Starting Point:** Need to add a new staff member to the system
**End Point:** Comprehensive business overview reviewed, system configuration current and accurate

---

### Stage 1 - Onboarding a New User

**User Action**

A new estimator has joined Cemac and needs access to the Building App. The admin navigates to the Admin Console and selects the Users widget. They click "Add New User", entering the new user's name, email address, and role (Estimator). They set a temporary password and trigger a welcome email.

**System Response**

The system creates the new user account, assigns the Estimator role (which determines what the user can access and do in the system), and sends a welcome email to the new user with login instructions. The new user appears in the Users list in the Admin Console.

**User Thoughts and Feelings**

"Adding a new user takes about two minutes. The role system means I only have to choose 'Estimator' and all the right permissions are automatically applied. I don't have to think about individual permissions."

**Pain Point Addressed**

In the previous system, onboarding a new user involved giving them access to the shared network drive and walking them through the folder structure and file naming conventions. There was no access control or role management.

**Opportunity**

Formal user management with role-based access control ensures that new staff have appropriate access from day one, without either under-provisioning (blocking them from what they need) or over-provisioning (giving them access to sensitive operations they shouldn't perform).

---

### Stage 2 - Assigning the New User to Projects

**User Action**

The new estimator is to be assigned to two existing projects to support an experienced estimator. The admin (or the GM) navigates to each project and assigns the new user as a contributing estimator.

**System Response**

The system records the user assignments against the projects. The new user can now access both projects within their Estimator role permissions. Notifications are sent to the new user indicating the projects they have been assigned to.

**User Thoughts and Feelings**

"Project assignment is straightforward. The new staff member has the right access to the right projects without any risk of them accidentally accessing confidential projects they're not assigned to."

**Pain Point Addressed**

Project-level access control was impossible with the file-based previous system, where access was managed only at the file system level.

**Opportunity**

Fine-grained project assignment allows the organisation to manage information sharing in a controlled and deliberate way.

---

### Stage 3 - Monitoring Project Portfolio Value on the Admin Dashboard

**User Action**

The GM opens the Admin Console to review the current state of the business. The Admin Console displays a set of widget cards showing key business metrics.

**System Response**

The Admin Console displays the following widgets with live data:
- **Users**: total number of active system users
- **Projects**: total number of active projects
- **Total Value**: aggregate value of all active projects
- **Products**: total number of products in the system
- **Architects**: number of architects associated with active projects
- **Clients**: number of active clients
- **Site Details**: summary of project locations
- **User Roles**: distribution of users across roles
- **Global Trash**: recently deleted records available for recovery

Each widget shows the current count or value and provides a link to the detailed management screen for that entity.

**User Thoughts and Feelings**

"I can see the total value of everything we have on our books right now. I can see how many projects are active, who is working on them, and what the portfolio is worth. This is the business overview I always wanted but could never get quickly before."

**Pain Point Addressed**

Compiling a business overview in the previous system required requesting current spreadsheet files from multiple staff members and manually aggregating the data, a process that could take hours and was never guaranteed to be complete.

**Opportunity**

Real-time business visibility enables more informed and timely business decisions. The GM can identify when the pipeline is thin (prompting pursuit of new opportunities) or when the team is at capacity (informing hiring decisions).

---

### Stage 4 - Managing Products and Inventory

**User Action**

The admin receives notification from an estimator that a supplier has discontinued a product and replaced it with an updated model. The admin navigates to the Products section of the Admin Console, finds the discontinued product, updates its record to mark it as discontinued, and adds the replacement product with the correct product code, description, and current pricing.

**System Response**

The product database is updated immediately. The discontinued product is flagged as inactive so it no longer appears in the product selection lists used by estimators. The new product is immediately available for selection in the schedule. Any existing projects that referenced the discontinued product retain their references for historical accuracy, but new specifications can only use active products.

**User Thoughts and Feelings**

"Managing the product database centrally means that all estimators are immediately working with the correct, current product information. I don't have to contact each estimator individually or worry about whether they've updated their own spreadsheet price lists."

**Pain Point Addressed**

In the previous system, price list updates were managed through periodic distributions of updated spreadsheet files, with no guarantee that all estimators had updated their own copies, leading to situations where estimates were based on stale pricing.

**Opportunity**

Centralised product management with immediate effect across all users ensures pricing accuracy and product currency across all estimating activity simultaneously.

---

### Stage 5 - Reviewing Overall Business Performance

**User Action**

The GM performs a periodic review of overall business performance using the Admin Console and the reporting tools. They view the total portfolio value, review which projects are at risk or running late, identify the most productive estimators (by project count and value), and review the variation history across recent projects.

**System Response**

The system provides a suite of cross-project reporting tools accessible from the Admin Console, presenting data across all projects simultaneously. Reports are generated live from current data and can be filtered by time period, client, estimator, or project status.

**User Thoughts and Feelings**

"I have a complete, current picture of the business. I can see what's profitable, what's at risk, who's busy, and where we're growing. I can make decisions based on actual data, not on gut feeling or partial information."

**Pain Point Addressed**

Business performance review in the previous system was essentially impossible in real time. The GM had to schedule review meetings, request information from staff, and compile reports manually, a process that could take days and was inevitably backward-looking.

**Opportunity**

Real-time business intelligence enables proactive management rather than reactive management, potentially improving overall business performance significantly.

---

### Stage 6 - Recovering a Deleted Record via Global Trash

**User Action**

An estimator has accidentally deleted a project from the system and contacts the admin to recover it. The admin navigates to the Global Trash section of the Admin Console, finds the deleted project record, and restores it.

**System Response**

The Global Trash displays all recently deleted records across the entire system, with the name of the user who deleted the record and a restore button. The admin clicks restore on the relevant project, confirming the restoration. The project is immediately restored to its pre-deletion state and is accessible again to all authorised users.

**User Thoughts and Feelings**

"Recovery from accidental deletion is straightforward. The Global Trash means that a moment of carelessness doesn't mean the loss of weeks of estimation work."

**Pain Point Addressed**

In the spreadsheet-based previous system, accidental deletion of file content or even entire files could result in permanent, unrecoverable data loss.

**Opportunity**

The safety net provided by the Global Trash reduces the anxiety associated with using the system, encouraging users to work more confidently without excessive caution.

---

## 5. Cross-Journey Touchpoints and Handoffs

The three primary journeys documented above are not independent; they intersect at several critical points. Understanding these intersections is important for ensuring that the system supports seamless collaboration and information sharing between roles.

**Estimator to Project Manager Handoff**

The most significant cross-journey touchpoint is the handoff from the estimator's project completion to the project manager's project initiation. In the Building App, this handoff is mediated by the shared project record: the estimator's completed work (schedule, BOQ, purchase orders) is immediately and automatically available to the PM without any file transfer, meeting, or document exchange.

**Project Manager to Admin/GM Visibility**

The project manager's supply and variation records feed directly into the Admin Console metrics visible to the GM. Changes recorded by the PM are immediately reflected in the business overview, providing real-time visibility without the need for formal reporting up the chain.

**Admin to All Users - Product Database**

The admin's management of the product database directly affects the experience of all estimators. When the admin updates product pricing or adds new products, those changes are immediately available to all estimators in their product selection interface.

**All Users to Admin - Notification and Oversight**

The admin can see significant actions taken by all users through the audit log and the Admin Console. This provides oversight without requiring the admin to be actively involved in day-to-day operations.

---

## 6. Opportunities Identified from Journey Mapping

The journey mapping process identified several opportunities for the application to add value beyond the core functional requirements. These are noted here for consideration in the Stage 2 planning process.

**Automated Supplier Notification**

At the point where the PM confirms a purchase order (Stage 2 of the PM journey), there is an opportunity for the system to automatically generate and send a formatted purchase order document to the supplier by email, eliminating the manual step of downloading and emailing the document.

**Milestone Notifications**

Automated notifications to the GM when a project reaches significant milestones (e.g., when a project is awarded, when 100% supply is confirmed, when a project is completed) would enhance the real-time visibility benefit without requiring the GM to actively check the system.

**Template Library Management**

The hardware set templates used by estimators could be managed and curated as a shared library accessible to all estimators, with an admin approval process for publishing new templates to the shared library.

**Variation Pattern Analysis**

The structured variation records collected over time could be analysed to identify patterns in the types and values of variations, informing both pricing strategy and specification practices.

---

## 7. Journey Map Validation Process

The journey maps documented in this report were validated through the following process:

**Draft Review with Users**

Draft journey maps were presented to participants from each user group and reviewed for accuracy. Participants were asked to confirm whether the mapped journey reflected their actual experience and to identify any stages that were inaccurate or incomplete.

**Workshop Walkthrough**

A workshop was conducted in which participants from each user group walked through their respective journey maps, narrating where the map matched their mental model of the workflow and where it diverged.

**Prototype Testing**

Key stages of the journey maps were tested with interactive prototypes of the Building App interface, confirming that the system design supported the intended journey. Observations from this testing informed iterative improvements to both the journey maps and the interface designs.

**Post-Development Verification**

Following development of the application, a final check was conducted to verify that the implemented system supported the journeys as mapped. Any discrepancies between the mapped journey and the implemented system were documented and resolved.

---

*Cemac Doors and Hardware - Building App R&D Documentation*
*Confidential - Internal Use Only*
