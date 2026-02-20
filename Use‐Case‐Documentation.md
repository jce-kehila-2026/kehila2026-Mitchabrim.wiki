## System Actors
* Visitor
* Admin
* Database

## Use-Case UML
<img width="1600" height="1120" alt="image" src="https://github.com/user-attachments/assets/b1a0c284-b32f-4182-8077-45f691b19227" />

# Use-Case Templates

---

# Use Case 1: Manage Media Gallery

## Brief Description:

This use case enables the system administrator to upload images related to project activities, organize them under specific categories (such as Parliaments, Volunteers, Holidays, Publishing & Marketing), and manage them by viewing, downloading, or deleting when necessary, for documentation or promotional purposes.

## Actors:

- Admin (System Administrator)
- DB (Database / Storage System)

## Preconditions:

- The administrator is logged into the system.
- The system contains a "Manage Media Gallery" option.

## Basic Flow:

1. The administrator enters the Media Gallery section.
2. The system displays available categories/topics (Parliaments, Volunteers, Holidays, etc.).
3. The administrator selects a category or creates a new one.
4. The administrator clicks "Upload Image".
5. The administrator selects an image from their device.
6. The administrator specifies the image visibility status:
   - Public (visible to website visitors), or
   - Private (stored for internal use only).
7. The system uploads the image to the database / storage system.
8. The system saves image metadata, including:
   - Category
   - Date
   - File name
   - Visibility status (Public / Private)
9. If the image is marked Public → The system enables its display on the promotional website.
10. The system displays a success confirmation message.
11. The image appears within the selected category gallery.

## Alternate Flows:

### A2 – Upload Image via Drag & Drop:

1. The administrator selects an image from their device.
2. The administrator drags the image into the upload area.
3. The administrator drops the image into the designated zone.
4. The system detects the drag-and-drop action.
5. The system uploads the image to the database / storage system.
6. The system saves the image metadata and links it to the selected category.
7. The system displays a success confirmation message.

## Exception Flows:

### E1 – Image Upload Failure:

- If the file is unsupported or corrupted:
  - The system displays an error message.
  - The image is not saved.

### E2 – Internet Connection Failure:

- If the connection fails during upload:
  - The system displays an error message.
  - The image is not recorded.

### E3 – File Size Limit Exceeded:

- If the image exceeds the allowed size:
  - The system displays a warning message.
  - The administrator is prompted to choose a smaller file.

## Postconditions:

- The image is stored in the storage system.
- The image is linked to the correct category.
- The image becomes available for viewing or downloading.
- The database is updated with the image information.

---

# Use Case 2: Submit Join Request

## Brief Description

This use case allows public website visitors to submit their personal details for one of the following purposes:

- Joining as a volunteer
- Submitting an inquiry
- Connecting a new elderly person to the project

## Actors

- Primary Actor: Visitor
- DB (Database)

## Preconditions

- Internet connection is available
- A functional web browser is available

## Basic Flow (Happy Path)

1. The visitor searches for the project website using a search engine.
2. The visitor enters the official project website.
3. The visitor clicks on the "Join Us" link.
4. The system displays a data entry form containing the following fields:
   - Full Name
   - Phone Number
   - Request Purpose (Volunteer / Inquiry / Elderly Connection)
5. The visitor enters all required information correctly.
6. The visitor clicks the "Submit" button.
7. The system validates:
   - Completion of mandatory fields
   - Correct phone number format
8. The system stores the request in the database.
9. The system displays a confirmation message indicating successful submission.
10. The use case ends.

## Alternative Flow

### Scenario 1: Direct Website Access

1. The visitor accesses the website directly via a saved bookmark.
2. The flow resumes at step (3) of the Basic Flow.

## Exception Flows

### Scenario 1: Missing Mandatory Data

- The system detects incomplete mandatory fields.
- The system displays an alert identifying the required fields.
- The flow resumes at step (5) of the Basic Flow.

## Postconditions

- The visitor’s request is successfully stored in the database.
- The request becomes available for administrative processing.

---

# Use Case 3: Manage Elderly Records

## Brief Description:

This use case enables the system administrator to manage elderly records within the system, including adding a new elderly person, modifying existing records, viewing details, searching, and updating status (such as deceased or inactive).

## Actors:

- Admin (System Administrator)
- DB (Database)

## Preconditions:

- The administrator is logged into the system.
- The system contains a "Manage Elderly" option.

## Basic Flow (Normal Scenario – View / Edit Elderly Record):

1. The administrator enters the Manage Elderly section.
2. The system displays the list of regions (7 regions in Jerusalem).
3. The administrator selects a specific region.
4. The system displays neighborhoods within the selected region.
5. The administrator selects a neighborhood.
6. The system displays a list of elderly persons sorted by last name, then first name.
7. The administrator selects an elderly record.
8. The system displays the full details of the elderly person, including:
   - Name
   - Address
   - Phone numbers
   - Marital status
   - Language
   - Assigned volunteer
   - Notes
9. The administrator modifies one or more fields (e.g., phone number or address).
10. The system saves the updates to the database.
11. The system displays a success confirmation message.

## Alternate Flows:

### A1 – Add New Elderly Record:

1. The administrator clicks "Add New Elderly".
2. The system displays a new data entry form.
3. The administrator enters all required information.
4. The flow continues from Step 10 of the Basic Flow.

### A2 – Delete Elderly Record:

1. The administrator clicks "Delete".
2. The system displays a confirmation message.
3. The administrator confirms the deletion.
4. The system removes the record from the database.
5. The system returns to the main interface.

## Exception Flows:

### E1 – Missing Required Data During Creation:

- If mandatory information is not provided:
  - The system displays an error message.
  - The record is not saved.

### E2 – Duplicate or Invalid ID Number:

- If the ID number already exists or is invalid:
  - The system displays a warning message.
  - The system prevents record creation.

## Postconditions:

- The elderly record is successfully saved or updated in the database.

---

# Use Case 4: Manage Parliaments

## Brief Description:

This use case enables the system administrator to create and manage parliaments associated with elderly participants. This includes adding new parliaments, assigning accompanying volunteers, managing participant lists, recording attendance, and documenting communication attempts with participants.

## Actors:

- Admin (System Administrator)
- DB (Database)

## Preconditions:

- The administrator is logged into the system.
- The system contains a "Manage Parliaments" option.

## Basic Flow (Update Parliament Information):

1. The administrator enters the Manage Parliaments section.
2. The system displays the list of existing parliaments.
3. The administrator selects a specific parliament.
4. The system displays the parliament details.
5. The administrator updates the parliament information, such as:
   - Adding or removing participants
   - Changing the accompanying volunteer
6. If a meeting is scheduled:
   - The administrator sets the meeting date
   - The administrator updates the attendance field
7. The administrator saves the changes.
8. The system updates the data in the database.
9. The system displays a success confirmation message.

## Alternate Flows:

### A1 – Add New Parliament:

1. The administrator selects "Add New Parliament".
2. The administrator enters the parliament name and location.
3. The system saves the data.
4. The new parliament appears in the list.

## Exception Flows:

### E1 – No Accompanying Volunteer Selected:

- If the administrator attempts to save a parliament without assigning a volunteer:
  - The system displays a warning message.

### E2 – Duplicate Participant Added:

- If an elderly participant is already registered in the same parliament:
  - The system displays a warning message.
  - The system prevents duplication.

## Postconditions:

- The parliament data is successfully saved in the system.

---

# Use Case 5: Generate Reports

## Brief Description

This use case allows the administrator to generate detailed or statistical reports from the system, such as:

- Elderly-related reports
- Volunteer reports
- Financial reports

The reports can be displayed visually (tables or charts) or exported for printing.

## Actors

- Primary Actor: Admin
- DB (Database)

## Preconditions

- The administrator is successfully logged into the system.
- Relevant data is already stored in the database.

## Basic Flow (Happy Path)

1. The administrator selects the "Reports and Statistics" section from the main menu.
2. The system displays the available report types.
3. The administrator selects the desired report type.
4. The administrator specifies the required filters.
5. The administrator clicks the "Generate Report" button.
6. The system processes the data and retrieves updated information from the database.
7. The system displays the report in a structured format (table or charts).
8. The administrator selects the "Export / Print" option.
9. The system generates a file in the selected format (PDF or Excel).
10. The use case ends.

## Alternative Flows

### Scenario 1: Using Saved Filters

1. The administrator selects the desired report type.
2. The administrator chooses the "Saved Filters" option.
3. The system loads the predefined report criteria.
4. The flow resumes at step (6) of the Basic Flow.

## Exception Flows

### Scenario 1: No Data Matching Filters

- The system detects that no data matches the selected filters.
- The system displays a message:
  - "No results match the selected criteria."
- The flow resumes at step (4) of the Basic Flow.

## Postconditions

- A report reflecting the current system data is generated.
- The report becomes available for viewing or exporting.

