# Technical Structure, Installation, and Maintenance

This guide is intended for a developer who will understand the project, run it locally, maintain it, and deploy updates.

This file combines technical documentation with the operation and maintenance guide so there is no additional technical page repeating the same information.

## Technical Overview

The project is a single-page web application built with React. The interface connects to Firebase services, while operations requiring server-side permissions pass through Cloud Functions.

The project does not rely on a traditional application server or a database separate from Firebase.

For academic architecture decisions, see [Architecture & Design](Architecture-&-Design).

## Main Technologies

- **React 18** for building user interfaces.
- **Vite 5** for running the development environment and creating the production build.
- **React Router** for navigation between the public website, administration portal, and volunteer portal.
- **Firebase Authentication** for managing sign-in.
- **Cloud Firestore** for storing data.
- **Cloud Storage** for storing images and files.
- **Firebase Hosting** for hosting the website.
- **Cloud Functions** for operations requiring server-side permissions.
- **Node.js 22** for running cloud functions.

# Project Structure

The project structure is divided into separate cards below so every folder and file appears clearly without long wrapped lines.

## Root

```text
kehila2026-Mitchabrim/
├── frontend/
├── package.json
└── README.md
```

## Public and Shared Pages

```text
│   │   ├── pages/
│   │   │   ├── ActivityDetail.jsx
│   │   │   ├── AdminProfile.jsx
│   │   │   ├── ForgotPassword.jsx
│   │   │   ├── Home.jsx
│   │   │   ├── Login.jsx
│   │   │   ├── NewPassword.jsx
│   │   │   └── PublicGallery.jsx
```

## Administration Screens

```text
│   │   ├── admin/
│   │   │   ├── Dashboard.jsx
│   │   │   ├── Elderly.jsx
│   │   │   ├── ElderlyContacts.jsx
│   │   │   ├── ElderlyProfile.jsx
│   │   │   ├── Financial.jsx
│   │   │   ├── Links.jsx
│   │   │   ├── Media.jsx
│   │   │   ├── Organizations.jsx
│   │   │   ├── Parliaments.jsx
│   │   │   ├── ProfileUpdateRequests.jsx
│   │   │   ├── Projects.jsx
│   │   │   ├── Reports.jsx
│   │   │   ├── Settings.jsx
│   │   │   ├── SiteContent.jsx
│   │   │   ├── VolunteerReports.jsx
│   │   │   └── Volunteers.jsx
```

## Volunteer Screens

```text
│   │   ├── volunteer/
│   │   │   ├── VolunteerDashboard.jsx
│   │   │   ├── VolunteerLogin.jsx
│   │   │   ├── VolunteerProfile.jsx
│   │   │   ├── VolunteerReportForm.jsx
│   │   │   ├── VolunteerReportsHistory.jsx
│   │   │   └── VolunteerTasks.jsx
```

## Shared Components

```text
│   │   ├── components/
│   │   │   ├── admin/
│   │   │   │   ├── site-content/
│   │   │   │   │   ├── fields.jsx
│   │   │   │   │   ├── LayoutPreview.jsx
│   │   │   │   │   └── SiteSectionCard.jsx
│   │   │   │   ├── AdminLayout.jsx
│   │   │   │   ├── AdminPageLayout.jsx
│   │   │   │   ├── AdminSidebar.jsx
│   │   │   │   ├── AdminTopbar.jsx
│   │   │   │   ├── DataTable.jsx
│   │   │   │   ├── HeroTopbar.jsx
│   │   │   │   ├── ProjectCard.jsx
│   │   │   │   ├── SearchFilters.jsx
│   │   │   │   ├── SectionCard.jsx
│   │   │   │   ├── StatsCard.jsx
│   │   │   │   ├── TablePagination.jsx
│   │   │   │   └── VolunteerCharts.jsx
│   │   │   ├── common/
│   │   │   │   ├── EmptyState.jsx
│   │   │   │   ├── ErrorBoundary.jsx
│   │   │   │   ├── LoadingLine.jsx
│   │   │   │   ├── OfflineBanner.jsx
│   │   │   │   └── StatusBadge.jsx
│   │   │   ├── public/
│   │   │   │   ├── AboutSection.jsx
│   │   │   │   ├── ActivitiesSection.jsx
│   │   │   │   ├── BackgroundDecorations.jsx
│   │   │   │   ├── ContactSection.jsx
│   │   │   │   ├── Footer.jsx
│   │   │   │   ├── GallerySection.jsx
│   │   │   │   ├── HeroSection.jsx
│   │   │   │   ├── JoinRequestSection.jsx
│   │   │   │   ├── Login.jsx
│   │   │   │   ├── Navbar.jsx
│   │   │   │   ├── PartnersSection.jsx
│   │   │   │   ├── PressSection.jsx
│   │   │   │   ├── PublicFooter.jsx
│   │   │   │   ├── PublicNavbar.jsx
│   │   │   │   ├── QuoteSection.jsx
│   │   │   │   └── TeamSection.jsx
│   │   │   ├── volunteer/
│   │   │   │   ├── VolunteerDashboard.jsx
│   │   │   │   ├── VolunteerHeader.jsx
│   │   │   │   ├── VolunteerInfoBar.jsx
│   │   │   │   ├── VolunteerLayout.jsx
│   │   │   │   ├── VolunteerLogin.jsx
│   │   │   │   ├── VolunteerNavCard.jsx
│   │   │   │   ├── VolunteerProfile.jsx
│   │   │   │   ├── VolunteerReportCard.jsx
│   │   │   │   ├── VolunteerReportForm.jsx
│   │   │   │   ├── VolunteerReportsHistory.jsx
│   │   │   │   ├── VolunteerTaskCard.jsx
│   │   │   │   └── VolunteerTasks.jsx
│   │   │   ├── ProtectedRoute.jsx
│   │   │   ├── PublicAutoLogout.jsx
│   │   │   └── RequireReauth.jsx
```

## Services

```text
│   │   ├── services/
│   │   │   ├── adminTasksService.js
│   │   │   ├── allowedUsersService.js
│   │   │   ├── authService.js
│   │   │   ├── elderlyContactsService.js
│   │   │   ├── elderlyService.js
│   │   │   ├── financialService.js
│   │   │   ├── imagesService.js
│   │   │   ├── imageStoragePolicy.js
│   │   │   ├── joinRequestService.js
│   │   │   ├── joinRequestsService.js
│   │   │   ├── linkService.js
│   │   │   ├── notificationsService.js
│   │   │   ├── organizationsService.js
│   │   │   ├── parliamentsService.js
│   │   │   ├── profileUpdateRequestsService.js
│   │   │   ├── projectsService.js
│   │   │   ├── reportsService.js
│   │   │   ├── settingsService.js
│   │   │   ├── siteContentService.js
│   │   │   ├── tasksService.js
│   │   │   ├── telemetry.js
│   │   │   ├── userService.js
│   │   │   ├── usersService.js
│   │   │   ├── volunteerNotificationsService.js
│   │   │   ├── volunteerReportPolicy.js
│   │   │   └── volunteersService.js
```

## Hooks

```text
│   │   ├── hooks/
│   │   │   ├── useAreasAndNeighborhoods.js
│   │   │   ├── useCurrentVolunteer.js
│   │   │   ├── useDebouncedValue.js
│   │   │   ├── useFirestorePagination.js
│   │   │   ├── useSettingsCategories.js
│   │   │   └── useSiteContent.js
```

## Utilities

```text
│   │   ├── utils/
│   │   │   ├── appCheckDebug.js
│   │   │   ├── bulkOperations.js
│   │   │   ├── categorySettings.js
│   │   │   ├── elderlyFormModel.js
│   │   │   ├── errorPolicy.js
│   │   │   ├── firestoreBulk.js
│   │   │   ├── firestoreSearch.js
│   │   │   ├── operationId.js
│   │   │   ├── perf02Records.js
│   │   │   ├── projectParticipantStats.js
│   │   │   ├── projectReportModel.js
│   │   │   ├── safePrint.js
│   │   │   ├── sanitize.js
│   │   │   └── validation.js
```

## Styles

```text
│   │   ├── styles/
│   │   │   ├── admin.css
│   │   │   ├── Login.css
│   │   │   ├── public.css
│   │   │   ├── site-content-admin.css
│   │   │   └── volunteer.css
```

## Context, Data and Assets

```text
│   │   ├── context/
│   │   │   └── AuthContext.jsx
│   │   ├── data/
│   │   │   └── activities.js
│   │   ├── assets/
│   │   ├── App.css
│   │   ├── App.jsx
│   │   ├── firebase-test.js
│   │   ├── main.jsx
│   │   ├── firebase.js
│   │   └── index.css
│   │
```

## Cloud Functions

```text
│   ├── functions/
│   │   ├── src/
│   │   │   ├── elderlyMutationCore.js
│   │   │   ├── inviteUserCore.js
│   │   │   ├── joinRequestCore.js
│   │   │   └── locationSettingsCore.js
│   │   ├── index.js
│   │   ├── package.json
│   │   └── package-lock.json
```

## Automated Tests

```text
│   ├── tests/
│   │   ├── category-settings.test.mjs
│   │   ├── db-01.firebase.test.mjs
│   │   ├── db-01.unit.test.mjs
│   │   ├── db-03.firebase.test.mjs
│   │   ├── db-03.unit.test.mjs
│   │   ├── db-04.firebase.test.mjs
│   │   ├── db-04.unit.test.mjs
│   │   ├── elderly-validation-location.test.mjs
│   │   ├── media-public-copy.test.mjs
│   │   ├── project-reports.test.mjs
│   │   ├── reliability.firebase.test.mjs
│   │   ├── reliability.hosting.test.mjs
│   │   ├── reliability.react.mjs
│   │   ├── reliability.unit.test.mjs
│   │   ├── scalability.bulk.test.mjs
│   │   ├── scalability.firestore.test.mjs
│   │   ├── sec-01.rules.test.mjs
│   │   ├── sec-03.rules.test.mjs
│   │   ├── sec-04.rules.test.mjs
│   │   ├── sec-06.test.mjs
│   │   ├── sec-07.rules.test.mjs
│   │   ├── sec-08.rules.test.mjs
│   │   └── sec-09.test.mjs
```

## Maintenance Scripts

```text
│   ├── scripts/
│   │   ├── db-03-backfill-expires-at.mjs
│   │   ├── db-04-query-matrix.mjs
│   │   ├── optimize-perf-04-images.py
│   │   ├── perf-05-backfill-search-fields.mjs
│   │   ├── run-db-01-tests.mjs
│   │   ├── run-db-03-tests.mjs
│   │   ├── run-db-04-tests.mjs
│   │   ├── run-perf-02-tests.mjs
│   │   ├── run-perf-03-tests.mjs
│   │   ├── run-perf-04-tests.mjs
│   │   ├── run-perf-05-tests.mjs
│   │   ├── run-perf-06-tests.mjs
│   │   ├── run-reliability-tests.mjs
│   │   ├── run-scalability-tests.mjs
│   │   ├── run-sec-01-tests.mjs
│   │   ├── run-sec-03-tests.mjs
│   │   ├── run-sec-04-tests.mjs
│   │   ├── run-sec-06-tests.mjs
│   │   ├── run-sec-07-tests.mjs
│   │   ├── run-sec-08-tests.mjs
│   │   ├── run-sec-09-tests.mjs
│   │   ├── sec-01-migrate-users.mjs
│   │   ├── sec-03-migrate-images.mjs
│   │   ├── sec-04-reconcile-reports.mjs
│   │   └── serve-dist.mjs
```

## Frontend Configuration

```text
│   ├── public/
│   ├── firebase.json
│   ├── firestore.rules
│   ├── storage.rules
│   ├── firestore.indexes.json
│   ├── storage.cors.json
│   ├── vite.config.js
│   ├── index.html
│   ├── .env.example
│   ├── .firebaserc
│   ├── .gitignore
│   ├── bun.lock
│   ├── package-lock.json
│   ├── package.json
│   └── README.md
│
├── package.json
└── README.md
```


## Frontend Components

The interface starts from the main files responsible for loading the application, routes, and authentication:

- `main.jsx` initializes the React application and authentication provider.
- `App.jsx` defines the public website, administration portal, and volunteer portal routes.
- `ProtectedRoute.jsx` prevents protected pages from being opened through ordinary navigation without appropriate permission.
- `AuthContext.jsx` follows the sign-in state and user role.
- Administration and volunteer layouts provide the shared structure for each portal.

Protection inside React organizes the user experience and navigation, while protection of the data itself is applied through Firebase services, access rules, and server-side operations.

## Service Layer

Data-reading and modification operations are grouped inside `frontend/src/services`.

The purpose of this layer is to:

- Keep Firebase interaction away from presentation components.
- Reuse data operations on more than one screen.
- Standardize error handling and validation.
- Simplify maintenance and testing.

When adding a new feature, it is preferable to place data-access logic inside an appropriate service, then call it from the page or component instead of writing Firebase queries directly inside the interface.

## Firebase Connection

The Firebase configuration file initializes project services using local environment variables.

The services used are:

- Authentication.
- Firestore.
- Storage.
- Functions.
- Hosting.
- App Check

Environment values must be kept in the local file only and must not be uploaded to GitHub.

## Data Flow

```mermaid
flowchart LR
  U["Visitor / Volunteer / Administrator"] --> R["React Router and Interfaces"]
  R --> A["Firebase Authentication"]
  R --> S["Application Services"]
  S --> F["Cloud Firestore"]
  S --> ST["Cloud Storage"]
  S --> CF["Cloud Functions"]
  CF --> FA["Firebase Admin SDK"]
  FA --> F
  FA --> A
  F --> RULES["Firestore Rules"]
  ST --> SRULES["Storage Rules"]
```

### Diagram Explanation

1. The user interacts with the React interfaces.
2. React Router manages navigation between pages.
3. Authentication verifies the user’s identity.
4. The interfaces call the service layer.
5. Services interact with Firestore or Storage.
6. Sensitive operations pass through Cloud Functions.
7. Server-side functions use the Firebase Admin SDK to perform permitted operations.
8. Firestore and Storage rules protect direct access to data and files.

## Server-Side Operations

Cloud Functions are used for operations that should not be performed directly from the browser, such as:

- Receiving some public requests with validation.
- Creating or inviting users.
- Performing sensitive administrative modifications.
- Updating some system settings in a protected manner.

When modifying cloud functions:

- Test the change locally.
- Review identity and permission checks.
- Do not send sensitive data to runtime logs.
- Deploy only the function that changed whenever possible.
- Test the operation from the interface after deployment.

## Data and File Rules

The project depends on:

- Firestore rules to control reading and writing data.
- Storage rules to control access to images and files.
- Firestore indexes to support some queries.
- Firebase settings for operation and deployment.

Rules and indexes must be reviewed when adding queries or new data types. Protection must not be weakened merely to solve a temporary error.

## Runtime Requirements

Before running the project locally, confirm the availability of:

- Git.
- Node.js and npm.
- Firebase CLI when deployment is needed.
- Access to the GitHub repository.
- Appropriate access to the Firebase project.
- The local environment file.

## Download the Project

```powershell
git clone https://github.com/jce-kehila-2026/kehila2026-Mitchabrim.git
cd kehila2026-Mitchabrim
```

## Install Dependencies

Install the frontend packages:

```powershell
npm.cmd install --prefix frontend
```

Install the cloud-function packages:

```powershell
npm.cmd install --prefix frontend/functions
```

## Configure the Environment

Create the local environment file from the example:

```powershell
Copy-Item frontend/.env.example frontend/.env.local
```

Obtain the values from the party responsible for Firebase through a secure channel and place them in the local file only.

Do not upload `.env.local` to GitHub.

## Run Locally

From the repository root:

```powershell
npm.cmd --prefix frontend run dev
```

Vite displays the local address in the terminal after successful startup.

## Production Build

```powershell
npm.cmd --prefix frontend run build
```

The command creates the production version in the frontend build directory.

## Preview the Build

```powershell
npm.cmd --prefix frontend run preview
```

Preview is used to inspect the production build locally before deployment.

## Deployment

The website is hosted on Firebase Hosting:

<https://mitchabrim-jce2026.web.app/>

### Before Deployment

1. Review modified files.
2. Test the affected feature locally.
3. Create a production build.
4. Confirm the correct Firebase project.
5. Deploy only the changed resource.
6. Test the live website afterward.

### Deploying the Website

```powershell
cd frontend
npx.cmd firebase-tools deploy --only hosting --project mitchabrim-jce2026
```

A successful local build does not prove that production was deployed correctly.

## Hosting, Domain, and Costs

### Hosting

- Current hosting uses **Firebase Hosting**.
- Current website: <https://mitchabrim-jce2026.web.app/>
- No custom domain is currently documented.
- If a custom domain is added later, it must be owned by the organization, with the registrar and renewal responsibility documented.

### Billing

#### Responsible Institutional Account

The account responsible for project management and billing after handover is `mitchabrimjerusalem@gmail.com`.

- The billing account belongs to the organization.
- The associated payment method is a credit card.
- There have been no actual monthly costs so far.
- The organization is responsible for monitoring billing and usage.

Firebase services may generate costs when the free quota is exceeded:

- Firebase Hosting.
- Cloud Firestore.
- Cloud Storage.
- Cloud Functions.
- Data transfer.

Usage must be reviewed in Firebase Console before expanding resources or enabling additional services.

- The current Firebase plan is **Blaze**.
- Billing is currently enabled through the **Google Cloud Free Trial**.
- There have been no actual monthly costs so far.
- After the trial credit expires or free limits are exceeded, usage-based charges may begin.

### External Services

The project uses **UserWay** to improve accessibility.

- The service is currently used under the free plan.
- It currently has no monthly cost.
- No other paid external service is documented in the project.

This section must be updated if the UserWay plan changes or a paid external service is added later.

## Tests and Quality

The project contains tests related to several areas, including:

- Logic units.
- Access rules.
- Performance.
- Reliability.
- Some server-side operations.

Before merging an important change:

- Run the related tests.
- Create the production build.
- Inspect the affected functions manually.
- Review error and warning messages.


## Adding a New Page

When adding a new page:

1. Create the page in the appropriate section: public, administrator, or volunteer.
2. Add the route in the React Router configuration.
3. Use the shared layout for the section.
4. Apply appropriate protection if the page is not public.
5. Put data operations in the service layer.
6. Add the link to navigation when needed.
7. Test the page with the appropriate user type.

## Adding a Data Service

When a new type of data must be handled:

1. Create or update an appropriate file inside `src/services`.
2. Group read, create, update, and delete operations there.
3. Add validation and error handling.
4. Call the service from the component or page.
5. Review required access rules and indexes.
6. Test the operation using different accounts.

## Maintenance Guidelines

- Test changes locally before deployment.
- Do not modify production data without review.
- Back up data before major changes.
- Never commit environment files or keys.
- Review permissions before sensitive work.
- Update documentation when architecture or operation changes.
- Review errors after deployment.
- Monitor build size when adding large libraries.
- Do not delete files or services before confirming they are unused.
- Do not treat a successful local build as proof that production matches.

## Technical Notes

- The project mainly relies on React components and functions.
- The project does not currently use TypeScript.
- Some server-side operations exist inside Cloud Functions.
- Data logic should be kept away from presentation components whenever possible.
- This file must be updated when the folder structure or operating tools change.
