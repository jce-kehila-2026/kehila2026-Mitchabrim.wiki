
The system architecture is divided into three main layers: Presentation Layer, Logic / Service Layer, and Data Layer. This three-layer structure was selected to separate user interaction, internal processing, and data storage into independent sections, making the system easier to organize, manage, and maintain. Each layer performs a specific function and communicates with the other layers to complete the system operations.


# Architecture Diagram 
<img width="1000" height="700" alt="image" src="https://github.com/user-attachments/assets/33cf50a6-a15f-44ad-aa57-cd593023e57e" />


## Presentation Layer

The Presentation Layer contains the public website pages and the admin dashboard screens through which users interact with the system and access its modules.

## Logic / Service Layer 

The Logic / Service Layer processes user requests, applies validation rules, manages workflows, generates reports, and handles the internal processing of all system functions.

## Data Layer

The Data Layer stores and retrieves all system records, including beneficiaries, volunteers, projects, deliveries, donations, attendance, financial records, media files, and links.

---

# Database Schema Design
<img width="1000" height="700" alt="WhatsApp Image 2026-04-26 at 12 34 03 AM" src="https://github.com/user-attachments/assets/f41e5996-149d-4659-bae8-c1989d178c32" />


The database includes separate tables for social records, volunteer management, projects, deliveries, donations, financial operations, media storage, and external links. These tables are connected using primary and foreign keys.

