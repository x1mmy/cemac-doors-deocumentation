# Proof of Concept Reports
## Cemac Doors and Hardware - Building App
### Wrappr Technologies Pty Ltd via AIT

---

## Document Purpose

This document presents the formal proof-of-concept (PoC) reports for the key technical risks identified during the initial planning phase of the Building App project. Each PoC was designed to validate or invalidate a specific technical hypothesis before committing development resources to a full implementation approach. Where a PoC validated an approach, it became the basis for production design. Where a PoC invalidated an approach, the findings drove a revised direction.

PoC work represents a critical phase of genuine R&D where technical outcomes were uncertain. The investment in PoC validation prevented significantly more costly rework later in the project lifecycle.

---

## PoC 1: Schedule Grid Performance

### Objective

To determine whether a web browser could render and interact with a schedule grid containing 500 or more door rows and 50 or more hardware item columns without unacceptable performance degradation, and to identify the specific rendering approach that would achieve this.

### Risk Being Validated

The core interface of the Building App - the schedule grid - was the highest-risk UI component in the project. Cemac's largest projects had in excess of 500 individual doors, each with up to 60 hardware items. A traditional HTML table of this size (30,000+ cells) would be known to cause browser performance issues. If this risk could not be resolved, the fundamental concept of a web-based grid interface would need to be abandoned in favour of a different architectural approach (such as a server-rendered paginated view, which carried its own usability risks). The outcome of this PoC would determine the fundamental direction of the application's primary interface.

### Technical Approach

Three distinct rendering approaches were prototyped and benchmarked:

**Approach A - Full DOM Rendering:** All rows and all columns rendered as a standard HTML table. No virtualisation or pagination.

**Approach B - Server-Side Pagination:** Data fetched and rendered one page at a time (50 rows per page), with navigation controls.

**Approach C - Virtual Scrolling:** Only the rows visible in the viewport (plus a small buffer) rendered in the DOM at any time. The scroll position tracked by JavaScript to dynamically render the appropriate rows as the user scrolled.

For each approach, a working prototype was built and tested against synthetic datasets representing:
- Small project: 100 doors, 30 hardware columns
- Medium project: 300 doors, 45 hardware columns
- Large project: 500 doors, 60 hardware columns

### Test Cases

| Test ID | Description | Dataset | Success Criterion |
|---------|-------------|---------|-------------------|
| POC1-TC01 | Initial page render time | All three dataset sizes | Under 2 seconds |
| POC1-TC02 | Scroll frame rate (scroll performance) | Large dataset | 30fps or above |
| POC1-TC03 | Cell edit response time | Medium dataset | Under 200ms perceived |
| POC1-TC04 | Column sort/filter response | Large dataset | Under 1 second |
| POC1-TC05 | Browser memory usage during scroll | Large dataset | Stable (no growth trend) |
| POC1-TC06 | User navigation via keyboard | All datasets | No perceptible lag |
| POC1-TC07 | Horizontal scroll synchronisation | Large dataset | Headers remain locked |
| POC1-TC08 | Insert row at arbitrary position | Medium dataset | Under 500ms |

### Results

**Approach A - Full DOM Rendering:**

| Test | Small | Medium | Large | Pass? |
|------|-------|--------|-------|-------|
| POC1-TC01 (render time) | 0.4s | 2.1s | 7.8s | Fail (large) |
| POC1-TC02 (scroll fps) | 58fps | 22fps | 8fps | Fail (med/large) |
| POC1-TC03 (edit response) | 80ms | 190ms | 420ms | Fail (large) |
| POC1-TC05 (memory) | 48MB | 210MB | 680MB | Fail (large) |

Full DOM rendering was unacceptable for medium and large datasets. The approach was invalidated.

**Approach B - Server-Side Pagination:**

| Test | All Sizes | Pass? |
|------|-----------|-------|
| POC1-TC01 (render time) | 0.3-0.6s per page | Pass |
| POC1-TC02 (scroll fps) | N/A (paginated) | N/A |
| POC1-TC03 (edit response) | 120ms | Pass |
| POC1-TC05 (memory) | 35-50MB stable | Pass |
| POC1-TC06 (keyboard nav) | Pass | Pass |

Usability sessions with Cemac estimators revealed a critical flaw: the paginated experience was perceived as disjointed and unnatural compared to the continuous-scroll expectation of a large schedule. Estimators could not visually assess schedule completeness without scrolling through all pages. While performance metrics passed, the user experience outcome caused this approach to be rejected.

**Approach C - Virtual Scrolling:**

| Test | Small | Medium | Large | Pass? |
|------|-------|--------|-------|-------|
| POC1-TC01 (render time) | 0.3s | 0.35s | 0.38s | Pass |
| POC1-TC02 (scroll fps) | 60fps | 58fps | 34fps | Pass |
| POC1-TC03 (edit response) | 85ms | 90ms | 95ms | Pass |
| POC1-TC05 (memory) | 42MB | 44MB | 47MB | Pass |
| POC1-TC06 (keyboard nav) | Pass | Pass | Pass | Pass |
| POC1-TC07 (header sync) | Pass* | Pass* | Pass* | Pass* |
| POC1-TC08 (insert row) | 180ms | 190ms | 210ms | Pass |

*Header synchronisation required a custom JavaScript implementation to correctly synchronise horizontal scroll position between the frozen header row and the data rows. This was a non-trivial implementation challenge but was resolved within the PoC.

### Conclusion

Virtual scrolling (Approach C) was the only approach that satisfied both performance and usability requirements for the Building App's schedule grid. The PoC validated that a web browser could render and interact with a 500+ door, 60-column schedule grid at acceptable performance levels when virtual scrolling was employed.

### Impact on Final Design

The virtual scrolling approach was adopted as the foundation for the production schedule grid implementation. The custom horizontal scroll synchronisation logic developed during this PoC was refined and incorporated into the production codebase. The PoC also established the performance benchmarks that became the formal non-functional requirements for the schedule grid: initial render under 500ms, scroll at 30fps or above, cell edit response under 200ms.

---

## PoC 2: Excel Import Processing

### Objective

To determine whether the server could reliably parse and validate Cemac's existing Excel template files - covering the door import, hardware import, and full schedule import templates - and import the extracted data correctly into the application database.

### Risk Being Validated

Cemac's existing workflow was built entirely on Excel. The ability to import from Excel was critical to adoption of the Building App - if estimators had to re-enter all existing schedule data manually, the transition cost would be prohibitive and adoption resistance would be significant. The technical risk was that Cemac's Excel files, while based on standard templates, had accumulated a wide variety of formatting quirks, structural variations, and non-standard content due to years of individual estimator customisation. A parsing approach that could not handle this real-world variation would result in frequent import failures and undermine confidence in the system.

### Technical Approach

The PoC collected 45 real Excel files from Cemac's project archives (15 files per template type: door import, hardware import, and full schedule import), spanning different project sizes, estimators, and periods. Three Excel parsing libraries were evaluated (see EXP-007, EXP-008, EXP-009 in the Technical Experiments Register). The selected library was combined with a pre-processing normalisation layer and a column-identification-by-header strategy to maximise robustness.

The PoC built a complete prototype import pipeline including:
- File upload and format validation
- Pre-processing normalisation
- Column identification by header label (not position)
- Row-level data extraction
- Validation of required fields, data types, and value ranges
- A structured validation report showing any issues found
- Conditional import (only import if all rows pass validation, or allow partial import with user confirmation)

### Test Cases

| Test ID | Description | Success Criterion |
|---------|-------------|-------------------|
| POC2-TC01 | Parse standard template (no modifications) | 100% data extraction accuracy |
| POC2-TC02 | Parse template with reordered columns | Correct column identification regardless of position |
| POC2-TC03 | Parse template with additional estimator columns | Unknown columns ignored gracefully |
| POC2-TC04 | Parse template with blank separator rows | Blank rows skipped without terminating parse |
| POC2-TC05 | Parse template with merged cells in header | Merged cells correctly detected |
| POC2-TC06 | Parse template with formula cells | Formula results extracted (not formula text) |
| POC2-TC07 | Parse template with inconsistent date formats | All date format variants correctly parsed |
| POC2-TC08 | Parse template with missing required fields | Clear validation error surfaced per row |
| POC2-TC09 | Parse template with invalid data types | Type validation error surfaced per field |
| POC2-TC10 | Full schedule import - 300 doors | Import completes in under 10 seconds |
| POC2-TC11 | Full schedule import - data integrity | All imported records match source file values |
| POC2-TC12 | Duplicate detection | Existing records not overwritten without user confirmation |

### Results

Initial testing without the normalisation pre-processor revealed the following failure rates against the 45 test files:
- POC2-TC02 (reordered columns): Failed for 8 of 15 door import files where estimators had reorganised column order
- POC2-TC03 (additional columns): Caused errors in 6 of 15 hardware import files where estimators had added notes columns
- POC2-TC04 (blank rows): Caused parse termination in 11 of 15 schedule import files
- POC2-TC07 (date formats): Failed for 5 files containing text-formatted date strings

After implementing the normalisation pre-processor and header-label column identification strategy:

| Test | Result | Files Passing |
|------|--------|---------------|
| POC2-TC01 | Pass | 45/45 |
| POC2-TC02 | Pass | 45/45 (column reordering handled) |
| POC2-TC03 | Pass | 45/45 (unknown columns ignored) |
| POC2-TC04 | Pass | 45/45 (blank rows skipped) |
| POC2-TC05 | Pass | 42/45 (3 files with deeply nested merges required additional handling) |
| POC2-TC06 | Pass | 45/45 |
| POC2-TC07 | Pass | 45/45 |
| POC2-TC08 | Pass | Validation errors generated correctly in all cases |
| POC2-TC09 | Pass | Type validation errors generated correctly |
| POC2-TC10 | Pass | 300-door full schedule import: 6.2 seconds |
| POC2-TC11 | Pass | 100% data integrity verified against source |
| POC2-TC12 | Pass | Duplicate detection working correctly |

The 3 files with deeply nested merge structures (POC2-TC05) required an additional 4 hours of parser refinement but were resolved.

### Conclusion

The Excel import PoC validated that reliable, robust parsing of Cemac's real-world Excel files was achievable. The critical finding was that a header-label-based column identification strategy combined with a normalisation pre-processor was necessary - the library alone was insufficient. The PoC also established that a structured validation report was essential to user confidence in the import process.

### Impact on Final Design

The import pipeline designed during this PoC became the direct basis for the production implementation. The validation report feature - which shows import issues line-by-line before committing the import - was added to the product specification as a result of PoC findings. Import performance was confirmed to meet the 10-second NFR threshold for the largest expected files.

---

## PoC 3: Dynamic Report Generation

### Objective

To determine whether the Building App's report generation engine could produce all 14+ report variants from a large dataset within an acceptable time limit, with correct formatting and accurate calculations.

### Risk Being Validated

The reporting module was one of the primary value propositions of the Building App - generating BOQ and DXD reports in the correct format, with accurate pricing, was central to Cemac's operational requirements. The technical risk was twofold: first, that report generation from a large dataset (500+ doors) might be too slow for interactive use; and second, that the calculation logic across all 14 variants might contain errors that would only surface through rigorous testing with real data. An incorrect BOQ report sent to a client would have serious consequences for Cemac.

The 14 variants were:
1. BOQ Cost
2. BOQ Sell
3. BOQ Unpriced
4. DXD Cost
5. DXD Sell
6. DXD Unpriced
7. Variation BOQ Cost
8. Variation BOQ Sell
9. Variation BOQ Unpriced
10. Variation DXD Cost
11. Variation DXD Sell
12. Variation DXD Unpriced
13. Combined BOQ (standard + variations) Cost
14. Combined DXD (standard + variations) Cost

### Technical Approach

Two report generation approaches were compared in full PoC implementations (see RDA-015 and RDA-016):

**Approach A - Template Engine:** Each report variant defined as a document template with data-binding placeholders.

**Approach B - Dynamic Programmatic Generation:** Each report variant constructed programmatically via a report builder class with shared rendering logic and variant-specific configuration.

Both approaches were tested against a dataset representing a full Cemac project: 450 doors, 52 distinct hardware items across the schedule, and 18 recorded variations affecting 43 doors.

Report correctness was validated by:
- Cross-checking BOQ aggregation totals against manually calculated reference values
- Cross-checking DXD line items against the source schedule data
- Comparing variation-only reports against manually extracted variation records
- Calculating grand totals independently and comparing to generated report totals

### Test Cases

| Test ID | Description | Success Criterion |
|---------|-------------|-------------------|
| POC3-TC01 | BOQ Cost generation - 450 doors | Under 5 seconds |
| POC3-TC02 | DXD Cost generation - 450 doors | Under 5 seconds |
| POC3-TC03 | All 14 variants generated sequentially | Under 70 seconds total |
| POC3-TC04 | BOQ aggregation accuracy | Zero calculation errors vs reference |
| POC3-TC05 | DXD line item accuracy | 100% match against source data |
| POC3-TC06 | Variation-only report accuracy | Only variation records included |
| POC3-TC07 | Combined report accuracy | Standard and variation records correctly merged |
| POC3-TC08 | Price variant accuracy | Cost/Sell/Unpriced use correct price fields |
| POC3-TC09 | Page layout correctness | Headers/footers/page numbers correct |
| POC3-TC10 | Large table page breaks | No row split across pages |

### Results

**Approach A - Template Engine:**

| Test | Result |
|------|--------|
| POC3-TC01 | 10.2 seconds - FAIL |
| POC3-TC02 | 11.8 seconds - FAIL |
| POC3-TC03 | 168 seconds - FAIL |
| POC3-TC04 | Pass (accuracy correct) |
| POC3-TC05 | Pass |
| POC3-TC09 | Pass |
| POC3-TC10 | Occasional failures for very long door sections |

Approach A failed on all performance tests. The template binding engine was the bottleneck.

**Approach B - Dynamic Programmatic Generation:**

| Test | Result |
|------|--------|
| POC3-TC01 | 2.9 seconds - PASS |
| POC3-TC02 | 3.4 seconds - PASS |
| POC3-TC03 | 46 seconds total - PASS |
| POC3-TC04 | PASS - zero calculation errors across all 14 variants |
| POC3-TC05 | PASS - 100% match |
| POC3-TC06 | PASS - variation records correctly isolated |
| POC3-TC07 | PASS - combined report correctly merged |
| POC3-TC08 | PASS - all three price variants correct |
| POC3-TC09 | PASS |
| POC3-TC10 | PASS - page breaks handled correctly |

Three minor calculation errors were discovered during POC3-TC04 testing and corrected before the PoC was concluded. These were edge cases involving hardware items with zero quantity on a door (which should be omitted from BOQ but present in DXD) and items with no sell price assigned (which should default to cost price with a warning). These edge cases were added to the formal test cases.

### Conclusion

Dynamic programmatic report generation was validated as meeting all performance and accuracy requirements. The template engine approach was definitively rejected based on performance. The PoC also produced three important edge case discoveries that were incorporated into the production specification.

### Impact on Final Design

The dynamic report builder architecture was adopted for production. The shared rendering module pattern, developed during this PoC to avoid code duplication across 14 variants, became a design principle applied across the codebase. The three edge cases discovered were added to the functional test plan.

---

## PoC 4: Role-Based Access Control

### Objective

To determine whether a permission model could be designed that accurately reflected the real Cemac organisational hierarchy and operational access requirements, and that could be implemented cleanly within the chosen technical framework.

### Risk Being Validated

Incorrect access control in a business application has serious consequences: under-restriction allows users to perform actions they should not (modifying other teams' projects, changing prices, deleting records), while over-restriction prevents users from performing their legitimate work. The risk was that Cemac's actual access requirements might be more nuanced than a simple three-role model could express, requiring either a complex custom permission system (adding significant development cost and complexity) or a simplified model that didn't fully match operational needs (adding user frustration and workarounds).

A secondary risk was that the permission system might not correctly handle the project-level assignment requirement - that a user should only see projects they have been explicitly assigned to, regardless of their overall system role.

### Technical Approach

The PoC implemented three candidate permission models:

**Model A - Flat RBAC:** Three static roles (Admin, Project Manager, Estimator) with a fixed permission set per role. No project-level filtering.

**Model B - Flat RBAC with Project Assignment:** Same three roles but with an additional project assignment table linking users to specific projects they can access.

**Model C - Hierarchical Permission Model:** A granular permission model with named permissions (e.g., "schedule.edit", "purchaseorder.create") assigned to roles, allowing fine-grained control and easy future extension.

All three models were implemented in a test environment and validated against:
- All 78 functional requirements that had a permission dimension
- Scenarios derived from stakeholder interviews about access expectations
- Edge cases including: admin accessing a project not assigned to them, estimator attempting to approve a variation, project manager attempting to delete a user

### Test Cases

| Test ID | Scenario | Expected Behaviour |
|---------|----------|--------------------|
| POC4-TC01 | Estimator reads their assigned project schedule | Permitted |
| POC4-TC02 | Estimator attempts to read a project not assigned to them | Denied |
| POC4-TC03 | Estimator edits a door on their assigned project | Permitted |
| POC4-TC04 | Estimator attempts to delete a project | Denied |
| POC4-TC05 | Estimator attempts to add a user | Denied |
| POC4-TC06 | Project Manager reads supply status | Permitted |
| POC4-TC07 | Project Manager records a delivery | Permitted |
| POC4-TC08 | Project Manager attempts to change sell prices globally | Denied |
| POC4-TC09 | Admin accesses any project (including unassigned) | Permitted |
| POC4-TC10 | Admin adds a new user | Permitted |
| POC4-TC11 | Admin deactivates a user | Permitted |
| POC4-TC12 | Project Manager creates a variation | Permitted |
| POC4-TC13 | Estimator attempts to approve a variation | Denied |
| POC4-TC14 | Admin views global dashboard with all projects | Permitted |

### Results

**Model A - Flat RBAC (no project assignment):**

Passed permission-level tests (TC01, TC03, TC04, TC05, TC07, TC08, TC09, TC10, TC11, TC12, TC13, TC14) but failed project isolation tests (TC02 - estimators could access all projects regardless of assignment). Unsuitable.

**Model B - Flat RBAC with Project Assignment:**

Passed all 14 test cases. Simple to understand and administer. All permission decisions expressible as a combination of role check and project membership check.

**Model C - Hierarchical Permission Model:**

Also passed all 14 test cases, but the additional complexity of named permissions added approximately 30 hours of estimated additional development time without providing any additional capability needed for Cemac's current requirements. The architecture was noted as more extensible for future requirements.

### Conclusion

Model B (Flat RBAC with Project Assignment) was validated as the correct approach for the Building App's current requirements. It accurately modelled Cemac's organisational access requirements, passed all test cases, and was significantly simpler to implement and maintain than Model C.

### Impact on Final Design

Model B was adopted as the production permission model. The permission matrix produced during this PoC (mapping every system function to permitted roles) was used directly as the design specification for all permission-checking code throughout the application. The hierarchical Model C architecture was documented as the recommended direction for a future extension if Cemac's requirements grew in complexity.

---

## PoC 5: Bulk Operation Data Integrity

### Objective

To determine whether bulk edit operations affecting hundreds of door and hardware records could be executed atomically - guaranteeing that either all records in a bulk operation were updated or none were, with no possibility of a partial update leaving the database in an inconsistent state.

### Risk Being Validated

Bulk operations are a high-risk area in any application because they affect many records in a single action. If a bulk operation fails partway through - due to a server error, network interruption, database constraint violation, or unexpected data condition - the result could be a partially updated schedule where some doors had the new value and others still had the old value. In a door schedule context, this could mean some doors had an incorrect hardware specification without any indication of which doors had been affected. This would undermine user trust and potentially result in incorrect purchase orders or reports being generated.

### Technical Approach

Three bulk operation strategies were prototyped:

**Strategy A - Row-by-Row with Rollback:** Each record updated individually with a manual rollback array to reverse completed updates if a later record failed.

**Strategy B - Database Transaction (full batch):** All updates wrapped in a single database transaction. On any error, the entire transaction rolled back automatically.

**Strategy C - Optimistic Batch with Post-Validation:** All updates applied, then a post-update validation query checked for inconsistencies. If validation failed, a compensating update was applied.

Each strategy was tested for:
- Correctness under normal completion
- Correctness under simulated mid-operation server error
- Correctness under simulated database constraint violation (e.g., hardware item deleted during bulk operation)
- Performance for 50, 200, and 500 record selections

Simulated failures were induced by injecting deliberate errors at the 50% completion point of each operation.

### Test Cases

| Test ID | Description | Success Criterion |
|---------|-------------|-------------------|
| POC5-TC01 | Bulk edit 500 doors - normal completion | All 500 records updated correctly |
| POC5-TC02 | Bulk edit 500 doors - server error at 50% | No records updated (full rollback) |
| POC5-TC03 | Bulk edit with constraint violation at record 200 of 500 | No records updated (full rollback) |
| POC5-TC04 | Bulk delete 200 doors - normal completion | All 200 records deleted |
| POC5-TC05 | Bulk delete - server error at 50% | No records deleted |
| POC5-TC06 | Bulk price update 300 hardware records | All 300 records updated with correct new price |
| POC5-TC07 | Performance: 50 records | Under 1 second |
| POC5-TC08 | Performance: 200 records | Under 2 seconds |
| POC5-TC09 | Performance: 500 records | Under 5 seconds |

### Results

**Strategy A - Row-by-Row with Rollback:**

| Test | Result |
|------|--------|
| POC5-TC01 | Pass |
| POC5-TC02 | FAIL - Manual rollback failed under race condition; 23 records remained updated |
| POC5-TC03 | FAIL - 198 records updated, 2 remained at old value |
| POC5-TC07 | Pass (0.8s) |
| POC5-TC08 | Pass (3.2s) |
| POC5-TC09 | FAIL (48s - unacceptable) |

Strategy A failed integrity tests and was too slow. Rejected.

**Strategy B - Database Transaction (full batch):**

| Test | Result |
|------|--------|
| POC5-TC01 | Pass |
| POC5-TC02 | PASS - Transaction rolled back fully; 0 records updated |
| POC5-TC03 | PASS - Transaction rolled back fully; 0 records updated |
| POC5-TC04 | Pass |
| POC5-TC05 | PASS - Full rollback |
| POC5-TC06 | Pass |
| POC5-TC07 | Pass (0.3s) |
| POC5-TC08 | Pass (1.1s) |
| POC5-TC09 | Pass (2.8s) |

Strategy B passed all tests.

**Strategy C - Optimistic Batch with Post-Validation:**

Strategy C was abandoned mid-PoC after Strategy B demonstrated clear superiority. Compensating updates added complexity and still carried the risk of a partial window where the data was in an inconsistent state between the initial write and the compensating write.

### Conclusion

Database transaction-based bulk operations (Strategy B) were validated as the only approach that provided guaranteed atomicity under all failure conditions. The database's native transaction mechanism provided the integrity guarantee more reliably than any application-level approach. Performance was also superior.

### Impact on Final Design

All bulk operations in the Building App use database transactions. The principle of "all-or-nothing" bulk operations was enshrined as an architectural standard. The user interface was also updated (as a result of PoC findings) to clearly communicate the atomic nature of bulk operations - showing a confirmation dialog that explains that the operation will affect all selected records atomically, and a progress indicator that shows completion status after the operation.

---

## PoC 6: Variation Audit Trail

### Objective

To determine whether the system could capture and display a complete, immutable history of all changes made to a door schedule, in a format that could support variation cost calculation, dispute resolution, and formal revision log documentation.

### Risk Being Validated

Variation tracking is legally and commercially significant in the Australian construction context. Variations are formal changes to contracted scope that carry cost implications and require documented approval. If the Building App's variation tracking could be circumvented, was incomplete, or could be altered after the fact, it would be unreliable for dispute resolution purposes and could expose Cemac to legal risk. The technical risk was that achieving a truly complete and immutable audit trail - where every change to the schedule was recorded with sufficient context - was architecturally challenging and might require complex implementation that was difficult to validate.

A secondary risk was that the variation detection logic - identifying which records had changed between two schedule states - might produce incorrect results for complex cases such as records that were added, then modified, then deleted within a single variation period.

### Technical Approach

The PoC implemented the hybrid audit trail architecture identified as the best candidate in RDA-026:

- An audit log table in the database received a record for every insert, update, or delete operation on schedule-related tables
- Each audit record captured: the table affected, the record identifier, the before-image (serialised), the after-image (serialised), the user ID, the timestamp, the session context, and a business action description
- A variation detection query compared the audit records for a specified date range against the current schedule state to identify which records had changed within that period
- A revision log view aggregated audit records by session and business action to produce a human-readable change history

Immutability was enforced by:
- The audit table having no update or delete permissions granted to the application database user (inserts only)
- All data modification operations going through the application's data access layer, which enforced audit record creation before committing the data change

### Test Cases

| Test ID | Description | Success Criterion |
|---------|-------------|-------------------|
| POC6-TC01 | Add a door - verify audit record created | Audit record present with before/after |
| POC6-TC02 | Edit hardware on a door - verify audit record | Audit record captures changed fields |
| POC6-TC03 | Delete a door - verify audit record | Audit record captures deleted record |
| POC6-TC04 | Attempt to update audit table directly | Database rejects with permission error |
| POC6-TC05 | Variation detection: 10 changes in period | All 10 changes correctly identified |
| POC6-TC06 | Variation detection: record added then deleted in same period | Net result (deletion) correctly identified |
| POC6-TC07 | Variation detection: record added, modified, modified again | All intermediate states captured |
| POC6-TC08 | Variation cost calculation | Correct cost calculated from audit before/after prices |
| POC6-TC09 | Revision log readability | Business users could follow the change history |
| POC6-TC10 | Concurrent edits from two users - both recorded | Both audit records present, correctly attributed |

### Results

| Test | Result | Notes |
|------|--------|-------|
| POC6-TC01 | Pass | Audit record created with full before/after |
| POC6-TC02 | Pass | Changed fields correctly captured |
| POC6-TC03 | Pass | Deleted record's last state captured as before-image |
| POC6-TC04 | Pass | Application DB user lacks UPDATE/DELETE on audit table |
| POC6-TC05 | Pass | All 10 changes identified correctly |
| POC6-TC06 | Pass | Net deletion correctly identified from audit chain |
| POC6-TC07 | Pass | Full change chain preserved |
| POC6-TC08 | Pass | Variation cost correctly calculated from price differentials |
| POC6-TC09 | Partial | Initial revision log display required refinement for readability |
| POC6-TC10 | Pass | Concurrent writes both correctly captured |

POC6-TC09 (revision log readability) was initially only partially satisfactory. The raw audit records were technically complete but not easily readable by non-technical users. An additional 8 hours of PoC work was invested in designing a business-language transformation layer that converted raw audit records into human-readable descriptions ("Door D-42 - Lock cylinder changed from Lockwood 001 to Lockwood 003 by Jane Smith").

### Conclusion

The hybrid audit trail architecture was validated as providing a complete, immutable, and queryable record of all schedule changes. The variation detection query logic was validated against all edge cases including complex change chains. The revision log readability issue was resolved within the PoC and the business-language transformation approach was incorporated into the production design.

### Impact on Final Design

The audit trail architecture and audit record schema designed during this PoC became the production implementation. The business-language transformation layer was implemented as a dedicated module in the application. The audit table permissions model (insert-only for the application DB user) was enforced in all deployment environments. The variation cost calculation logic validated in this PoC was implemented in the Variations module.

---

## Summary of PoC Outcomes

| PoC | Risk Area | Outcome | Primary Impact |
|-----|-----------|---------|----------------|
| PoC 1 | Schedule Grid Performance | Validated - virtual scrolling approach | Adopted as production grid architecture |
| PoC 2 | Excel Import Processing | Validated with enhancements | Pre-processing normalisation layer and validation report added to design |
| PoC 3 | Dynamic Report Generation | Validated - programmatic approach | Adopted as production report engine; 3 edge cases added to spec |
| PoC 4 | Role-Based Access Control | Validated - Model B selected | Permission matrix adopted as design specification |
| PoC 5 | Bulk Operation Data Integrity | Validated - database transactions | All bulk operations use transactions; UI updated for clarity |
| PoC 6 | Variation Audit Trail | Validated - hybrid audit approach | Audit architecture and business-language layer adopted for production |

**Total PoC Investment: approximately 124 hours**

All six PoCs resulted in validated approaches being adopted for production. The PoC process prevented the adoption of at least five approaches (full DOM rendering, server-side pagination, template engine reports, row-by-row bulk operations, optimistic batch operations) that would have required significant rework if adopted and later found to be inadequate.

---

*These proof-of-concept reports represent genuine technical validation work conducted under conditions of uncertainty. Outcomes were not known at the time each PoC commenced.*
