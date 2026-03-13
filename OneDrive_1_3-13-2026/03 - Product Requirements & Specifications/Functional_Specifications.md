# Functional Specifications
## Building App - Cemac Doors and Hardware
### Detailed Functional Specification for All Modules

---

## Table of Contents

1. [Document Purpose and Scope](#1-document-purpose-and-scope)
2. [Specification Format](#2-specification-format)
3. [User Authentication and Session Management](#3-user-authentication-and-session-management)
4. [Project CRUD Operations](#4-project-crud-operations)
5. [Door Scheduling Functions](#5-door-scheduling-functions)
6. [Hardware Scheduling Functions](#6-hardware-scheduling-functions)
7. [Full Schedule Import](#7-full-schedule-import)
8. [Purchase Order Generation](#8-purchase-order-generation)
9. [Supply Tracking](#9-supply-tracking)
10. [Report Generation](#10-report-generation)
11. [Variation Recording and Tracking](#11-variation-recording-and-tracking)
12. [Master Keying Schedule Management](#12-master-keying-schedule-management)
13. [User Management and Role Assignment](#13-user-management-and-role-assignment)
14. [Inventory and Product Management](#14-inventory-and-product-management)
15. [Supplier Management](#15-supplier-management)
16. [Architect and Client Management](#16-architect-and-client-management)
17. [Revision Log Functions](#17-revision-log-functions)
18. [Notification Functions](#18-notification-functions)
19. [Support Ticket Functions](#19-support-ticket-functions)
20. [Trash and Soft Delete Functions](#20-trash-and-soft-delete-functions)
21. [General Notes Functions](#21-general-notes-functions)
22. [Excel Import and Export Functions](#22-excel-import-and-export-functions)
23. [System Administration Functions](#23-system-administration-functions)
24. [Error Code Reference](#24-error-code-reference)

---

## 1. Document Purpose and Scope

This Functional Specifications document provides a comprehensive and detailed description of every functional capability of the Building App. For each function, this document specifies the function name, a full description of its purpose and behaviour, the inputs it accepts, the processing logic it performs, the outputs it produces, the error handling mechanisms it employs, and the user permission level required to execute the function.

This document is intended for use by:
- Software developers implementing the functions described herein
- Quality assurance engineers developing test cases and test plans
- Business analysts verifying that the implementation meets the stated requirements
- Project managers planning development work and assessing scope
- Cemac Doors and Hardware management reviewing the capabilities of the delivered system

This document should be read in conjunction with the Product Requirements Document, the Non-Functional Requirements Document, and the Use Case Specifications.

---

## 2. Specification Format

Each functional specification is presented in the following standard format:

| Field | Description |
|---|---|
| Function ID | A unique identifier for the function (e.g., AUTH-001) |
| Function Name | A short, descriptive name for the function |
| Description | A detailed explanation of what the function does and why it exists |
| Inputs | All data inputs required by the function, including data types and validation rules |
| Processing Logic | The step-by-step business logic the function executes |
| Outputs | All data and UI outputs produced by the function |
| Error Handling | How the function responds to invalid inputs, system errors, and edge cases |
| Permissions Required | The minimum user role required to execute the function |

---

## 3. User Authentication and Session Management

### FS-AUTH-001: User Login

**Function ID**: AUTH-001
**Function Name**: User Login
**Description**: Authenticates a registered user against the stored credential database and establishes an authenticated session. This is the gateway function through which all users must pass before accessing any protected area of the application.

**Inputs**:
- Email Address (string, required, must match valid email format pattern)
- Password (string, required, minimum 8 characters, not echoed to screen)
- Remember Me flag (boolean, optional, defaults to false)

**Processing Logic**:
1. Receive the submitted email and password from the login form.
2. Normalise the email address to lowercase.
3. Query the Users table for a record matching the normalised email address.
4. If no matching record is found, increment a failed attempt counter (stored by IP address or session) and return a generic authentication failure message. Do not reveal whether the email was or was not found.
5. If a matching record is found but the account status is Inactive, return a message indicating the account is inactive and directing the user to contact the administrator.
6. If a matching record is found and the account is Active, retrieve the stored password hash.
7. Apply the same hashing algorithm (bcrypt with minimum cost factor of 12) to the submitted password.
8. Compare the computed hash to the stored hash using a constant-time comparison to prevent timing attacks.
9. If the hashes do not match, increment the failed attempt counter and return a generic authentication failure message. If the failed attempt count exceeds the configured threshold (default: 5), lock the account for the configured lockout period (default: 15 minutes) and send a security notification email to the account holder.
10. If the hashes match, reset the failed attempt counter for this user.
11. Create a new session record in the Sessions table, storing: user ID, session token (cryptographically random, minimum 128 bits), creation timestamp, expiry timestamp, IP address, and user agent string.
12. Set the session token in a secure, HttpOnly, SameSite=Strict cookie.
13. If the Remember Me flag is true, extend the session expiry to 30 days; otherwise, set the expiry to the configured idle timeout duration (default: 8 hours).
14. Record the login event in the audit log, including timestamp, user ID, IP address, and outcome (success).
15. Redirect the user to the Dashboard.

**Outputs**:
- On success: Session cookie, HTTP 302 redirect to Dashboard.
- On failure: Error message displayed on login form (generic, does not reveal reason for failure).
- On account lockout: Error message indicating the account is locked and the user should try again later or contact an administrator.

**Error Handling**:
- Invalid email format: Display validation error before form submission.
- Database connection failure: Display system error message and log the error to the server error log.
- Session creation failure: Display system error and log.
- All errors that prevent login are logged server-side with full details for administrative review.

**Permissions Required**: None (public function, accessible without authentication).

---

### FS-AUTH-002: User Logout

**Function ID**: AUTH-002
**Function Name**: User Logout
**Description**: Terminates the user's authenticated session, invalidates the session token, and clears the session cookie. This function ensures that no further requests can be authenticated with the terminated session token.

**Inputs**:
- Current session token (from cookie, automatically submitted with the logout request)

**Processing Logic**:
1. Receive the logout request from an authenticated user.
2. Retrieve the session token from the cookie.
3. Locate the corresponding session record in the Sessions table.
4. Mark the session record as terminated (set terminated_at timestamp to current time).
5. Remove the session token from the database active sessions index.
6. Clear the session cookie from the client browser by setting its expiry to a date in the past.
7. Record the logout event in the audit log.
8. Redirect the user to the login page.

**Outputs**:
- Session cookie cleared.
- HTTP 302 redirect to login page.

**Error Handling**:
- If the session token is not found (already expired or invalid): Still clear the cookie and redirect to login - do not expose error to user.
- Database errors: Log server-side; still redirect to login page.

**Permissions Required**: Any authenticated user.

---

### FS-AUTH-003: Password Reset Request

**Function ID**: AUTH-003
**Function Name**: Password Reset Request
**Description**: Initiates the password reset process by generating a secure, time-limited reset token and sending it to the user's registered email address.

**Inputs**:
- Email address (string, required)

**Processing Logic**:
1. Receive the submitted email address from the "Forgot Password" form.
2. Normalise the email address to lowercase.
3. Query the Users table for a matching email address.
4. Regardless of whether a matching record is found, display the same confirmation message to the user: "If an account exists for this email address, a password reset link has been sent." This prevents email enumeration attacks.
5. If a matching active user record is found:
   a. Generate a cryptographically secure reset token (minimum 256 bits of entropy).
   b. Store the token hash, the user ID, and the expiry timestamp (token valid for 60 minutes) in the PasswordResetTokens table.
   c. Invalidate any existing unused reset tokens for this user.
   d. Send an email to the user's registered address containing the reset link (application URL plus the token).
   e. Record the reset request event in the audit log.
6. Do not perform any action if no matching record is found (but still display the same message).

**Outputs**:
- UI confirmation message (same regardless of outcome).
- Email sent to user if a matching account was found.

**Error Handling**:
- Email sending failure: Log the error server-side; display a message asking the user to try again or contact the administrator.
- Database errors: Log server-side; display a generic system error.

**Permissions Required**: None (public function).

---

### FS-AUTH-004: Password Reset Execution

**Function ID**: AUTH-004
**Function Name**: Password Reset Execution
**Description**: Validates a password reset token and, if valid, allows the user to set a new password for their account.

**Inputs**:
- Reset token (string, from URL parameter)
- New password (string, required, minimum 8 characters, must meet complexity requirements)
- Confirm new password (string, required, must match new password)

**Processing Logic**:
1. Receive the reset token from the URL.
2. Hash the token and query the PasswordResetTokens table for a matching hash.
3. Verify that the token has not expired (expiry timestamp is in the future).
4. Verify that the token has not already been used.
5. If the token is invalid, expired, or already used: display an error message and offer a link to request a new reset.
6. If the token is valid:
   a. Display the password reset form to the user.
   b. Upon form submission, validate the new password:
      - Minimum 8 characters.
      - At least one uppercase letter.
      - At least one lowercase letter.
      - At least one number.
      - At least one special character.
      - Must not be the same as the previous password.
   c. If validation fails, display specific error messages.
   d. If validation passes, hash the new password using bcrypt.
   e. Update the user's password hash in the Users table.
   f. Mark the reset token as used in the PasswordResetTokens table.
   g. Invalidate all existing sessions for this user (force logout from all devices).
   h. Send a security notification email to the user confirming the password change.
   i. Record the password change in the audit log.
   j. Redirect the user to the login page with a success message.

**Outputs**:
- On valid token: Password reset form displayed.
- On successful reset: Redirect to login page with success message.
- On invalid token: Error message with link to request new reset.

**Error Handling**:
- Password mismatch: Validation error displayed.
- Password complexity failure: Specific error message indicating which requirements are not met.
- Token lookup failure: Display invalid token message.

**Permissions Required**: None (public function, accessed via email link).

---

### FS-AUTH-005: Session Validation

**Function ID**: AUTH-005
**Function Name**: Session Validation
**Description**: Validates the session token on every protected page request to ensure the requesting user has a valid, non-expired session. This function runs transparently on every page load.

**Inputs**:
- Session token (from cookie, automatically submitted with every HTTP request)

**Processing Logic**:
1. On every request to a protected page, retrieve the session token from the cookie.
2. If no session cookie is present, redirect to the login page.
3. Query the Sessions table for a record matching the token hash.
4. If no matching session record is found, clear the cookie and redirect to login.
5. Check that the session has not been terminated (terminated_at is null).
6. Check that the session has not expired (expiry_at is in the future).
7. If the session is terminated or expired, clear the cookie and redirect to login with an "your session has expired" message.
8. If the session is valid, update the last_activity_at timestamp on the session record.
9. Load the associated user record and attach it to the request context.
10. Proceed with serving the requested page.

**Outputs**:
- On valid session: Request proceeds normally.
- On invalid/expired session: Redirect to login.

**Error Handling**:
- Database errors during session lookup: Log server-side; redirect to login page.

**Permissions Required**: N/A (this function itself requires no role; it establishes the context for role checks on downstream functions).

---

### FS-AUTH-006: Change Password (Authenticated)

**Function ID**: AUTH-006
**Function Name**: Change Password (Authenticated User)
**Description**: Allows an authenticated user to change their own password from within the application.

**Inputs**:
- Current password (string, required)
- New password (string, required, must meet complexity requirements)
- Confirm new password (string, required, must match new password)

**Processing Logic**:
1. Retrieve the current user's record.
2. Verify the current password using bcrypt comparison.
3. If the current password is incorrect, return an error.
4. Validate the new password against complexity requirements.
5. Verify new password and confirmation match.
6. Hash the new password.
7. Update the user's password hash in the database.
8. Optionally invalidate all other active sessions (keeping current session active).
9. Send a security notification email.
10. Record in the audit log.
11. Display a success message.

**Outputs**:
- Success message on the User Profile page.
- Security notification email.

**Error Handling**:
- Incorrect current password: "Current password is incorrect" error.
- Complexity failure: Specific error indicating which requirements are not met.
- Password mismatch: Error indicating passwords do not match.

**Permissions Required**: Any authenticated user (own account only).

---

## 4. Project CRUD Operations

### FS-PROJ-001: Create New Project

**Function ID**: PROJ-001
**Function Name**: Create New Project
**Description**: Creates a new project record in the system with all required and optional Job Info fields. A project is the fundamental container for all schedule, order, supply, and reporting data.

**Inputs**:
- Quote Number (string, required, must be unique within the system)
- A Job No (string, optional)
- H Job No (string, optional)
- Project Name (string, required, minimum 3 characters, maximum 200 characters)
- Status (enum: Quote | Project, required, defaults to "Quote")
- Client ID (foreign key to Clients table, optional but recommended)
- Architect ID (foreign key to Architects table, optional)
- Site Address Line 1 (string, optional)
- Site Address Line 2 (string, optional)
- Site Suburb (string, optional)
- Site State (string, optional)
- Site Postcode (string, optional)
- Assigned User IDs (array of User IDs, optional)
- General Notes (string, optional)

**Processing Logic**:
1. Validate all required fields are present.
2. Validate Quote Number uniqueness across the system.
3. Validate that the Client ID, if provided, references an active client record.
4. Validate that the Architect ID, if provided, references an active architect record.
5. Validate that all provided User IDs reference active user records.
6. Create a new record in the Projects table with all provided values.
7. Set the created_by field to the current user's ID.
8. Set the created_at timestamp to the current timestamp.
9. Set the status to the provided value (defaulting to "Quote").
10. For each provided User ID in the Access list, create a record in the UserProjects junction table linking the user to the new project.
11. Automatically add the creating user to the project's access list if not already included.
12. Record the project creation event in the revision log.
13. Send a notification to all assigned users informing them of their project assignment.
14. Redirect to the new project's Project Dashboard.

**Outputs**:
- New project record in the Projects table.
- UserProjects records for all assigned users.
- Revision log entry.
- Notifications to assigned users.
- HTTP redirect to the new Project Dashboard.

**Error Handling**:
- Duplicate Quote Number: Return validation error "A project with this Quote Number already exists."
- Invalid Client ID: Return validation error "The selected client does not exist or is inactive."
- Invalid User ID: Return validation error "One or more selected users do not exist or are inactive."
- Database error: Return system error; do not partially save data (use database transaction to ensure atomicity).

**Permissions Required**: Admin, Estimator (Estimators can create new projects; Project Managers cannot create new projects).

---

### FS-PROJ-002: Read / View Project

**Function ID**: PROJ-002
**Function Name**: View Project Details
**Description**: Retrieves and displays all details for a specified project, including Job Info fields, assigned users, and links to all project modules.

**Inputs**:
- Project ID (integer, from URL path parameter)

**Processing Logic**:
1. Retrieve the project record by ID from the Projects table.
2. Check that the project record exists and is not soft-deleted.
3. Check that the requesting user has permission to view this project:
   - Admin users can view any project.
   - Non-admin users can only view projects they are assigned to (via UserProjects).
4. Retrieve related records: Client details, Architect details, Assigned users.
5. Retrieve summary statistics: door count, hardware column count, PO count, supply completion percentage.
6. Retrieve any general notes for the project.
7. Render the Project Dashboard view with all retrieved data.

**Outputs**:
- Project Dashboard page displaying all project details.
- Summary statistics.
- Navigation links to all project modules.

**Error Handling**:
- Project not found: Display 404 error page.
- Unauthorised access: Display 403 error page (or redirect to My Projects with an error message).
- Database error: Display system error.

**Permissions Required**: Admin (any project), Estimator and Project Manager (assigned projects only).

---

### FS-PROJ-003: Update Project

**Function ID**: PROJ-003
**Function Name**: Update Project Details
**Description**: Updates one or more fields of an existing project record. Supports both full updates (all fields at once via the Job Info form) and partial updates (individual field changes).

**Inputs**:
- Project ID (integer, from URL path parameter)
- Any combination of Job Info fields (same as Create New Project inputs)

**Processing Logic**:
1. Retrieve the existing project record.
2. Verify the user has permission to edit this project.
3. Apply validation to all submitted fields.
4. For each field that has changed, record the old value and new value.
5. Update the project record in the database.
6. Update the UserProjects records if the Access list has changed (add new associations, remove deleted ones).
7. For each changed field, create a revision log entry recording: project ID, field name, old value, new value, user ID, timestamp.
8. If the Access list has changed, send notifications to newly added users.
9. Return a success response.

**Outputs**:
- Updated project record.
- Revision log entries for each changed field.
- Success notification displayed to the user.
- Notifications sent to any newly assigned users.

**Error Handling**:
- Duplicate Quote Number (if changed): Validation error.
- Invalid foreign keys: Validation errors.
- Unauthorised: 403 error.
- Optimistic locking conflict (if another user saved changes simultaneously): Return conflict error and prompt user to reload.

**Permissions Required**: Admin (any project), Estimator and Project Manager (assigned projects only).

---

### FS-PROJ-004: Delete / Archive Project

**Function ID**: PROJ-004
**Function Name**: Delete Project
**Description**: Soft-deletes a project by marking it as deleted in the database. The project and all its associated data are moved to the Trash and are no longer visible in active views.

**Inputs**:
- Project ID (integer)
- Confirmation flag (boolean, must be true to proceed)

**Processing Logic**:
1. Retrieve the project record.
2. Verify the user has permission (Admin only for project deletion).
3. Verify that the confirmation flag is true.
4. Set the deleted_at timestamp on the project record to the current timestamp.
5. Set the deleted_by field to the current user's ID.
6. Cascade the soft delete to all related records: doors, hardware items, door-hardware assignments, purchase orders, supply records, variations, master keying entries, notes.
7. Record the deletion in the revision log.
8. Redirect to My Projects with a success message.

**Outputs**:
- Project marked as deleted in the database.
- All related records soft-deleted.
- Revision log entry.
- Redirect to My Projects.

**Error Handling**:
- Project not found: 404 error.
- Unauthorised: 403 error (only Admin can delete projects).
- Confirmation not provided: Return error requiring confirmation.
- Database error: Roll back all changes; return system error.

**Permissions Required**: Admin only.

---

### FS-PROJ-005: Search and Filter Projects

**Function ID**: PROJ-005
**Function Name**: Search and Filter Projects
**Description**: Returns a filtered list of projects matching the specified search criteria. Used by the My Projects page and Admin Console project list.

**Inputs**:
- Search query (string, optional - searches across: Quote No, A Job No, H Job No, Project Name, Client Name)
- Status filter (enum: All | Quote | Project, optional, defaults to All)
- Assigned User filter (User ID, optional - Admin only)
- Sort field (string, optional, defaults to "modified_at" descending)
- Sort direction (enum: ASC | DESC, optional)
- Page number (integer, optional, defaults to 1)
- Page size (integer, optional, defaults to 25, maximum 100)

**Processing Logic**:
1. Build a database query against the Projects table.
2. Apply the user access filter: Admin users see all non-deleted projects; non-admin users see only projects they are assigned to.
3. Apply the status filter if provided.
4. Apply the search query if provided, searching across specified fields using case-insensitive partial matching.
5. Apply the assigned user filter if provided (Admin only; ignore for non-admin users).
6. Apply the sort field and direction.
7. Apply pagination.
8. Execute the query.
9. Return the resulting list with total count for pagination display.

**Outputs**:
- Paginated list of project records matching the criteria.
- Total record count.
- Current page and total page count.

**Error Handling**:
- Invalid sort field: Use default sort.
- Page number out of range: Return first page.
- Database error: Return system error.

**Permissions Required**: Any authenticated user (results filtered by access).

---

## 5. Door Scheduling Functions

### FS-DOOR-001: Add Door to Schedule

**Function ID**: DOOR-001
**Function Name**: Add Door to Schedule
**Description**: Adds a new door record to the project schedule. The door becomes a new row in the schedule grid and can subsequently have hardware items assigned to it.

**Inputs**:
- Project ID (integer, from context)
- Door Number (string, required, must be unique within the project)
- Door Type (string, optional, e.g., "Single Leaf", "Double Leaf", "Sliding")
- Width (decimal, optional, in millimetres)
- Height (decimal, optional, in millimetres)
- Thickness (decimal, optional, in millimetres)
- Fire Rating (string, optional, e.g., "-/60/30", "-/90/90", "FRLs per NCC")
- Finish (string, optional)
- Frame Type (string, optional)
- Section/Group (string, optional - assigns the door to a section within the schedule)
- Notes (string, optional)
- Additional custom fields as configured for the project

**Processing Logic**:
1. Retrieve the project record and verify access.
2. Validate all required fields.
3. Validate that the Door Number is unique within the project.
4. If a Section is specified, verify the Section exists for this project.
5. Create a new record in the Doors table with all provided values.
6. Set the project_id, created_by, and created_at fields.
7. Record the door creation in the revision log.
8. Return the new door record.

**Outputs**:
- New door record in the Doors table.
- The door appears as a new row in the schedule grid.
- Revision log entry.

**Error Handling**:
- Duplicate door number: "A door with this number already exists in this project."
- Invalid section: "The specified section does not exist."
- Required field missing: Field-specific validation error.
- Database error: Roll back; return system error.

**Permissions Required**: Admin, Estimator, Project Manager (for assigned projects).

---

### FS-DOOR-002: Edit Door

**Function ID**: DOOR-002
**Function Name**: Edit Door
**Description**: Updates one or more fields of an existing door record. Changes are validated, saved, and recorded in the revision log.

**Inputs**:
- Door ID (integer)
- Any door fields to update (same set as Add Door)

**Processing Logic**:
1. Retrieve the door record and verify project access.
2. Record the current values of all fields being changed.
3. Validate the new values.
4. If the Door Number is being changed, verify uniqueness within the project.
5. Update the door record in the database.
6. For each changed field, create a revision log entry with old and new values.
7. Return the updated door record.

**Outputs**:
- Updated door record.
- Revision log entries.
- Success response returned to the UI.

**Error Handling**:
- Door not found: 404.
- Duplicate door number: Validation error.
- Unauthorised: 403.
- Database error: Roll back; system error.

**Permissions Required**: Admin, Estimator, Project Manager (for assigned projects).

---

### FS-DOOR-003: Delete Door (Soft Delete)

**Function ID**: DOOR-003
**Function Name**: Delete Door
**Description**: Soft-deletes a door record and all its associated hardware assignments, moving them to the Trash. The door row is removed from the schedule view but the data is retained for potential restoration.

**Inputs**:
- Door ID (integer)
- Confirmation flag (boolean)

**Processing Logic**:
1. Retrieve the door record and verify access.
2. Verify the confirmation flag.
3. Retrieve all DoorHardware assignment records for this door.
4. Soft-delete all DoorHardware records (set deleted_at, deleted_by).
5. Soft-delete the door record.
6. Record the deletion in the revision log.
7. Return success response.

**Outputs**:
- Door and its assignments soft-deleted.
- Door removed from schedule grid.
- Revision log entries.

**Error Handling**:
- Door not found: 404.
- Confirmation not provided: Error.
- Database error: Roll back.

**Permissions Required**: Admin, Estimator, Project Manager (for assigned projects).

---

### FS-DOOR-004: Duplicate Door

**Function ID**: DOOR-004
**Function Name**: Duplicate Door
**Description**: Creates an exact copy of an existing door, including all its hardware assignments. The user must provide a new door number for the duplicate.

**Inputs**:
- Source Door ID (integer)
- New Door Number (string, required, must be unique within the project)
- Include hardware assignments (boolean, defaults to true)

**Processing Logic**:
1. Retrieve the source door record and verify access.
2. Validate the new door number for uniqueness.
3. Create a new door record copying all field values from the source door, using the new door number.
4. Set created_by and created_at to current user and time.
5. If include hardware assignments is true:
   a. Retrieve all DoorHardware records for the source door.
   b. For each assignment, create a new DoorHardware record linking the new door to the same hardware items with the same quantities.
6. Record the duplication in the revision log.
7. Return the new door record.

**Outputs**:
- New door record.
- Copied hardware assignments (if requested).
- New row appears in the schedule grid.
- Revision log entry.

**Error Handling**:
- Source door not found: 404.
- Duplicate new door number: Validation error.
- Database error: Roll back all changes.

**Permissions Required**: Admin, Estimator, Project Manager (for assigned projects).

---

### FS-DOOR-005: Bulk Edit Doors

**Function ID**: DOOR-005
**Function Name**: Bulk Edit Doors
**Description**: Applies a change to a specified field across multiple selected door records simultaneously. This is an efficiency tool for making consistent changes to a group of doors.

**Inputs**:
- List of Door IDs (array of integers, minimum 2)
- Field to edit (string, must be a valid editable door field - excludes Door Number)
- New value for the field (must pass the same validation as single-door edit for that field)

**Processing Logic**:
1. Verify the user has access to the project.
2. Retrieve all door records for the provided IDs. Verify all belong to the same project.
3. Validate the new value against the field's validation rules.
4. For each door in the list:
   a. Record the current value of the specified field.
   b. Update the field to the new value.
   c. Create a revision log entry for this door.
5. Commit all changes in a single database transaction.
6. Return a summary of changes made (count of doors updated, any errors).

**Outputs**:
- All specified doors updated.
- Revision log entries for each door.
- Success response with count of updated records.

**Error Handling**:
- Empty door list: Validation error.
- Door IDs from different projects: Security error.
- Invalid field or value: Validation error; no changes saved.
- Partial failure: Roll back all changes and report error.

**Permissions Required**: Admin, Estimator, Project Manager (for assigned projects).

---

### FS-DOOR-006: Reorder Doors

**Function ID**: DOOR-006
**Function Name**: Reorder Doors
**Description**: Updates the display order of doors within the schedule grid. The order is stored as a sequence number on each door record.

**Inputs**:
- Project ID (integer)
- Ordered list of Door IDs (array of integers representing the desired order)

**Processing Logic**:
1. Verify project access.
2. Verify that the provided list contains all door IDs for the project (no additions or omissions).
3. Update the sort_order field on each door record to reflect its position in the provided list (1-indexed).
4. Record the reorder action in the revision log as a single event.
5. Return success.

**Outputs**:
- Updated sort_order values on all door records.
- Schedule grid re-renders in the new order.
- Revision log entry.

**Error Handling**:
- Incomplete list (missing door IDs): Error.
- Database error: Roll back.

**Permissions Required**: Admin, Estimator, Project Manager (for assigned projects).

---

## 6. Hardware Scheduling Functions

### FS-HW-001: Add Hardware Item to Schedule

**Function ID**: HW-001
**Function Name**: Add Hardware Item to Schedule
**Description**: Adds a hardware item as a column in the project schedule. The item can be selected from the product catalogue or entered as a custom item. Once added, quantities can be assigned against individual doors.

**Inputs**:
- Project ID (integer, from context)
- Product ID (integer, optional - if selecting from product catalogue)
- Product Code (string, required if not selecting from catalogue)
- Description (string, required)
- Supplier ID (integer, required, references active supplier)
- Cost Price (decimal, required, minimum 0.00)
- Sell Price (decimal, required, minimum 0.00)
- Unit of Measure (string, optional, defaults to "EA")
- Hardware Group (string, optional - assigns the item to a group within the schedule)
- Notes (string, optional)

**Processing Logic**:
1. Verify project access.
2. If a Product ID is provided:
   a. Retrieve the product record.
   b. Pre-populate Product Code, Description, Supplier ID, Cost Price, Sell Price, and Unit from the product record.
   c. Allow the user to override any pre-populated values for this project.
3. Validate all required fields.
4. Validate that the Supplier ID references an active supplier.
5. Create a new record in the ProjectHardware table (hardware items as they exist within a specific project's schedule).
6. Set the project_id, sort_order, created_by, and created_at fields.
7. Record the addition in the revision log.
8. Return the new hardware item record.

**Outputs**:
- New ProjectHardware record.
- New column appears in the schedule grid.
- Revision log entry.

**Error Handling**:
- Invalid Supplier ID: Validation error.
- Invalid Product ID: Validation error.
- Negative price: Validation error.
- Database error: Roll back.

**Permissions Required**: Admin, Estimator, Project Manager (for assigned projects).

---

### FS-HW-002: Edit Hardware Item

**Function ID**: HW-002
**Function Name**: Edit Hardware Item in Schedule
**Description**: Updates the details of an existing hardware item in the project schedule. Changes to pricing are particularly important as they affect all calculated totals and reports.

**Inputs**:
- Hardware Item ID (integer, references ProjectHardware record)
- Any hardware fields to update

**Processing Logic**:
1. Retrieve the ProjectHardware record and verify project access.
2. Record current values of fields being changed.
3. Validate new values.
4. Update the record.
5. If pricing fields have changed, flag that all related calculations need refreshing.
6. Record each changed field in the revision log.
7. Return the updated record.

**Outputs**:
- Updated ProjectHardware record.
- Updated calculations in schedule grid.
- Revision log entries.

**Error Handling**:
- Record not found: 404.
- Invalid values: Field-specific validation errors.
- Database error: Roll back.

**Permissions Required**: Admin, Estimator, Project Manager (for assigned projects).

---

### FS-HW-003: Delete Hardware Item from Schedule

**Function ID**: HW-003
**Function Name**: Delete Hardware Item from Schedule
**Description**: Soft-deletes a hardware item (column) from the schedule, including all quantity assignments for that item across all doors.

**Inputs**:
- Hardware Item ID (integer)
- Confirmation flag (boolean)

**Processing Logic**:
1. Retrieve the ProjectHardware record and verify access.
2. Verify confirmation.
3. Retrieve all DoorHardware records linking this hardware item to any door.
4. Soft-delete all DoorHardware records.
5. Soft-delete the ProjectHardware record.
6. Record the deletion in the revision log.

**Outputs**:
- Hardware column removed from schedule grid.
- All assignments soft-deleted.
- Revision log entries.

**Error Handling**:
- Record not found: 404.
- Confirmation not provided: Error.
- Database error: Roll back.

**Permissions Required**: Admin, Estimator, Project Manager (for assigned projects).

---

### FS-HW-004: Assign Quantity to Door-Hardware Intersection

**Function ID**: HW-004
**Function Name**: Assign Hardware Quantity to Door
**Description**: Sets the quantity of a specific hardware item assigned to a specific door. This is the primary data entry function in the schedule grid, executed by clicking on a cell and entering a value.

**Inputs**:
- Door ID (integer)
- Hardware Item ID (integer, references ProjectHardware record)
- Quantity (decimal, minimum 0, null or 0 removes the assignment)

**Processing Logic**:
1. Verify that both the Door ID and Hardware Item ID belong to the same project.
2. Verify the user has access to the project.
3. Query the DoorHardware table for an existing record linking this door and hardware item.
4. If a record exists and the new quantity is greater than 0:
   a. Record the old quantity.
   b. Update the quantity field.
   c. Create a revision log entry.
5. If a record exists and the new quantity is 0 or null:
   a. Soft-delete the DoorHardware record (quantity set to 0 is equivalent to "not assigned").
   b. Create a revision log entry.
6. If no record exists and the new quantity is greater than 0:
   a. Create a new DoorHardware record with the specified quantity.
   b. Create a revision log entry.
7. If no record exists and the new quantity is 0 or null:
   a. No action required.
8. Return the updated cell value.

**Outputs**:
- Updated DoorHardware record (or new/deleted record).
- Schedule grid cell updated with new quantity.
- Revision log entry (if a change occurred).

**Error Handling**:
- Negative quantity: Validation error.
- Non-numeric quantity: Validation error.
- Door and hardware item from different projects: Security error.
- Database error: Roll back; return system error.

**Permissions Required**: Admin, Estimator, Project Manager (for assigned projects).

---

### FS-HW-005: Bulk Price Change on Hardware Items

**Function ID**: HW-005
**Function Name**: Bulk Price Change
**Description**: Applies a price adjustment to multiple hardware items simultaneously. Supports both percentage-based and fixed-amount adjustments on either cost price, sell price, or both.

**Inputs**:
- List of Hardware Item IDs (array of integers, minimum 1)
- Adjustment Type (enum: Percentage | Fixed Amount)
- Adjustment Direction (enum: Increase | Decrease)
- Adjustment Value (decimal, positive, greater than 0)
- Price Type (enum: Cost | Sell | Both)
- Round to nearest (decimal, optional - e.g., 0.05 to round to nearest 5 cents)

**Processing Logic**:
1. Verify project access.
2. Retrieve all specified hardware item records.
3. Verify all records belong to the same project.
4. For each hardware item:
   a. Calculate the new price(s) based on the adjustment type, direction, and value.
   b. If Adjustment Type is Percentage: new_price = current_price * (1 +/- adjustment_value / 100).
   c. If Adjustment Type is Fixed Amount: new_price = current_price +/- adjustment_value.
   d. Apply rounding if specified.
   e. Ensure new price is not negative (minimum 0.00).
   f. Record old and new price values.
   g. Update the price field(s) on the record.
   h. Create a revision log entry noting the bulk price change.
5. Return a summary of changes.

**Outputs**:
- All specified hardware items updated with new prices.
- Revision log entries for each item.
- Success summary showing count of items updated and the total cost/sell impact.

**Error Handling**:
- Empty list: Validation error.
- Items from different projects: Security error.
- Adjustment value of 0: Validation error.
- Resulting negative price: Cap at 0.00 and include a warning in the response.
- Database error: Roll back all changes.

**Permissions Required**: Admin, Estimator (Project Managers cannot bulk-edit prices unless granted).

---

## 7. Full Schedule Import

### FS-IMPORT-001: Validate Import File

**Function ID**: IMPORT-001
**Function Name**: Validate Excel Import File
**Description**: Parses an uploaded Excel import file and validates all data within it without making any changes to the database. Returns a detailed validation report.

**Inputs**:
- Excel file (.xlsx format, maximum size 10 MB)
- Project ID (integer, from context)
- Import Mode (enum: Replace | Append - whether to replace existing schedule or append to it)

**Processing Logic**:
1. Receive the uploaded file.
2. Verify the file is .xlsx format.
3. Verify the file size is within the limit.
4. Open the workbook and identify the expected worksheets (Doors, Hardware, Schedule).
5. For the Doors worksheet:
   a. Verify expected column headers are present.
   b. For each data row: validate required fields, check data types, check for duplicate door numbers within the file.
6. For the Hardware worksheet:
   a. Verify expected column headers.
   b. For each data row: validate required fields, verify supplier references exist in the system.
7. For the Schedule worksheet:
   a. Verify it references door numbers defined in the Doors sheet.
   b. Verify it references hardware codes defined in the Hardware sheet.
   c. Verify all quantities are non-negative numbers.
8. Compile a list of all validation errors and warnings.
9. Return the validation report without saving any data.

**Outputs**:
- Validation report showing: total rows processed per sheet, error count, warning count, list of specific errors (row number, column, error description), list of warnings.
- A flag indicating whether import can proceed (no errors) or is blocked (errors present).

**Error Handling**:
- File is not Excel format: Return "Invalid file format" error.
- File is too large: Return "File exceeds maximum size" error.
- Missing worksheets: Return "Required worksheet [name] not found" error.
- Missing column headers: Return "Required column [name] not found" error.
- All data errors are collected and returned in the report, not raised as exceptions.

**Permissions Required**: Admin, Estimator, Project Manager (for assigned projects).

---

### FS-IMPORT-002: Execute Schedule Import

**Function ID**: IMPORT-002
**Function Name**: Execute Schedule Import
**Description**: Performs the actual import of data from a validated Excel file into the project schedule. The import is atomic - it either succeeds completely or is completely rolled back.

**Inputs**:
- Excel file (.xlsx, same file as validated in IMPORT-001)
- Project ID (integer)
- Import Mode (enum: Replace | Append)
- User confirmation that validation was reviewed (boolean)

**Processing Logic**:
1. Re-validate the file (in case time has passed and reference data has changed).
2. If validation errors exist, abort and return the validation report.
3. Begin a database transaction.
4. If Import Mode is "Replace":
   a. Soft-delete all existing doors, hardware items, and assignments in the project.
5. Parse the Doors worksheet and create door records.
6. Parse the Hardware worksheet and create ProjectHardware records.
7. Parse the Schedule worksheet and create DoorHardware assignment records.
8. Record the import event in the revision log as a single entry with summary information (rows imported per type).
9. Commit the transaction.
10. Return a success summary.

**Outputs**:
- All imported records created in the database.
- Revision log entry for the import event.
- Success summary showing: doors imported, hardware items imported, assignments imported.

**Error Handling**:
- Validation errors: Abort before starting transaction; return validation report.
- Database error during import: Roll back entire transaction; return error; no partial imports.
- File parse error during import: Roll back; return error indicating the problematic worksheet and row.

**Permissions Required**: Admin, Estimator, Project Manager (for assigned projects).

---

## 8. Purchase Order Generation

### FS-PO-001: Generate Purchase Orders

**Function ID**: PO-001
**Function Name**: Generate Purchase Orders
**Description**: Generates draft purchase order records from the project schedule, grouped by supplier. One purchase order is created per supplier that has hardware items in the schedule with non-zero quantity totals.

**Inputs**:
- Project ID (integer)
- Supplier filter (list of Supplier IDs, optional - if empty, generates POs for all suppliers)
- PO Date (date, defaults to today)
- Delivery address (string, optional - defaults to project site address)

**Processing Logic**:
1. Verify project access.
2. Retrieve all active hardware items in the project schedule.
3. Calculate the total quantity required for each hardware item (sum of quantities across all doors).
4. Group hardware items by supplier.
5. For each supplier with at least one hardware item having a quantity > 0:
   a. Check whether an existing PO already exists for this supplier on this project.
   b. If a PO exists and is in Draft status: update the existing PO (add/update line items).
   c. If a PO exists and is Sent or beyond: create a new supplementary PO.
   d. If no PO exists: create a new PO.
   e. Generate a PO number (sequential, formatted as PO-[YYYY]-[sequence]).
   f. Create a PurchaseOrder record with: project ID, supplier ID, PO number, PO date, delivery address, status (Draft), generated_by, generated_at.
   g. For each hardware item belonging to this supplier, create a PurchaseOrderItem record with: PO ID, product code, description, quantity, unit cost price, line total.
6. Record the PO generation event in the revision log.
7. Return the list of generated POs.

**Outputs**:
- PurchaseOrder records (one per supplier).
- PurchaseOrderItem records (one per hardware item per supplier).
- Revision log entry.
- Navigation to the Purchase Orders list.

**Error Handling**:
- No hardware items with quantities: Return warning "No hardware items with quantities found. Purchase orders have not been generated."
- Database error: Roll back all PO generation; return error.
- PO number generation conflict: Retry with next available number.

**Permissions Required**: Admin, Project Manager (Estimators cannot generate POs unless granted).

---

### FS-PO-002: Export Purchase Order as PDF

**Function ID**: PO-002
**Function Name**: Export Purchase Order as PDF
**Description**: Generates a formatted PDF document for a specified purchase order, suitable for sending to the supplier.

**Inputs**:
- Purchase Order ID (integer)

**Processing Logic**:
1. Retrieve the PurchaseOrder record and all associated PurchaseOrderItem records.
2. Retrieve the associated supplier details, project details, and company details.
3. Render the PO template with all data, including:
   - Cemac company name, logo, address, phone, email (header)
   - Supplier name and address
   - PO number and date
   - Project name and job numbers
   - Delivery address
   - Line items table: item code, description, quantity, unit price, line total
   - Subtotal, GST (if applicable), Grand total
   - Any PO notes
   - Footer with page numbers
4. Generate the PDF from the rendered template.
5. Return the PDF as a file download.

**Outputs**:
- PDF file download.
- Optionally: PO status updated to "Sent" if configured to do so.

**Error Handling**:
- PO not found: 404.
- PDF generation failure: Return system error; log the error.

**Permissions Required**: Admin, Project Manager, Estimator (for assigned projects).

---

## 9. Supply Tracking

### FS-SUPPLY-001: Record Supply Delivery

**Function ID**: SUPPLY-001
**Function Name**: Record Supply Delivery
**Description**: Records the receipt of hardware items against a purchase order. Supports partial deliveries and multiple delivery events against the same PO.

**Inputs**:
- Purchase Order ID (integer)
- Delivery Date (date, required)
- Delivery Docket Number (string, optional)
- Supplier Invoice Number (string, optional)
- List of supplied items, each with:
  - PurchaseOrderItem ID (integer)
  - Quantity Received (decimal, required, minimum 0)
  - Notes (string, optional)

**Processing Logic**:
1. Retrieve the PurchaseOrder record and verify project access.
2. Validate that the PO is in a status that can receive supply (not Cancelled or Complete).
3. Create a new SupplyDelivery record with: PO ID, delivery date, docket number, invoice number, received_by, received_at.
4. For each supplied item:
   a. Retrieve the PurchaseOrderItem record.
   b. Validate the Quantity Received is non-negative.
   c. Create a SupplyDeliveryItem record with: delivery ID, PO item ID, quantity received, notes.
   d. Update the total_supplied quantity on the PurchaseOrderItem record.
   e. Check if the PO item is now fully supplied (total_supplied >= quantity_ordered).
5. After processing all items, calculate the overall PO supply status:
   a. If all items are fully supplied: update PO status to "Complete".
   b. If some items are fully supplied but not all: update PO status to "Partially Received".
   c. If no items have changed: no status change.
6. Record the delivery event in the revision log.
7. Return success.

**Outputs**:
- SupplyDelivery record.
- SupplyDeliveryItem records.
- Updated supply quantities on PurchaseOrderItem records.
- Updated PO status.
- Revision log entry.

**Error Handling**:
- PO not found: 404.
- Invalid PO status for supply: Error message.
- Quantity exceeds ordered quantity: Warning (over-delivery possible but flagged).
- Database error: Roll back all changes.

**Permissions Required**: Admin, Project Manager (for assigned projects).

---

## 10. Report Generation

### FS-RPT-001: Generate BOQ Cost Report

**Function ID**: RPT-001
**Function Name**: Generate Bill of Quantities - Cost Report
**Description**: Generates a Bill of Quantities report showing all hardware items required for the project, with quantities and cost (purchase) prices. This report is used internally for purchasing and cost management.

**Inputs**:
- Project ID (integer)
- Section filter (list of section names, optional - generates report for selected sections only)
- Include doors with no hardware (boolean, optional)
- Output format (enum: PDF | Excel, defaults to PDF)

**Processing Logic**:
1. Retrieve the project record and verify access.
2. Retrieve all hardware items for the project (from ProjectHardware table).
3. For each hardware item, calculate the total quantity across all doors.
4. Apply the section filter if provided.
5. Calculate the line total for each item: total quantity * cost price.
6. Calculate the grand total of all line totals.
7. Group items by hardware group if groups are defined.
8. Sort items by group and then by product code within each group.
9. Retrieve company details for the report header.
10. Render the BOQ template with all data.
11. Generate the output in the requested format (PDF or Excel).
12. Return the file.

**Outputs**:
- PDF or Excel file download containing the BOQ Cost Report.
- Report includes: header (company details, project details), hardware item table (product code, description, supplier, unit, quantity, cost price, line total), subtotals by group, grand total.

**Error Handling**:
- No hardware items: Return empty report with a note.
- PDF generation failure: Return system error.
- Large report (500+ items): Generate asynchronously and notify user when ready.

**Permissions Required**: Admin, Estimator, Project Manager (for assigned projects).

---

### FS-RPT-002: Generate BOQ Sell Report

**Function ID**: RPT-002
**Function Name**: Generate Bill of Quantities - Sell Report
**Description**: Identical to the BOQ Cost Report except that sell (client) prices are used instead of cost prices. This report is provided to clients as part of the quotation or contract documentation.

**Inputs**: Same as RPT-001 with the addition of:
- Markup override (decimal, optional - applies an additional margin to all sell prices)

**Processing Logic**: Same as RPT-001 but using the sell_price field from ProjectHardware records.

**Outputs**: BOQ report with sell prices.

**Permissions Required**: Admin, Estimator, Project Manager (for assigned projects).

---

### FS-RPT-003: Generate BOQ Unpriced Report

**Function ID**: RPT-003
**Function Name**: Generate Bill of Quantities - Unpriced Report
**Description**: A BOQ report showing hardware items and quantities without any pricing information. Used for specification purposes where pricing is not to be revealed.

**Processing Logic**: Same as RPT-001 but price columns are omitted from the output.

**Permissions Required**: Admin, Estimator, Project Manager (for assigned projects).

---

### FS-RPT-004: Generate BOQ Combined Report

**Function ID**: RPT-004
**Function Name**: Generate Bill of Quantities - Combined Report
**Description**: A BOQ report showing both cost and sell prices in adjacent columns. Used internally for margin analysis.

**Processing Logic**: Same as RPT-001 but includes both cost_price and sell_price columns.

**Permissions Required**: Admin, Estimator (Project Managers do not see cost prices unless granted; this report requires Admin or Estimator role).

---

### FS-RPT-005 through FS-RPT-008: DXD Reports

**Function IDs**: RPT-005 (DXD Cost), RPT-006 (DXD Sell), RPT-007 (DXD Unpriced), RPT-008 (DXD Combined)

**Description**: The DXD reports present the schedule data in a format that shows the relationship between individual doors and their hardware assignments, rather than summarising quantities by hardware item. Each row in the DXD report represents a door, and hardware items are presented as columns (or groups of columns), enabling the reader to see exactly which hardware is assigned to each specific door.

**Processing Logic for DXD Reports**:
1. Retrieve all doors for the project (or filtered section).
2. Retrieve all hardware items for the project.
3. For each door, retrieve all DoorHardware assignments.
4. Build a matrix where rows are doors and columns are hardware items.
5. Populate each cell with the quantity assigned (blank for 0).
6. Apply pricing columns based on the report variant (Cost, Sell, Unpriced, Combined).
7. Calculate row totals (total cost/sell per door).
8. Calculate column totals (total quantity per hardware item).
9. Render the report template.
10. Generate PDF or Excel output.

**Permissions Required**: Same as BOQ variants.

---

## 11. Variation Recording and Tracking

### FS-VAR-001: Record Variation

**Function ID**: VAR-001
**Function Name**: Record Variation
**Description**: Creates a formal variation record documenting a change to the agreed project scope, schedule, or pricing.

**Inputs**:
- Project ID (integer)
- Variation Number (string, auto-generated or manually specified)
- Description (string, required)
- Reason (string, required, e.g., "Client request", "Design change", "Site condition")
- Affected items (list of Door IDs and/or Hardware Item IDs, optional)
- Cost Impact (decimal, can be positive, negative, or zero)
- Sell Impact (decimal, can be positive, negative, or zero)
- Status (enum: Draft | Pending Approval, defaults to Draft)
- Reference (string, optional - e.g., instruction letter reference number)
- Notes (string, optional)

**Processing Logic**:
1. Verify project access.
2. Auto-generate the variation number if not specified (sequential: VAR-001, VAR-002, etc.).
3. Validate all required fields.
4. Create a Variations record.
5. Create VariationItems records for each affected door or hardware item.
6. Record the variation creation in the revision log.
7. If status is "Pending Approval", trigger a notification to the project's Admin user.
8. Return the new variation record.

**Outputs**:
- Variations record.
- VariationItems records.
- Revision log entry.
- Notification to Admin (if status is Pending Approval).

**Error Handling**:
- Duplicate variation number: Auto-increment to next available number.
- Invalid affected item IDs: Validation error.

**Permissions Required**: Admin, Estimator, Project Manager (for assigned projects).

---

### FS-VAR-002: Approve or Reject Variation

**Function ID**: VAR-002
**Function Name**: Approve or Reject Variation
**Description**: Updates the status of a variation from Pending Approval to either Approved or Rejected, and records the outcome.

**Inputs**:
- Variation ID (integer)
- Decision (enum: Approved | Rejected)
- Decision Notes (string, optional)
- Approved By (user reference, defaults to current user)

**Processing Logic**:
1. Retrieve the variation record.
2. Verify the user has permission to approve variations (Admin or designated approver).
3. Verify the variation is in "Pending Approval" status.
4. Update the status to the provided decision.
5. Record the decision, decision notes, approved_by, and approval_date.
6. Record in the revision log.
7. Notify the user who created the variation of the outcome.
8. If Approved: update the project's total variation cost accordingly.

**Outputs**:
- Updated variation status.
- Revision log entry.
- Notification to variation creator.

**Error Handling**:
- Variation not found: 404.
- Variation not in Pending Approval status: Error.
- Unauthorised: 403.

**Permissions Required**: Admin only (for approval/rejection).

---

## 12. Master Keying Schedule Management

### FS-MK-001: Create Master Keying Schedule Entry

**Function ID**: MK-001
**Function Name**: Create Master Keying Schedule Entry
**Description**: Adds an entry to the master keying schedule for the project, associating a door with a key code, cylinder specification, and keying level.

**Inputs**:
- Project ID (integer)
- Door ID (integer, references a door in the project)
- Location Description (string, optional - describes where the door is)
- Cylinder Type (string, required - e.g., "Deadlock", "Privacy", "Passage")
- Key Code (string, optional - the key combination/code)
- Grand Master Key (boolean, defaults to false)
- Master Key Group (string, optional - identifier for the master key group)
- Change Key (string, optional)
- Quantity of Cylinders (integer, defaults to 1)
- Quantity of Keys (integer, defaults to 2)
- Key System Supplier (string, optional)
- Notes (string, optional)

**Processing Logic**:
1. Verify project access.
2. Verify the Door ID belongs to this project.
3. Check for an existing MasterKeying record for this door (warn if one exists).
4. Create the MasterKeying record.
5. Record in the revision log.

**Outputs**:
- MasterKeying record.
- Entry visible in the master keying schedule view.
- Revision log entry.

**Error Handling**:
- Door not found in project: Validation error.
- Duplicate entry for same door: Warning displayed; allow override.

**Permissions Required**: Admin, Project Manager (for assigned projects).

---

## 13. User Management and Role Assignment

### FS-USR-001: Create User Account

**Function ID**: USR-001
**Function Name**: Create User Account
**Description**: Creates a new user account in the system, setting the user's profile information, role, and initial password.

**Inputs**:
- Title (string, optional, from predefined list)
- First Name (string, required)
- Last Name (string, required)
- Position (string, optional)
- Email Address (string, required, must be valid email format, must be unique in the system)
- Phone Number (string, optional)
- Department (string, optional)
- Role (enum: Admin | Estimator | Project Manager, required)
- Status (enum: Active | Inactive, defaults to Active)
- State (string, optional)
- Country (string, optional, defaults to "Australia")
- Initial Password (string, optional - if not provided, a password reset email is sent)
- Send Welcome Email (boolean, defaults to true)

**Processing Logic**:
1. Verify the requesting user is an Admin.
2. Validate all required fields.
3. Verify email uniqueness.
4. If an initial password is provided, validate it against complexity requirements and hash it.
5. If no initial password is provided, generate a temporary password reset token.
6. Create the Users record.
7. If Send Welcome Email is true, send a welcome email containing: account details, login URL, and either the initial password or a password reset link.
8. Record the account creation in the audit log.

**Outputs**:
- New user record.
- Welcome email sent (if configured).
- Audit log entry.

**Error Handling**:
- Duplicate email: "An account with this email address already exists."
- Invalid email format: Validation error.
- Invalid role: Validation error.

**Permissions Required**: Admin only.

---

### FS-USR-002: Assign User to Project

**Function ID**: USR-002
**Function Name**: Assign User to Project
**Description**: Grants a user access to a specific project by creating a record in the UserProjects junction table. Once assigned, the user can see and work on the project according to their role.

**Inputs**:
- User ID (integer)
- Project ID (integer)

**Processing Logic**:
1. Verify the requesting user is an Admin, or is an Estimator/PM assigning themselves (if self-assignment is permitted).
2. Verify the User ID references an active user.
3. Verify the Project ID references an active project.
4. Check whether the user is already assigned to the project.
5. If already assigned: return a warning (no duplicate records).
6. Create the UserProjects record.
7. Send a notification to the assigned user informing them of the new project assignment.
8. Record in the audit log.

**Outputs**:
- UserProjects record.
- Notification to the assigned user.
- Audit log entry.

**Error Handling**:
- User not found: 404.
- Project not found: 404.
- Already assigned: Warning (idempotent - do not create duplicate).

**Permissions Required**: Admin (any user to any project), or the project's assigned estimator/PM (adding collaborators within their project).

---

## 14. Inventory and Product Management

### FS-PROD-001: Create Product Record

**Function ID**: PROD-001
**Function Name**: Create Product Record
**Description**: Adds a new hardware product to the system's product catalogue. Products in the catalogue are available for selection when adding hardware items to a project schedule.

**Inputs**:
- Product Code (string, required, must be unique within the system)
- Description (string, required)
- Supplier ID (integer, required, references an active supplier)
- Category (string, optional)
- Cost Price (decimal, required, minimum 0.00)
- Sell Price (decimal, required, minimum 0.00)
- Unit of Measure (string, required, defaults to "EA")
- Notes (string, optional)
- Status (enum: Active | Inactive, defaults to Active)

**Processing Logic**:
1. Verify the requesting user is an Admin.
2. Validate all required fields.
3. Verify Product Code uniqueness.
4. Verify Supplier ID references an active supplier.
5. Create the Products record.
6. Record in the audit log.

**Outputs**:
- New product record.
- Product available for selection in schedule hardware addition.
- Audit log entry.

**Error Handling**:
- Duplicate product code: Validation error.
- Invalid supplier: Validation error.
- Negative price: Validation error.

**Permissions Required**: Admin only.

---

### FS-PROD-002: Bulk Price Update on Products

**Function ID**: PROD-002
**Function Name**: Bulk Price Update on Products
**Description**: Applies a price adjustment to multiple products in the catalogue. Supports percentage and fixed adjustments on cost price, sell price, or both.

**Inputs**:
- List of Product IDs (array, or "all products" flag)
- Supplier filter (optional - apply to all products from a specific supplier)
- Category filter (optional)
- Adjustment Type (enum: Percentage | Fixed Amount)
- Adjustment Direction (enum: Increase | Decrease)
- Adjustment Value (decimal, positive)
- Price Type (enum: Cost | Sell | Both)

**Processing Logic**:
1. Verify Admin role.
2. Build the list of products to update based on filters.
3. For each product: calculate new price, validate (no negatives), update record.
4. Record each price change in the audit log (note: this may generate many log entries; consider batching as a single "bulk update" event).
5. Return summary of changes.

**Outputs**:
- Updated product prices in catalogue.
- Audit log entry (summary or detailed).

**Permissions Required**: Admin only.

---

## 15. Supplier Management

### FS-SUPP-001: Create Supplier Record

**Function ID**: SUPP-001
**Function Name**: Create Supplier Record
**Description**: Creates a new supplier record in the system. Suppliers are the companies from which Cemac purchases hardware products. Supplier records are used when creating products, adding hardware to schedules, and generating purchase orders.

**Inputs**:
- Supplier Name (string, required, must be unique)
- Contact Name (string, optional)
- Email Address (string, optional, must be valid email format if provided)
- Phone Number (string, optional)
- Address Line 1 (string, optional)
- Address Line 2 (string, optional)
- Suburb (string, optional)
- State (string, optional)
- Postcode (string, optional)
- Account Number (string, optional - Cemac's account number with this supplier)
- Notes (string, optional)
- Status (enum: Active | Inactive, defaults to Active)

**Processing Logic**:
1. Verify Admin role.
2. Validate required fields.
3. Verify supplier name uniqueness (case-insensitive).
4. Create the Suppliers record.
5. Record in the audit log.

**Outputs**:
- New Suppliers record.
- Supplier available for selection in product management and schedule.
- Audit log entry.

**Error Handling**:
- Duplicate supplier name: Validation error.
- Invalid email: Validation error.

**Permissions Required**: Admin only.

---

## 16. Architect and Client Management

### FS-ARCH-001: Create Architect Record

**Function ID**: ARCH-001
**Function Name**: Create Architect Record
**Description**: Creates a new architect firm record in the system. Architects are associated with projects to facilitate communication and reporting.

**Inputs**:
- Firm Name (string, required)
- Contact Name (string, optional)
- Email Address (string, optional)
- Phone (string, optional)
- Address fields (optional)
- Notes (string, optional)
- Status (enum: Active | Inactive, defaults to Active)

**Processing Logic**:
1. Verify Admin role.
2. Validate required fields.
3. Create the Architects record.
4. Record in the audit log.

**Permissions Required**: Admin only.

---

### FS-CLIENT-001: Create Client Record

**Function ID**: CLIENT-001
**Function Name**: Create Client Record
**Description**: Creates a new client record in the system. Clients are the builders, developers, or property owners for whom Cemac is supplying doors and hardware.

**Inputs**:
- Company Name (string, required)
- Contact Name (string, optional)
- Email Address (string, optional)
- Phone (string, optional)
- Address fields (optional)
- Notes (string, optional)
- Status (enum: Active | Inactive, defaults to Active)

**Processing Logic**:
1. Verify Admin role.
2. Validate required fields.
3. Create the Clients record.
4. Record in the audit log.

**Permissions Required**: Admin only.

---

## 17. Revision Log Functions

### FS-REVLOG-001: Read Revision Log

**Function ID**: REVLOG-001
**Function Name**: Read Project Revision Log
**Description**: Retrieves and displays the revision log entries for a specified project, with filtering and pagination support.

**Inputs**:
- Project ID (integer)
- User filter (User ID, optional)
- Date from (date, optional)
- Date to (date, optional)
- Action type filter (string, optional - e.g., "Create", "Update", "Delete")
- Page number (integer, defaults to 1)
- Page size (integer, defaults to 50)

**Processing Logic**:
1. Verify user has access to the project's revision log.
2. Build query with all provided filters.
3. Sort by timestamp descending (most recent first).
4. Apply pagination.
5. Return results.

**Outputs**:
- Paginated list of revision log entries.
- Each entry shows: timestamp, user name, action type, record type, record identifier, field changed, old value, new value.

**Permissions Required**: Admin (any project), Estimator and Project Manager (assigned projects only).

---

## 18. Notification Functions

### FS-NOTIF-001: Create Notification

**Function ID**: NOTIF-001
**Function Name**: Create Notification
**Description**: Creates a notification record for a specific user, triggered by a system event such as a project assignment, variation approval, or support ticket update.

**Inputs** (internal function, called by other functions):
- Target User ID (integer)
- Event Type (string)
- Title (string)
- Message (string)
- Link URL (string, optional - link to the relevant record)

**Processing Logic**:
1. Create a Notifications record with: user_id, event_type, title, message, link, created_at, is_read (false).
2. If the user has email notifications enabled for this event type, queue an email notification.

**Outputs**:
- Notification record.
- Email queued (if configured).

**Permissions Required**: Internal system function (not directly callable by users).

---

## 19. Support Ticket Functions

### FS-TICK-001: Submit Support Ticket

**Function ID**: TICK-001
**Function Name**: Submit Support Ticket
**Description**: Allows any authenticated user to submit a support request to the system administrator or support team.

**Inputs**:
- Subject (string, required)
- Description (string, required, minimum 20 characters)
- Priority (enum: Low | Medium | High | Critical, defaults to Medium)
- Attachments (files, optional, maximum 5 files, each up to 5 MB)

**Processing Logic**:
1. Validate required fields.
2. Create a SupportTickets record with: submitter user ID, subject, description, priority, status (Open), created_at.
3. Upload any attachments and link them to the ticket record.
4. Send a confirmation notification to the submitter.
5. Send a notification to the Admin users that a new ticket has been submitted.

**Outputs**:
- SupportTickets record.
- Confirmation notification to submitter.
- Alert to Admin users.

**Permissions Required**: Any authenticated user.

---

## 20. Trash and Soft Delete Functions

### FS-TRASH-001: View Trash

**Function ID**: TRASH-001
**Function Name**: View Trash
**Description**: Retrieves all soft-deleted records accessible to the requesting user.

**Inputs**:
- Project ID (optional - filter to a specific project's trash)
- Record type filter (optional - e.g., "Door", "Hardware", "Project")
- Page number, page size

**Processing Logic**:
1. Verify user access.
2. Query for records where deleted_at is not null.
3. For non-admin users, return only records from their assigned projects.
4. Sort by deleted_at descending.
5. Return paginated results.

**Outputs**:
- List of trashed records with type, identifier, deletion date, and deleting user.

**Permissions Required**: Admin, Estimator, Project Manager (filtered to their accessible projects).

---

### FS-TRASH-002: Restore from Trash

**Function ID**: TRASH-002
**Function Name**: Restore Item from Trash
**Description**: Restores a soft-deleted record to its active state.

**Inputs**:
- Record type (string)
- Record ID (integer)

**Processing Logic**:
1. Verify user has access to the project the record belongs to.
2. Retrieve the soft-deleted record.
3. Clear the deleted_at and deleted_by fields on the record.
4. For door restorations: optionally restore associated hardware assignments.
5. Record the restoration in the revision log.
6. Return success.

**Outputs**:
- Record restored to active state.
- Revision log entry.

**Error Handling**:
- Record not found in trash: 404.
- Conflict (e.g., door number now used by another door): Return conflict error.

**Permissions Required**: Admin, Estimator, Project Manager (for their accessible projects).

---

## 21. General Notes Functions

### FS-NOTES-001: Add Note to Project

**Function ID**: NOTES-001
**Function Name**: Add General Note
**Description**: Creates a general note against a project.

**Inputs**:
- Project ID (integer)
- Note Content (string, required, minimum 1 character)

**Processing Logic**:
1. Verify project access.
2. Create a ProjectNotes record with: project_id, content, created_by, created_at.
3. Record in the revision log.

**Outputs**:
- ProjectNotes record.
- Note displayed in the project's General Notes view.
- Revision log entry.

**Permissions Required**: Any authenticated user assigned to the project; Admin.

---

## 22. Excel Import and Export Functions

### FS-EXCEL-001: Download Import Template

**Function ID**: EXCEL-001
**Function Name**: Download Import Template
**Description**: Provides users with the standard Excel template files required for importing data into the system.

**Inputs**:
- Template Type (enum: Doors | Hardware | JobSchedule)

**Processing Logic**:
1. Identify the appropriate template file for the requested type.
2. Return the template file as a download.

**Outputs**:
- Excel (.xlsx) file download.

**Permissions Required**: Any authenticated user.

---

## 23. System Administration Functions

### FS-ADMIN-001: Manage Dropdown Values

**Function ID**: ADMIN-001
**Function Name**: Manage System Dropdown Values
**Description**: Allows administrators to manage the values available in dropdown lists used throughout the application (e.g., door types, fire ratings, states, titles).

**Inputs**:
- Dropdown Category (string)
- Action (enum: Add | Edit | Delete | Reorder)
- Value (string, for Add and Edit)
- Value ID (integer, for Edit, Delete, and Reorder)

**Processing Logic**:
1. Verify Admin role.
2. Validate inputs.
3. Perform the requested action on the DropdownValues table.
4. Record in the audit log.
5. Clear any cached dropdown data to ensure the change is reflected immediately.

**Outputs**:
- Updated dropdown value list.
- Updated dropdown options in all forms using that list.

**Permissions Required**: Admin only.

---

## 24. Error Code Reference

| Error Code | HTTP Status | Description | Resolution |
|---|---|---|---|
| AUTH-001 | 401 | Invalid credentials | Check username and password |
| AUTH-002 | 401 | Account locked | Wait for lockout period or contact Admin |
| AUTH-003 | 401 | Account inactive | Contact Admin to reactivate account |
| AUTH-004 | 401 | Session expired | Log in again |
| PERM-001 | 403 | Insufficient permissions | Contact Admin for access |
| PERM-002 | 403 | Not assigned to project | Contact Admin to be assigned |
| NOT-FOUND-001 | 404 | Project not found | Verify the project ID |
| NOT-FOUND-002 | 404 | Door not found | Verify the door ID |
| NOT-FOUND-003 | 404 | Hardware item not found | Verify the item ID |
| VAL-001 | 422 | Required field missing | Provide the required field |
| VAL-002 | 422 | Duplicate value | Use a unique value |
| VAL-003 | 422 | Invalid data type | Correct the data format |
| VAL-004 | 422 | Value out of range | Provide a value within the allowed range |
| IMPORT-001 | 422 | Invalid file format | Upload an .xlsx file |
| IMPORT-002 | 422 | Validation errors in file | Correct the errors listed in the validation report |
| SYS-001 | 500 | Internal server error | Contact technical support |
| SYS-002 | 503 | Service temporarily unavailable | Try again shortly |
