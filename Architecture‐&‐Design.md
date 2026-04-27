# Architecture

---

## System Overview

The **Metchabrim Community Service Platform** is a centralized digital management system developed to support the institution’s social services, volunteer coordination, financial tracking, and community outreach activities through one unified operational environment.

The platform is built around **two primary interaction domains**:

### Public Access Interface
Provides an external gateway for community visitors to:

- Explore the organization’s mission and public information
- Follow announced activities and events
- Submit volunteer join requests

### Administrative Management Interface
Provides authorized institutional staff with full operational control over:

- Elderly beneficiary management
- Volunteer records and assignments
- Holiday and social projects
- Parliament sessions and attendance
- Donation and financial operations
- Media assets and useful links
- Reporting and monitoring activities

---

## Centralized Data Synchronization

All operational modules are connected to a **central relational database** that ensures:

- Unified institutional record keeping
- Consistent cross-module data flow
- Long-term historical traceability
- Reliable reporting and analytics

This centralized persistence model allows every organizational transaction to remain linked, auditable, and retrievable across all service departments.

---

## Layered Architectural Design

To maintain separation of concerns and simplify future scalability, the system architecture is divided into **three tightly integrated layers**:

| Layer | Responsibility |
|-------|----------------|
| **Presentation Layer** | Handles all user-facing interfaces, forms, screens, and dashboard interactions |
| **Logic Layer (Middleware)** | Handles validation, workflow processing, assignments, calculations, and business rules |
| **Data Layer** | Handles persistent storage of records, transactions, attendance logs, and media repositories |

---

## Architectural Objectives

This layered structure ensures:

- Controlled administrative workflow execution
- Structured volunteer and beneficiary coordination
- Accurate donation and delivery tracking
- Maintainable modular expansion
- Auditable institutional operations

---

## System Architecture Diagram

<img width="1000" height="700" alt="WhatsApp Image 2026-04-27 at 2 05 46 PM" src="https://github.com/user-attachments/assets/47562b5b-ce4e-4f42-962f-d10ae0ab7708" />



## Presentation Layer

The **Presentation Layer** contains all visual interfaces through which users interact with the Metchabrim platform. It is designed to separate public informational access from secured internal administrative operations while maintaining a clear and task-oriented user experience.

This layer is divided into **two primary interface environments**:

### 1. Public Website Interface

Provides a public-facing access point for external visitors to:

- View institutional information
- Follow published community activities
- Submit volunteer join requests

#### Main Public Screens

- Home Page
- Activities Page
- Join Request Form

---

### 2. Administrative Dashboard Interface

Provides authorized staff members with centralized access to all daily institutional workflows and operational records.

#### Main Administrative Screens

- Elderly Management
- Volunteer Management
- Holiday Projects
- Gift Deliveries
- Parliaments
- Attendance
- Financial Management
- Reports
- Media Gallery
- Useful Links

---

## Interface Design Goals

The Presentation Layer is structured to ensure:

- Clear separation between public and internal usage
- Fast access to operational tools
- Reduced workflow overlap between modules
- Simple and direct navigation across institutional services

---



## Logic Layer (Middleware)

The **Logic Layer** functions as the service-processing core of the Mitchabrim platform. It operates between the user-facing interfaces and the database layer, ensuring that all institutional actions are validated, processed, routed, and stored according to predefined organizational rules.

All submitted records and operational workflows pass through centralized service handlers before persistence, allowing the platform to maintain consistency, controlled execution, and traceable processing across all modules.

---

## Core Responsibilities

The Logic Layer is responsible for:

- Validating all incoming institutional records
- Processing volunteer join requests
- Applying elderly eligibility conditions
- Coordinating parliament participation records
- Managing volunteer availability and assignment readiness
- Handling delivery tracking and assignment workflows
- Processing financial operations
- Managing media-related records
- Executing dynamic search and filtering
- Generating institutional reports
- Capturing exceptions and failed transactions

---

## Key Components

### Input Validation & Data Integrity
Ensures that all submitted forms, records, and administrative entries satisfy required field validation and institutional consistency rules before database registration.

### Delivery Status Processing
Monitors delivery completion states, received confirmations, unresolved issues, and project fulfillment progression.

### Join Request Processing
Receives public volunteer applications and transforms them into internally reviewable candidate records.

### Elderly Eligibility Rules
Applies beneficiary qualification criteria before elderly profiles are included in service projects or parliament participation.

### Parliament Participation Logic
Controls parliament session linkage, participant registration, and attendance relationship management.

### Media Management Rules
Handles image categorization, media repository organization, and useful resource linkage policies.

### Volunteer Availability Logic
Evaluates volunteer readiness, neighborhood relation, and assignment suitability before service allocation.

### Report Generation Engine
Produces statistical summaries, administrative reports, and operational monitoring outputs across all institutional modules.

### Search & Filtering Logic
Provides dynamic retrieval, filtering, and quick record lookup across beneficiaries, volunteers, projects, attendance, and finance data.

### Delivery Assignment Policy
Controls the formal linking between holiday projects, assigned volunteers, and selected elderly beneficiaries.

### Financial Processing Logic
Processes donation records, internal expense.

### Exception & Error Handling
Captures incomplete workflows, invalid submissions, and failed transactions to maintain platform stability.

---

## Logic Layer Design Goals

The Logic Layer is designed to ensure:

- Consistent institutional workflow execution
- Strict validation before persistence
- Controlled volunteer and delivery assignments
- Accurate financial and attendance processing
- Reliable exception containment
- Centralized service automation

---



## Data Layer

The **Data Layer** serves as the central repository for all institutional and operational records within the **Metchabrim Platform**. It provides the persistent storage foundation that allows all system modules to save, retrieve, relate, and analyze information in a unified and reliable manner.

This layer is designed as a relationally connected database structure that preserves data consistency, prevents duplication, and enables full traceability across the institution’s social, volunteer, project, financial, and media operations.

The database is organized into several core record groups:

### Geographic & Organizational Records
Includes:
- **Areas** for managing primary service regions.
- **Neighborhoods** for organizing local subdivisions linked to each area.

### Human Records
Includes:
- **Volunteers** for volunteer profiles and availability information.
- **Contacts** for associated contact persons.
- **Elderly** for storing full beneficiary records.

### Participation & Activity Records
Includes:
- **Parliaments** for parliament session management.
- **Parliament Attendance** for attendance and follow-up tracking.

### Project & Service Records
Includes:
- **Projects** for seasonal and social initiatives.
- **Project Deliveries** for linking projects, assigned volunteers, and elderly beneficiaries.

### Financial Records
Includes:
- **Donors** for donor information.
- **Donations** for registered contributions.
- **Transactions** for project-related financial operations.

### Media & Resource Repositories
Includes:
- **Categories** for resource classification.
- **Links** for useful external references.
- **Images** for uploaded media assets.


## Database Schema Design
<img width="1000" height="700" alt="WhatsApp Image 2026-04-27 at 2 05 35 PM" src="https://github.com/user-attachments/assets/a3ed415a-b0be-4d97-bcb1-5409902e8e6b" />


