## System Actors
* Visitor
* Admin
* Database

## Use-Case UML
<img width="1600" height="1120" alt="image" src="https://github.com/user-attachments/assets/b1a0c284-b32f-4182-8077-45f691b19227" />


# Use Case Templates

---

# 1️⃣ Use Case: Manage Media Gallery

## Brief Description
This use case enables the system administrator to upload images related to project activities, organize them under specific categories, and manage them by viewing, downloading, or deleting when necessary.

## Actors
- Admin (System Administrator)
- DB (Database / Storage System)

## Preconditions
- The administrator is logged into the system.
- The system contains a "Manage Media Gallery" option.

## Basic Flow
1. The administrator enters the Media Gallery section.
2. The system displays available categories.
3. The administrator selects or creates a category.
4. The administrator uploads an image.
5. The administrator selects visibility (Public / Private).
6. The system stores the image and metadata.
7. The system displays a success confirmation message.

## Alternative Flow
**A1 – Drag & Drop Upload**
1. The administrator drags and drops an image.
2. The system uploads and saves metadata.
3. The system displays success confirmation.

## Exception Flows
**E1 – Unsupported File**
- System shows error message.
- Image is not saved.

**E2 – Connection Failure**
- System shows error message.
- Upload is canceled.

**E3 – File Too Large**
- System shows warning.
- Administrator must select smaller file.

## Postconditions
- Image is stored.
- Image linked to correct category.
- Database updated.

---

# 2️⃣ Use Case: Submit Join Request

## Brief Description
Allows visitors to submit a request to join as a volunteer, submit an inquiry, or connect an elderly person.

## Actors
- Visitor

## Preconditions
- Internet connection available.
- Functional browser available.

## Basic Flow
1. Visitor enters website.
2. Visitor clicks "Join Us".
3. Visitor fills required form.
4. System validates data.
5. System stores request.
6. System displays confirmation.

## Alternative Flow
**A1 – Direct Access**
- Visitor accesses via bookmark.
- Flow resumes at Step 3.

## Exception Flow
**E1 – Missing Data**
- System shows alert.
- Visitor completes missing fields.

## Postconditions
- Request stored in database.
- Available for admin review.

---

# 3️⃣ Use Case: Manage Elderly Records

## Brief Description
Allows administrator to add, edit, view, or delete elderly records.

## Actors
- Admin
- DB

## Preconditions
- Administrator logged in.
- Manage Elderly option exists.

## Basic Flow
1. Admin selects region.
2. Admin selects neighborhood.
3. System displays elderly list.
4. Admin selects record.
5. Admin updates details.
6. System saves changes.

## Alternative Flows
**A1 – Add New Elderly**
- Admin selects "Add New".
- Admin enters details.
- System saves record.

**A2 – Delete Record**
- Admin confirms deletion.
- System removes record.

## Exception Flows
**E1 – Missing Required Data**
- System shows error.
- Record not saved.

**E2 – Duplicate ID**
- System shows warning.
- Record not created.

## Postconditions
- Record updated successfully.

---

# 4️⃣ Use Case: Manage Parliaments

## Brief Description
Allows administrator to create and manage parliaments and participants.

## Actors
- Admin
- DB

## Preconditions
- Administrator logged in.
- Manage Parliaments option exists.

## Basic Flow
1. Admin selects parliament.
2. Admin updates participants or volunteer.
3. Admin saves changes.
4. System updates database.

## Alternative Flow
**A1 – Add Parliament**
- Admin enters parliament details.
- System saves and displays new entry.

## Exception Flows
**E1 – No Volunteer Assigned**
- System shows warning.

**E2 – Duplicate Participant**
- System prevents duplication.

## Postconditions
- Parliament data saved.

---

# 5️⃣ Use Case: Generate Reports

## Brief Description
Allows administrator to generate system reports and export them.

## Actors
- Admin

## Preconditions
- Administrator logged in.
- Data exists in database.

## Basic Flow
1. Admin selects Reports section.
2. Admin selects report type.
3. Admin applies filters.
4. Admin generates report.
5. System displays report.
6. Admin exports report.

## Alternative Flow
**A1 – Saved Filters**
- Admin loads saved filters.
- Flow resumes from generation step.

## Exception Flow
**E1 – No Matching Data**
- System displays message.
- Admin adjusts filters.

## Postconditions
- Report generated and available for export.
## User Use cases: