# Efficiency Gains Analysis - Cemac Doors and Hardware Building App

## Document Purpose

This document provides a detailed, workflow-by-workflow analysis of the efficiency gains achieved through the implementation of the Building App. For each major operational workflow, the pre-implementation process is described in full step-by-step detail, followed by the post-implementation process as enabled by the Building App. Time savings, error risk reductions, and quality improvements are estimated and documented for each workflow.

This analysis is based on structured interviews with operational staff, observation of pre-implementation processes, and post-implementation operational monitoring. It serves as an evidentiary record of the productivity improvements delivered by the Building App and supports ongoing assessment of the return on the development investment.

---

## Workflow 1: Creating a New Project Schedule from Architectural Drawings

### Overview

This is the foundational workflow of Cemac's estimating function. All downstream workflows depend on the accuracy and completeness of the project schedule. The transition from a manual, Excel-based process to the structured, guided process in the Building App represents one of the most significant individual efficiency improvements achieved.

### Steps Before (Pre-Implementation)

1. Receive architectural drawings and project documentation from client or architect, typically as PDF files attached to email.
2. Print or display drawings on screen for reference during data entry.
3. Open the shared network drive and locate the most current version of the Excel costing workbook template (a step that itself caused confusion due to multiple versions of the template file being present on the drive).
4. Create a copy of the template file and rename it using the project-specific naming convention (for example, "Project_ABC_HardwareSched_v1_DavidF.xlsx").
5. Open the copied file and begin entering project metadata: project name, client name, site address, estimator name, and date.
6. Scroll through architectural drawings to identify each door on the drawings, noting door numbers, leaf dimensions, door types, and fire rating requirements.
7. Manually enter each door number into a new row in the Excel schedule.
8. For each door, manually enter leaf width, height, and thickness from the drawing details.
9. For each door, determine the applicable hardware set based on the door type and the project specification.
10. Look up the hardware items in the nominated hardware set from supplier catalogues (physical booklets or PDF files), identifying the correct item codes for each hardware category (hinges, locksets, closers, seals, etc.).
11. Manually enter each hardware item code and description into the appropriate cell in the schedule.
12. Enter quantities for each hardware item per door.
13. Look up current pricing for each hardware item from supplier price lists.
14. Enter unit prices into the schedule.
15. Verify that Excel formulas have correctly calculated extended costs for each line item.
16. Manually check column and row totals to verify formula integrity.
17. Review the completed schedule against the architectural drawings to check for missed doors or incorrect specifications.
18. Save the file to the shared network drive.
19. Send the file (or a path to it) to a colleague for internal review.
20. Await review feedback, typically via email or verbal communication.
21. Open the file and make corrections based on review feedback.
22. Save a new version of the file (incrementing the version number in the filename).
23. Repeat review and correction cycle until the schedule is approved.

**Total step count: 23 steps**

### Steps After (Post-Implementation)

1. Log in to the Building App at app.building.com.au via Chrome browser.
2. Navigate to "My Projects" and select "Create New Project."
3. Enter project metadata (project name, client, site address) into the new project form and save.
4. Navigate to the Schedule tab within the new project.
5. Add doors to the schedule using the structured entry interface: enter door number, select dimensions from validated drop-down options, select door type and fire rating.
6. Apply hardware sets to doors by selecting from the pre-configured hardware set library, which automatically populates hardware items and quantities for each set.
7. Review auto-populated hardware items and adjust individual specifications where required by the project-specific specification.
8. Save the schedule. The system automatically calculates all quantities, costs, and totals.
9. Mark the schedule as ready for internal review using the review workflow within the app.
10. Reviewer accesses the schedule via the same application, reviews specifications, and adds comments or approves directly within the system.
11. Estimator addresses any comments and marks the schedule as approved.

**Total step count: 11 steps**

### Time Saved Estimate

Pre-implementation, a typical 80 to 120 door project schedule required 12 to 18 hours of estimator time. Post-implementation, the same project is estimated to require 5 to 8 hours, a saving of 7 to 10 hours per project (approximately 55 to 60% reduction).

For complex projects of 200 or more doors, pre-implementation time was 30 to 40 hours. Post-implementation, 14 to 20 hours is estimated, a saving of 16 to 20 hours per project (approximately 50% reduction).

### Error Risk Reduction

- Eliminated: Risk of using incorrect template version (step 3 above)
- Eliminated: Excel formula errors in quantity and cost calculations
- Eliminated: Manual hardware code lookup errors (replaced by validated hardware library)
- Eliminated: Version control errors from manual file naming
- Substantially reduced: Hardware specification errors due to validated set-based entry
- Substantially reduced: Missed doors due to structured entry interface

### Quality Improvement

The structured scheduling environment enforces consistent specification practices across all estimators and all projects. Hardware specifications derived from the validated set library are more accurate and consistent than those produced by individual manual lookup. The system's review workflow creates a clear, documented approval record for each schedule, improving accountability and auditability.

---

## Workflow 2: Generating a Bill of Quantities

### Overview

The Bill of Quantities (BOQ) is the primary client-facing pricing document produced by Cemac's estimating function. It must be accurate, professionally formatted, and produced in multiple variants (cost, sell, unpriced, and combined) for different purposes. The transition to automated BOQ generation from the Building App is one of the most dramatic efficiency improvements in the entire system.

### Steps Before (Pre-Implementation)

1. Confirm that the internal hardware schedule is finalised and approved.
2. Open the Excel costing workbook containing the finalised schedule.
3. Open a separate BOQ document template (a formatted Excel workbook or Word document with Cemac branding).
4. Manually copy or re-key summary data from the schedule into the BOQ document. (Attempting to link cells between files via Excel often caused broken links when files were moved or renamed.)
5. Apply sell pricing by manually adding margin percentages to each cost line. (Margin rates were not stored in the schedule and required manual application.)
6. Format line items for the BOQ presentation format, which differed from the internal schedule format.
7. Group and subtotal hardware items by hardware category for BOQ presentation.
8. Calculate and enter section subtotals manually.
9. Calculate and enter overall project total.
10. Apply GST calculation manually and enter into the document.
11. Review all figures for accuracy against the source schedule.
12. Format document headers, footers, project details, and table formatting to match the required presentation standard.
13. Save the formatted BOQ as an Excel file.
14. Export the file to PDF for client distribution.
15. Repeat the above process to produce an unpriced version (hiding or deleting cost columns) for tender submission.
16. Repeat the above process to produce a cost version (without margin) for internal review.
17. Save all versions to the project folder on the shared drive, ensuring consistent version numbering.
18. Email BOQ documents to relevant recipients.
19. If changes are subsequently required to the schedule, repeat the above process from step 3 onwards for all affected BOQ versions.

**Total step count: 19 steps (repeated per version and per revision)**

### Steps After (Post-Implementation)

1. Confirm that the project schedule is finalised and approved in the Building App.
2. Navigate to the Reports tab within the project.
3. Select the BOQ report type and choose the desired format (cost, sell, unpriced, combined).
4. The system generates the formatted BOQ report automatically in seconds.
5. Review the generated report on screen.
6. Export the report to PDF or the required format.
7. Distribute the document via email or other channel.
8. To produce additional BOQ variants, return to step 3 and select the alternate format. No additional data entry is required.
9. If schedule changes are made, regenerate the BOQ from the updated schedule data - all BOQ variants update automatically from the single underlying dataset.

**Total step count: 9 steps (all versions generated from one dataset, no re-entry required)**

### Time Saved Estimate

Pre-implementation BOQ preparation consumed 3 to 6 hours for a typical project, producing all required variants. Post-implementation, the same output is produced in under 15 minutes. This represents a time saving of 2.75 to 5.75 hours per BOQ production event, or a reduction of approximately 90 to 95%.

### Error Risk Reduction

- Eliminated: Manual data re-entry from schedule to BOQ document
- Eliminated: Broken Excel cell links between schedule and BOQ files
- Eliminated: Manual margin calculation errors
- Eliminated: Manual GST calculation errors
- Eliminated: Version discrepancies between different BOQ variants
- Eliminated: Risk of distributing a BOQ based on an outdated schedule version

### Quality Improvement

All BOQ variants are generated from the same underlying dataset, guaranteeing consistency across all versions. The automated formatting produces consistently professional documents across all projects and all estimators. The immediate regeneration capability after schedule changes ensures that clients always receive documents based on current data.

---

## Workflow 3: Creating a Purchase Order

### Overview

Purchase order creation is a procurement-critical workflow that must be accurate and timely to ensure project delivery schedules are met. The pre-implementation process was heavily manual and error-prone due to the need to compile order details from multiple sources.

### Steps Before (Pre-Implementation)

1. Obtain an approved copy of the finalised hardware schedule.
2. Manually review the schedule to identify all hardware items to be ordered, noting item codes, descriptions, and quantities.
3. Sort or group hardware items by supplier (based on estimator knowledge of which supplier stocks which items - there was no systematic assignment in the schedule).
4. Create a separate list for each supplier's items.
5. Open a PO template document (Word or Excel) for the first supplier.
6. Enter the supplier's details (name, address, contact) manually.
7. Enter Cemac's project details manually.
8. Manually enter each line item from the supplier's item list into the PO table (item code, description, quantity, unit price, extended price).
9. Check and sum the PO total.
10. Apply GST manually.
11. Enter any special instructions or delivery requirements.
12. Review the PO for accuracy against the source schedule.
13. Save the PO document.
14. Print or PDF the PO.
15. Obtain approval from the General Manager or project manager.
16. Send the PO to the supplier via email.
17. File a copy of the PO in the project folder.
18. Repeat steps 5 to 17 for each additional supplier.
19. Record PO numbers and supplier confirmations in a separate tracking spreadsheet.
20. Follow up with suppliers on unconfirmed orders via email or phone.

**Total step count: 20 steps (repeated per supplier)**

### Steps After (Post-Implementation)

1. Navigate to the Orders module within the project in the Building App.
2. Select the doors and hardware items to be included in the purchase order.
3. The system automatically groups selected items by supplier based on the hardware item supplier assignments.
4. Review the grouped order items and adjust quantities if required.
5. Select "Generate Purchase Order" for each supplier group.
6. The system generates a formatted PO document for each supplier.
7. Review the generated POs.
8. Export POs and send to suppliers via email.
9. PO records are automatically saved within the project's order history.

**Total step count: 9 steps (all suppliers processed in a single workflow)**

### Time Saved Estimate

Pre-implementation, creating a full set of POs for a project with three to four suppliers consumed 4 to 8 hours. Post-implementation, the same output is achievable in 30 to 60 minutes. This represents a time saving of 3.5 to 7 hours per project (approximately 85% reduction).

### Error Risk Reduction

- Eliminated: Manual item code transcription errors
- Eliminated: Items omitted from orders due to manual list compilation
- Eliminated: Incorrect supplier assignment for hardware items
- Eliminated: Manual calculation errors in PO totals
- Substantially reduced: Duplicate order risk through system order history

### Quality Improvement

POs generated by the Building App are consistent in format and presentation across all suppliers and projects. Order records maintained within the system provide a complete order history for each project, supporting effective order tracking and follow-up.

---

## Workflow 4: Tracking a Variation

### Overview

Variation management is a critical project management function that directly affects project profitability and client relationships. Pre-implementation variation tracking was fragmented and error-prone, with significant administrative overhead and audit trail deficiencies.

### Steps Before (Pre-Implementation)

1. Identify a variation event (instruction from client, change to architectural drawings, site condition, or other change trigger).
2. Locate the relevant hardware schedule and determine the impact of the variation on the schedule.
3. Manually calculate the cost impact of the variation, often requiring reference to multiple pricing documents.
4. Open the project's variation tracking spreadsheet (or create one if it did not yet exist for this project).
5. Enter the variation number, description, date, calculated value, and status into the spreadsheet.
6. Save the updated spreadsheet.
7. Prepare a variation notice document for the client (a separately formatted Word or PDF document).
8. Obtain approval from the General Manager or project manager before submission.
9. Send the variation notice to the client via email.
10. Follow up for client acceptance via email or phone.
11. Update the variation tracking spreadsheet with the client's response.
12. Manually update the project's total value by adding the approved variation amounts to the original contract sum.
13. Communicate the updated project value to the General Manager and accounting staff.
14. File all variation correspondence in the project email folder.
15. If the variation affected the hardware schedule, manually update the Excel schedule file and save a new version.
16. Update the BOQ to reflect the variation - repeating the BOQ preparation workflow.

**Total step count: 16 steps**

### Steps After (Post-Implementation)

1. Navigate to the Variations tab within the project in the Building App.
2. Select "Add Variation" and enter variation details (description, trigger, value) into the structured form.
3. Link the variation to the relevant schedule items if applicable.
4. Save the variation record. The system automatically updates the project's current total value and maintains the variation in the audit trail.
5. Generate a variation notice document from the system's report module.
6. Submit the variation notice to the client via email.
7. Update the variation status in the system when client acceptance is received.
8. All variation history is automatically captured in the variation audit trail.

**Total step count: 8 steps**

### Time Saved Estimate

Pre-implementation, each variation event consumed 1 to 3 hours of project manager time. Post-implementation, the structured variations module reduces this to 20 to 45 minutes per variation, a saving of 40 minutes to 2.25 hours per variation (50 to 85% reduction). On projects with 10 or more variations, this saving is highly significant.

### Error Risk Reduction

- Eliminated: Version conflicts between variation tracking spreadsheet and hardware schedule
- Eliminated: Manual calculation errors in variation valuation
- Eliminated: Omitted variations due to manual tracking failures
- Eliminated: Disconnection between variation records and project financial totals
- Substantially reduced: Dispute risk through comprehensive audit trail

### Quality Improvement

The integrated variation management system ensures that project financial totals always reflect approved variations in real time. The complete audit trail protects Cemac's commercial position in the event of disputes and demonstrates professionalism to clients and head contractors.

---

## Workflow 5: Preparing a Payment Claim

### Overview

Payment claim preparation is a financially critical workflow that directly affects cash flow. Pre-implementation, this process was time-consuming, error-prone, and frequently a source of under-claiming due to incomplete supply tracking data.

### Steps Before (Pre-Implementation)

1. Determine that a progress claim is due based on project milestones or delivery schedule.
2. Contact warehouse staff to obtain a verbal update on what has been delivered to the project.
3. Locate paper delivery dockets received from suppliers and manually consolidate delivery quantities.
4. Cross-reference delivery quantities against the hardware schedule to determine the value of goods delivered.
5. Manually calculate the value of delivered goods for each line item.
6. Sum the values to determine the total claimed amount for the current period.
7. Review previous payment claims (located in the project folder) to ensure no duplication of previously claimed items.
8. Manually calculate the cumulative claimed amount and verify it does not exceed the project contract sum.
9. Prepare the payment claim document using a Word or Excel template.
10. Enter all claim details manually into the template.
11. Calculate GST and enter into the document.
12. Obtain project manager and General Manager approval.
13. Send the claim to the client or head contractor via email.
14. File the claim in the project folder.
15. Follow up for payment advice and update accounts accordingly.

**Total step count: 15 steps**

### Steps After (Post-Implementation)

1. Navigate to the Supply module within the project in the Building App.
2. Review the supply report, which shows all deliveries recorded against the project with quantities, values, and dates.
3. Verify that all deliveries have been recorded by warehouse staff. Add any missing delivery records if required.
4. Navigate to the Reports module and generate the supply report in the payment claim format.
5. Review the generated report for accuracy.
6. Export the report and prepare the formal payment claim document.
7. Obtain approval and submit to client or head contractor.

**Total step count: 7 steps**

### Time Saved Estimate

Pre-implementation payment claim preparation consumed 3 to 6 hours per claim for a typical project, and up to 10 to 12 hours for complex projects. Post-implementation, the structured supply tracking and automated report generation reduce this to 30 to 60 minutes, a saving of 2.5 to 5 hours per claim (approximately 80 to 85% reduction).

### Error Risk Reduction

- Eliminated: Manual compilation of delivery dockets
- Eliminated: Manual calculation of delivery values from schedule references
- Eliminated: Risk of duplicate claiming through structured cumulative tracking
- Substantially reduced: Under-claiming due to missed or delayed delivery records

### Quality Improvement

Payment claims based on accurately recorded supply tracking data are more accurate, more defensible, and less likely to be disputed. The structured supply report provides clear, auditable supporting documentation for each claim.

---

## Workflow 6: Managing Multiple Projects

### Overview

Cross-project management is a critical executive and senior management function. The ability to maintain oversight of multiple concurrent projects is fundamental to Cemac's ability to operate effectively as a multi-project business. The pre-implementation environment created significant constraints on this capability.

### Steps Before (Pre-Implementation)

1. Identify the need for a cross-project financial or status overview (typically prompted by a client enquiry, a cash flow review, or a business performance discussion).
2. Open the shared network drive and navigate to the projects folder.
3. Identify all active project folders (projects that were currently in progress).
4. Open the first active project's Excel costing workbook.
5. Navigate to the relevant section of the workbook (total project value, variation total, etc.) and note or copy the relevant figures.
6. Close the workbook (or leave it open and minimise it).
7. Repeat steps 4 to 6 for each active project.
8. Open a separate summary spreadsheet (if one existed) or create a new one.
9. Manually enter or paste the extracted figures from each project into the summary.
10. Calculate aggregate totals manually.
11. Review the summary for completeness and accuracy.
12. Share the summary with relevant stakeholders via email or printed copy.
13. Note that by the time the summary was complete, some of the project data may have changed, making the summary partially out of date.

**Total step count: 13 steps (repeated for each project)**

### Steps After (Post-Implementation)

1. Log in to the Building App.
2. Navigate to the Admin Console.
3. Review the cross-project dashboard, which displays all active projects with real-time financial totals, variation totals, supply values, and status indicators.
4. Drill into any individual project for more detail if required.
5. Generate a cross-project summary report if a formal document is required.

**Total step count: 5 steps**

### Time Saved Estimate

Pre-implementation, a cross-project overview for a portfolio of 8 to 12 active projects consumed 2 to 4 hours of administrator or executive time. Post-implementation, the same information is available within 5 minutes of logging in to the Admin Console, a saving of 1.9 to 3.9 hours per review event. For a General Manager who previously needed this information weekly, the annual time saving is 100 to 200 hours.

### Error Risk Reduction

- Eliminated: Risk of using outdated project data in the cross-project summary
- Eliminated: Manual transcription errors when extracting data from individual project files
- Eliminated: Risk of missing active projects in the manual review process
- Eliminated: Version control issues with the summary spreadsheet

### Quality Improvement

Real-time, always-current cross-project visibility enables more agile and informed executive decision-making. The ability to drill into project detail within the same system eliminates the need for follow-up data requests. Consistent formatting of the Admin Console dashboard makes information consumption faster and more reliable.

---

## Summary of Efficiency Gains

| Workflow | Steps Before | Steps After | Step Reduction | Time Before | Time After | Time Saved |
|---|---|---|---|---|---|---|
| Project schedule creation | 23 | 11 | 52% | 12-18 hrs | 5-8 hrs | 55-60% |
| BOQ generation | 19 | 9 | 53% | 3-6 hrs | 0.25 hrs | 90-95% |
| Purchase order creation | 20 | 9 | 55% | 4-8 hrs | 0.5-1 hr | 85-90% |
| Variation tracking | 16 | 8 | 50% | 1-3 hrs | 0.33-0.75 hrs | 60-80% |
| Payment claim preparation | 15 | 7 | 53% | 3-6 hrs | 0.5-1 hr | 80-85% |
| Cross-project overview | 13 | 5 | 62% | 2-4 hrs | 0.1 hrs | 95-97% |
| **Total** | **106** | **49** | **54%** | **25-45 hrs** | **6.7-11.1 hrs** | **73-75%** |

The aggregate data demonstrates that the Building App has eliminated more than 50% of the process steps across the six major workflows analysed, and has reduced the total time investment in these workflows by approximately 73 to 75%. This represents a substantial and sustained improvement in operational efficiency that directly benefits Cemac's capacity to deliver projects, respond to client requirements, and manage its business effectively.
