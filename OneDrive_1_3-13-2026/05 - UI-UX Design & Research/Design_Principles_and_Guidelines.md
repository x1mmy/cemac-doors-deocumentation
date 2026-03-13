# Design Principles and Guidelines
## Building App - Cemac Doors and Hardware

**Prepared for:** Cemac Doors and Hardware, Stanmore NSW
**Project:** Building App (app.building.com.au)
**Development Partner:** Wrappr Technologies Pty Ltd (ABN 16 617 165 152) via AIT (ABN 46 158 826 414)
**Classification:** Internal R&D Documentation

---

## Table of Contents

1. Introduction and Purpose
2. Principle 1 - Consistency
3. Principle 2 - Efficiency
4. Principle 3 - Clarity
5. Principle 4 - Feedback
6. Principle 5 - Accessibility
7. Principle 6 - Industry Alignment
8. Principle 7 - Trust and Data Integrity
9. Principle 8 - Progressive Disclosure
10. Principle 9 - Error Prevention and Recovery
11. Application of Principles in Practice
12. Design Governance and Review Process
13. Evolution of the Guidelines

---

## 1. Introduction and Purpose

This document defines the design principles that governed all user interface and user experience decisions made during the development of the Building App for Cemac Doors and Hardware. These principles were established at the outset of the design phase, informed by the UX research findings, and applied consistently throughout the design and development process.

Design principles serve a critical function in a complex bespoke software project: they provide a stable, shared framework for making design decisions, particularly in situations where multiple options are available and no single option is obviously superior on purely functional grounds. By articulating and agreeing on a set of core principles at the outset, the project team was able to make design decisions more quickly and consistently, and to resolve disagreements with reference to shared values rather than individual preference.

The principles documented here are not aspirational statements but operationally applied guidelines. Each principle is accompanied by a definition, the rationale for its inclusion, specific guidance on how it was applied in the application, and concrete examples drawn from actual design decisions.

These guidelines should be consulted whenever new features are designed, existing features are modified, or design disputes need to be resolved.

---

## 2. Principle 1 - Consistency

### 2.1 Definition

Consistency means that similar elements look the same, similar actions work the same way, and similar information is presented in the same format, throughout the application. Consistency operates at multiple levels: visual consistency (colours, typography, spacing, iconography), behavioural consistency (the same action always produces the same type of result), structural consistency (similar pages share the same layout and navigation patterns), and terminological consistency (the same word always means the same thing).

### 2.2 Rationale

Consistency reduces cognitive load. When users encounter a familiar pattern, they do not need to consciously think about how to interpret or interact with it - they can draw on their established knowledge of the pattern and direct their attention to the content rather than the interface. Inconsistency, by contrast, forces users to stop and consciously evaluate each new element they encounter, slowing them down and increasing the chance of error.

For a system like the Building App, which is used by staff with varying levels of technical proficiency and which is expected to be used intensively and at speed, consistency is especially important. Estimators entering data across hundreds of doors per project cannot afford to be slowed by inconsistent interface patterns.

The research phase identified that one of the frustrations with the existing spreadsheet-based system was its inherent inconsistency: different staff members structured their spreadsheets differently, used different conventions for product codes and descriptions, and formatted their reports in different ways. The new system was seen as an opportunity to impose beneficial consistency on what had been an inconsistently managed process.

### 2.3 How It Is Applied

**Navigation Consistency**

The left-hand navigation sidebar is present on every page of the application. The navigation items (Dashboard, User Profile, My Projects, Company, Preferences, Notifications, Support, Admin Console, Log Out) appear in the same order and at the same position on every screen. The active item is highlighted in a consistent manner. The sidebar can be collapsed to a narrow icon-only view, and this behaviour is consistent across all pages.

**Page Layout Consistency**

All primary content pages share a consistent layout: the Cemac-branded orange header bar occupies the top of the viewport; the dark navigation sidebar occupies the left side; and the main content area fills the remaining space. Within the content area, pages that display lists or tables follow a consistent pattern: a page heading at the top, summary statistics or key figures below the heading, filter and search controls, and then the main data table.

**Action Button Placement and Style**

Primary actions (creating a new record, saving a form, generating a report) are consistently represented by an orange primary button. Secondary actions (cancelling an operation, returning to the previous screen) are represented by a grey or outline button. Destructive actions (deleting a record) are represented by a red button with a confirmation step. These conventions are applied without exception across all modules.

**Table Design**

All data tables in the application share a consistent set of features: column headers that are labelled consistently with the same terminology used elsewhere in the system; alternating row colours for readability; action buttons (view, edit, delete) presented in a consistent position in the final column; and consistent pagination behaviour.

**Modal Dialogue Behaviour**

All modal dialogues (pop-up forms and confirmation messages) share a consistent structure: a heading identifying the action being performed, the relevant content, and a set of action buttons aligned to the right of the modal footer, with the primary action button to the right and the cancel or secondary action to its left.

**Icon Consistency**

A consistent set of icons is used throughout the application. The same icon always represents the same concept: the pencil/edit icon always means "edit this record"; the trash/bin icon always means "delete this record"; the eye/view icon always means "view in detail"; the share/export icon always means "share or export". Icons are never reused for different purposes in different contexts.

### 2.4 Examples

- The "Add New" button for adding a new project on the My Projects screen uses the same orange button style, the same position (top right of the content area), and the same icon as the "Add New" button for adding a new door on the Schedule screen.
- The confirmation dialogue for deleting a project uses the same structure (warning text, red confirm button, grey cancel button) as the confirmation dialogue for deleting a hardware item from the schedule.
- The search bar and filter controls on the My Projects screen are visually identical in style and behaviour to the search and filter controls on the Admin Console Users screen.

---

## 3. Principle 2 - Efficiency

### 3.1 Definition

Efficiency means that users can complete their tasks with the minimum necessary number of steps, the minimum amount of cognitive effort, and the minimum amount of time. An efficient interface anticipates common actions, makes them easy to perform, and minimises the burden of repetitive or low-value work. Efficiency does not mean cutting corners on functionality; it means designing functionality so that it is as easy to use as possible.

### 3.2 Rationale

The research phase identified that the existing tools imposed a very heavy burden of repetitive, low-value work on users, particularly estimators. Entering the same hardware specification fifty times (once for each door of a given type) in a spreadsheet is not a value-adding activity; it is a clerical burden that the technology should eliminate. Similarly, manually aggregating costs from a schedule to create a BOQ is a mechanical process that should be automated.

The scale of this inefficiency was significant. Estimates suggested that a meaningful proportion of an estimator's working time was spent on tasks that, in a well-designed system, could be performed automatically or with a single action. The opportunity cost of this inefficiency was correspondingly large.

Efficiency was therefore established as a primary design principle, with particular attention paid to the workflows that are performed most frequently and at the highest volume.

### 3.3 How It Is Applied

**Bulk Operations for Door Entry**

The most time-consuming single task in the existing workflow is entering doors and their hardware specifications into the schedule. The Building App supports bulk door addition, allowing an estimator to add multiple doors of the same type simultaneously, specifying the quantity and the shared attributes in a single operation rather than adding each door individually. This represents a potential reduction in data entry steps of an order of magnitude for projects with repeated door types.

**Hardware Set Templates**

Rather than specifying hardware item by item for each door, users can define and apply hardware set templates. A hardware set template captures the complete hardware specification for a given door type and can be applied to any door with a single action. This eliminates the need to repeatedly enter the same hardware items and dramatically reduces the risk of specification errors arising from inconsistent manual entry.

**Copy and Duplicate Functions**

For situations where a door is similar but not identical to an existing door, the copy/duplicate function allows users to create a copy of an existing door's full specification and then modify only the attributes that differ. This is substantially faster than creating the door from scratch.

**Keyboard Navigation and Shortcuts**

For power users who work with the schedule at high speed, keyboard navigation support is provided so that moving between cells, confirming entries, and triggering common actions can be done without reaching for the mouse. This is particularly valuable in the schedule grid where users may be working through a large number of entries in sequence.

**Automatic Calculations**

All cost calculations are performed automatically by the system whenever the underlying data changes. Users never need to manually recalculate totals, re-apply formulas, or worry about whether their displayed totals are up to date.

**Direct Report Generation**

BOQ reports, purchase orders, and project reports are generated directly from the current schedule data with a single action. There is no need to manually extract, aggregate, or format data. The report is produced immediately and can be previewed, printed, or exported.

**Smart Defaults**

Where appropriate, form fields are pre-populated with the most likely value or with the last value used. For example, when adding a new door, the default door type may be pre-set based on the most frequently used type in the current project. These smart defaults reduce the number of fields that need to be filled in for common cases, while remaining editable for exceptions.

**Contextual Actions**

Actions are made available at the point where they are needed. For example, actions related to a specific door (edit, copy, delete) are accessible directly from the schedule row without navigating to a separate screen. Actions related to a project (generate report, create purchase order) are accessible from the project view without navigating away from the project context.

### 3.4 Examples

- An estimator adding fifty identical doors to a schedule can do so with a single "Add Multiple Doors" operation, specifying the quantity as 50 and the shared attributes once, rather than repeating the add-door operation fifty times.
- Generating a BOQ for an entire project takes a single button click from the project view, producing a formatted, print-ready document in seconds, compared to the thirty-plus minutes the same process might take manually in the existing system.
- Applying a hardware set template to a selected group of doors updates all selected doors simultaneously, with a single confirmation action.

---

## 4. Principle 3 - Clarity

### 4.1 Definition

Clarity means that the purpose, content, and available actions of every screen are immediately understandable to the user. Clear interfaces use unambiguous labels, logical information hierarchies, appropriate visual emphasis to direct attention to the most important elements, and sufficient context to enable informed decision-making. Clarity is the opposite of ambiguity, clutter, and cognitive overload.

### 4.2 Rationale

The users of the Building App include people with a wide range of technical proficiency and varying levels of experience with software applications. Some users - particularly those who have been in the industry for many years - may be highly expert in the domain but less familiar with contemporary software conventions. Others may be technically proficient but new to the door and hardware domain. The interface needs to be clear enough to be usable by both groups.

Clarity also supports efficiency: users who understand immediately what a screen is for and what their options are can act quickly. Confusion, by contrast, leads to hesitation, errors, and the need for assistance.

### 4.3 How It Is Applied

**Page and Section Headings**

Every page has a clear heading that identifies it unambiguously. Section headings within pages divide the content into clearly labelled areas. Users always know where they are within the application.

**Clear Labelling of All Data Fields**

Every data field has a label that accurately describes its content. Labels use plain language and industry-standard terminology. Abbreviations are avoided except where the abbreviation is so universally understood in the industry that the full form would seem unusual.

**Logical Information Hierarchy**

On complex screens such as the schedule view, information is organised according to a logical hierarchy that reflects the structure of the underlying data. The most important information (door reference, door type) is presented in prominent positions; supplementary detail is presented in supporting positions. Users can navigate the hierarchy intuitively without needing to search for information.

**Status Indicators**

Project status, delivery status, and other categorical states are indicated using a combination of colour coding and text labels. Colour alone is never used as the sole indicator (this is also an accessibility requirement), so a project that is "active" will be shown with both a coloured status badge and the word "Active". Status categories are clearly defined and consistently applied.

**Contextual Help and Tooltips**

Where a field or feature might not be immediately self-evident, a tooltip (displayed on hover) provides a brief, plain-language explanation. Tooltips are used judiciously - not so frequently that they become noise, but in places where the research identified genuine potential for confusion.

**Clear Call-to-Action Buttons**

Buttons are labelled with clear, action-oriented text (e.g., "Add Door", "Generate BOQ", "Save Project") rather than generic labels (e.g., "Submit", "OK"). The label tells the user exactly what will happen when they click.

**Empty State Messages**

When a section of the application contains no data (e.g., a project with no doors added yet, or a user with no notifications), a clear empty state message is shown that explains what is missing and provides guidance on the next step.

### 4.4 Examples

- The Admin Console widget cards display a large, prominently formatted number alongside a descriptive label (e.g., "47 Active Projects", "312 Products"). The most important information is immediately readable without requiring the user to process surrounding context.
- The schedule view uses a clear grid layout with door references as row headers and hardware category labels as column headers, making the dual-axis structure immediately apparent and navigable.
- Project status badges use both a colour (e.g., green for active, grey for archived) and a text label, so the status is readable regardless of the user's colour perception.

---

## 5. Principle 4 - Feedback

### 5.1 Definition

Feedback means that the system communicates clearly and promptly to users about the result of their actions and the current state of ongoing processes. Every significant user action should produce a visible response that confirms what happened, indicates whether it was successful, and provides relevant next steps if appropriate.

### 5.2 Rationale

Without feedback, users cannot be confident that their actions have had the intended effect. In a data-intensive application used for high-value commercial work, this lack of confidence can lead to repeated actions (entering the same data twice), hesitation and workflow disruption, or - worst of all - incorrect assumptions that data has been saved when it has not.

The research phase identified that users of the existing spreadsheet-based system had developed habits of repeatedly saving and checking their work, motivated by a lack of confidence that changes had been preserved. These habits added time and cognitive overhead to every task. The new system needed to provide such reliable feedback that these defensive behaviours were unnecessary.

### 5.3 How It Is Applied

**Automatic Save Notifications**

The application saves data automatically whenever a change is made. A subtle, unobtrusive indicator in the interface confirms that the most recent change has been saved. This indicator is designed to be noticeable without being distracting - it appears briefly and then fades, reassuring the user without demanding their attention.

**Success Messages**

When a user completes a significant action (creating a new project, adding a hardware item, generating a report), a success notification is displayed. These notifications are styled distinctively (typically in green) and confirm the specific action that has been completed (e.g., "Project 'Circular Quay Tower' has been created successfully").

**Error Messages**

When an action cannot be completed (because a required field is empty, because a value is invalid, or because a system error has occurred), an error message is displayed that clearly identifies what went wrong and, where possible, what the user should do to resolve the issue. Error messages are styled in red and are positioned close to the relevant field or action.

**Validation Feedback**

Form fields validate their content as the user completes them (inline validation), rather than waiting until the form is submitted. This provides immediate feedback when a field has been filled incorrectly, allowing the user to correct it at once rather than discovering the error after completing the entire form.

**Loading Indicators**

When the system is performing an operation that takes a non-trivial amount of time (such as generating a large report or loading a project with many doors), a loading indicator is displayed so that the user knows the system is working and has not frozen or crashed.

**Confirmation Dialogues for Destructive Actions**

Before performing a destructive action (deleting a record, discarding unsaved changes), the system presents a confirmation dialogue that clearly describes what will happen and requires explicit confirmation. This provides a safety checkpoint that prevents accidental data loss.

**Highlighting Recent Changes**

When a user makes a change to the schedule (such as modifying a hardware specification), the affected row or cell is briefly highlighted to visually confirm which data has changed. This is particularly useful when applying bulk changes, as the highlight shows immediately which records have been affected.

### 5.4 Examples

- After adding a new door to the schedule, the new row appears immediately in the grid, the door count updates in the project summary, and a brief success notification confirms "Door added successfully". The user receives three distinct feedback signals confirming the action.
- If a user attempts to submit a new project form with required fields empty, the empty fields are immediately highlighted in red with explanatory messages (e.g., "Project Name is required"), and the form does not advance until the issues are resolved.
- After generating a BOQ, the document is displayed in a preview panel and a success message confirms "BOQ generated - ready to download". The user can see the output immediately without navigating away.

---

## 6. Principle 5 - Accessibility

### 6.1 Definition

Accessibility means that the application can be used effectively by people with a range of abilities, including those with visual impairments (including colour blindness), motor impairments (affecting mouse or keyboard use), and cognitive differences. Accessibility is not merely a desirable extra; it is a fundamental quality requirement for a professional application.

### 6.2 Rationale

The Building App is used by a diverse workforce, and it is both good practice and a reasonable expectation that a professionally developed application will meet modern accessibility standards. Beyond considerations of individual users, an accessible application is typically also a more usable application for all users, because the same design choices that benefit users with impairments (clear contrast, logical structure, keyboard navigability) also reduce cognitive load and improve efficiency for users without impairments.

The design team was directed to target compliance with WCAG 2.1 Level AA as a minimum standard, consistent with Australian Government guidance on digital accessibility.

### 6.3 How It Is Applied

**Colour Contrast**

All text and interactive elements are designed to meet the WCAG 2.1 minimum contrast ratio requirements. The primary Cemac orange (#F47920) was assessed for contrast against the white and light grey backgrounds used in the content area. Where the orange was used for text or interactive labels, the contrast was verified to meet Level AA requirements. Dark text on light backgrounds throughout the content area provides high contrast and readability.

**Not Relying on Colour Alone**

As noted in the Clarity principle, colour is never used as the sole means of conveying information. Status badges, for example, use both colour and text. Error states use both a red colour and a text message. This ensures that users with colour vision deficiencies can still interpret the full meaning of the interface.

**Keyboard Navigation**

The application supports full keyboard navigation, allowing users to move through all interactive elements using the Tab key, activate buttons and links using the Enter key, and navigate select lists and other controls using arrow keys. The tab order follows the logical reading order of the page, meaning that keyboard-only users can navigate the application in a sensible sequence.

**Focus Indicators**

Interactive elements display a clearly visible focus indicator when they are focused via keyboard navigation. This indicator makes it clear to keyboard users which element is currently active. The default browser focus indicator has been supplemented with a more visible custom indicator where needed to ensure sufficient prominence.

**Form Labelling**

All form fields are associated with a programmatic label that is readable by screen reader software. Labels are not merely visual; they are implemented using proper HTML `<label>` elements or ARIA attributes so that assistive technology can convey the field's purpose to users who cannot see the screen.

**Error Identification**

Error messages are presented in a way that can be identified by screen readers, including the use of ARIA attributes to associate error messages with the fields they relate to. Users navigating by screen reader are informed when an error has occurred and can navigate directly to the relevant field.

**Logical Heading Structure**

Page headings and section headings use a logical heading hierarchy (H1 for page title, H2 for major sections, H3 for subsections) that allows screen reader users to navigate the page structure efficiently.

**Sufficient Touch Target Sizes**

Buttons and interactive elements are sized sufficiently to be activated accurately on touchscreen devices. This also benefits users with motor impairments who may have difficulty with precise pointing.

### 6.4 Examples

- The orange primary button uses white text on the orange background. The contrast ratio was tested using multiple tools and found to meet WCAG 2.1 AA requirements for normal text size.
- The delete confirmation dialogue cannot be triggered by the keyboard alone without first navigating to and activating the delete button; the confirmation button is focused automatically when the dialogue opens, preventing accidental triggering.
- The schedule grid supports keyboard navigation between cells, allowing users to move across the schedule using arrow keys.

---

## 7. Principle 6 - Industry Alignment

### 7.1 Definition

Industry alignment means that the application uses the terminology, conventions, workflows, and conceptual structures that are standard in the Australian commercial door and hardware industry. The application should feel to experienced industry practitioners as if it was designed by someone who understands their world.

### 7.2 Rationale

The research phase revealed that existing generic software products, including some that were nominally designed for the door and hardware industry, used terminology and structures that did not accurately reflect Australian industry practice. This created a translation burden: users who were expert in their domain had to constantly translate between the domain language they thought in and the software language they had to use.

This translation burden is both cognitively expensive and a source of errors. It also creates resistance to adoption, as users who find that software speaks a different language from their expertise are less likely to trust and engage with it.

The Building App was designed from the outset to eliminate this translation burden by using the correct industry terminology throughout.

### 7.3 How It Is Applied

**Terminology Review**

Every label, heading, field name, and tooltip in the application was reviewed against a glossary of Australian commercial construction industry terminology compiled during the UX research phase. Labels were updated or confirmed during this review process.

**Schedule Structure**

The schedule structure (doors as rows, hardware as columns) matches the structure of the physical door schedules used in Australian construction documents. This means that experienced estimators moving from paper-based or spreadsheet-based schedules to the Building App encounter a familiar conceptual structure rather than an alien one.

**Product and Hardware Categorisation**

The categorisation of hardware products within the system follows the conventions used in Australian hardware schedules and specification documents. Hardware items are categorised and labelled in ways that match the way specification documents describe them.

**Report Formats**

Reports generated by the application (BOQ, purchase orders, project summaries) are structured and formatted to match the conventions used for these document types in the Australian construction industry. Clients and builders receiving documents generated by the Building App encounter familiar document structures.

**Workflow Sequence**

The workflow supported by the application (project setup, schedule creation, hardware specification, BOQ generation, purchase order generation, supply tracking) matches the actual sequence of activities in the door and hardware supply business. The application does not impose an artificial workflow that requires users to work in an unfamiliar sequence.

### 7.4 Examples

- The field for specifying a door's fire rating uses the terminology "Fire Rating" rather than any software-specific label, and the dropdown options reflect the actual fire rating designations used in Australian construction (e.g., FRL -/60/60) rather than generic categories.
- The BOQ report format follows the structure expected by Australian quantity surveyors and builders, making it directly usable without reformatting.
- The hardware specification fields use the terms "Finish", "Function", and "Backset" which are standard in the Australian door hardware industry.

---

## 8. Principle 7 - Trust and Data Integrity

### 8.1 Definition

Trust means that users can rely on the data displayed by the application to be accurate, current, and complete. Data integrity means that the system prevents, detects, and recovers from conditions that would cause the data to become inaccurate or corrupted.

### 8.2 Rationale

The research phase identified that a fundamental problem with the existing spreadsheet-based system was that users could not trust the data they were working with. Spreadsheets could be modified by anyone, formulas could be broken silently, and there was no way to know whether the file on screen represented the current authoritative state of the project or an outdated copy. This distrust led to defensive behaviours (repeatedly checking and re-checking data, cross-referencing multiple sources) that added substantial overhead to every task.

The new system needed not only to be reliable in fact, but to be perceived as reliable by users. Trust is earned through consistent and transparent behaviour.

### 8.3 How It Is Applied

**Single Source of Truth Architecture**

All project data is stored in a single central database, not in local files or user-managed documents. Any user accessing a project sees exactly the same data as any other user, at any time. There is no possibility of version divergence.

**Automatic and Continuous Saving**

Data is saved to the server continuously as changes are made. Users never need to manually save their work, and there is no risk of data loss from forgetting to save. The save status is communicated clearly as described in the Feedback principle.

**Data Validation at Entry**

The system validates data as it is entered, preventing the storage of invalid values. For example, product code selection is done from a validated list rather than by free-text entry; numeric fields reject non-numeric input; required fields cannot be submitted empty. This prevents the accumulation of data quality problems over time.

**Role-Based Access Control**

Only users with appropriate roles can perform potentially data-damaging operations such as deleting projects or modifying the product database. This limits the opportunity for inadvertent data damage.

**Soft Delete and Global Trash**

Deleted records are not immediately and permanently removed from the database. Instead, they are moved to a "trash" state and can be recovered by an administrator for a defined retention period. This provides a safety net against accidental deletion.

**Audit Logging**

Changes to project data are logged, providing an audit trail that records who made what changes and when. This both supports accountability and enables investigation and recovery in the event of data problems.

### 8.4 Examples

- The Admin Console includes a Global Trash widget from which administrators can review and restore recently deleted records, providing a safety net that was entirely absent from the previous spreadsheet-based system.
- When a user modifies a project's hardware specification, the change is immediately reflected for all other users viewing that project, ensuring that there is never a state in which different users see different versions of the same data.

---

## 9. Principle 8 - Progressive Disclosure

### 9.1 Definition

Progressive disclosure is the design strategy of presenting only the information and options that are relevant to the user's current task, and revealing additional detail or options only when and if the user requests or requires them. This principle manages complexity by showing complexity progressively rather than all at once.

### 9.2 Rationale

The Building App manages a large amount of complex data. Displaying all of this data all of the time would result in screens that are overwhelming and unusable. Progressive disclosure allows the system to be simultaneously simple for users performing straightforward tasks and powerful for users who need to access advanced functionality.

### 9.3 How It Is Applied

**Dashboard-to-Detail Navigation**

High-level views (the project list, the admin dashboard) show summary information with the option to drill down into detail. Users performing routine work may never need to go beyond the summary level, while users who need detailed information can reach it efficiently.

**Expandable Schedule Rows**

In the schedule view, a door row displays a summary of its key attributes by default, with the option to expand the row to show full hardware detail. This keeps the high-level view of the schedule readable while making full detail accessible.

**Advanced Options in Forms**

New project and new door forms present the most essential fields prominently, with advanced or optional fields accessible through an "Advanced Options" or expandable section. This means that users performing common operations are not required to navigate past a long list of rarely-needed fields.

**Contextual Action Menus**

Rather than displaying all available actions for every record at all times, actions are presented in a compact set of icons that expand to show full labels on hover, or are grouped into a contextual action menu that appears only when the user interacts with the record.

### 9.4 Examples

- The My Projects screen shows each project as a row with key summary information (project name, client, status, total value). Full project detail is accessed by clicking through to the project dashboard. Users who only need to find and open a project are not forced to navigate through detail they do not need.
- The schedule view's column grouping allows hardware categories to be collapsed to show only summary totals, reducing visual complexity when the user needs to see the overall structure of the schedule rather than the detail of each hardware specification.

---

## 10. Principle 9 - Error Prevention and Recovery

### 10.1 Definition

Error prevention means designing the interface to minimise the likelihood that users will make mistakes. Error recovery means ensuring that when mistakes do occur (as they always will), users can identify and correct them with minimal difficulty.

### 10.2 Rationale

The research phase documented numerous instances of consequential errors in the existing system - incorrect formulas, accidentally overwritten data, misapplied specifications - many of which were difficult or impossible to reverse. The new system was expected to reduce the frequency of errors and, for errors that did occur, to make recovery straightforward.

### 10.3 How It Is Applied

**Dropdown Selection Instead of Free-Text Entry**

Where the valid values for a field form a defined set (product codes, door types, hardware finishes, project statuses), the field uses a dropdown or autocomplete selector rather than a free-text input. This prevents invalid values from being entered and ensures consistency in the data.

**Required Field Validation**

Fields that are required for a record to be meaningful are flagged as required and cannot be submitted empty. The form guides the user to complete required information before proceeding.

**Confirmation for Destructive Actions**

As described under the Feedback principle, destructive actions require explicit confirmation. The confirmation dialogue clearly states what will be deleted or changed and cannot be bypassed.

**Undo / Global Trash**

The global trash provides a recovery path for deleted records. An audit log provides a reference point for identifying what has changed.

**Informative Error States**

When an error does occur, the error message provides sufficient information for the user to understand what went wrong and what to do next. Error messages do not simply say "An error occurred" - they specify the nature of the error and the required corrective action wherever possible.

**Bulk Operation Preview**

When a bulk operation (such as applying a hardware set to multiple doors) is about to be performed, the system shows a summary of what will change and asks for confirmation before proceeding. This prevents large-scale unintended changes.

### 10.4 Examples

- Product codes are selected from a validated dropdown backed by the central product database, rather than typed manually. This prevents misspelled codes, discontinued products, and product codes that do not exist from entering the schedule.
- The "Delete Project" action requires the user to type the project name as confirmation before deletion is permitted, providing a strong safeguard against accidental project deletion.

---

## 11. Application of Principles in Practice

The principles documented above were not applied in isolation but in combination, and the interplay between them required careful judgement. For example, the Efficiency principle (which favours fewer steps) and the Error Prevention principle (which favours confirmation steps) are in tension when it comes to bulk operations. In such cases, the design team applied professional judgement, informed by the research findings, to determine the appropriate balance.

During the design process, each proposed design decision was explicitly evaluated against the applicable principles. In cases where a design choice could not satisfy all applicable principles simultaneously, the choice that best served the most critical user needs identified in the research was preferred.

Regular design reviews were conducted in which both the Cemac team (as domain experts) and the development team (as technical experts) assessed proposed designs against these principles, ensuring that the principles remained operative throughout the development process rather than being applied only at the initial design stage.

---

## 12. Design Governance and Review Process

To ensure consistent application of these principles throughout the project:

- All new screen designs were reviewed against the principles checklist before being approved for development.
- Any departure from the established principles required explicit documentation of the rationale.
- Usability testing sessions included specific assessment of principle adherence, with findings fed back into design iterations.
- The principles document was made available to all members of both the Cemac and development partner teams, ensuring shared understanding of the design values guiding the project.
- A design review was conducted at the end of each development sprint to verify that implemented features matched approved designs and adhered to the principles.

---

## 13. Evolution of the Guidelines

These guidelines were established at the outset of the design phase and were applied throughout Stage 1 of development. They are intended as living documents that may be refined or extended as the application evolves.

For Stage 2 development (covering Notifications, Preferences, and additional features), the guidelines will be reviewed to determine whether any updates are required. Any updates will be documented with a clear record of what changed and why, ensuring that the design history of the application remains accessible for future reference.

New features added in Stage 2 and beyond will be assessed against these principles in the same manner as Stage 1 features, ensuring that the design consistency and quality established in the initial development are maintained as the application grows.

---

*Cemac Doors and Hardware - Building App R&D Documentation*
*Confidential - Internal Use Only*
