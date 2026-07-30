# Permissions and Security

This page explains how to manage user permissions and access to services connected to the project after handover. It is intended for the organization or the developer responsible for operating and maintaining the system.

It does not include internal details about the code or protection rules, and it contains no passwords, keys, or sensitive information.

## User Types in the System

The system supports three main user types:

### Administrator

An administrator has permission to manage the system, content, and operational data, including:

- Managing senior citizen information.
- Managing volunteers and groups.
- Managing projects and activities.
- Reviewing reports and tasks.
- Managing website content.
- Managing users and available settings.

Administrator permission should only be granted to staff members who actually need it.

### Volunteer

A volunteer can access their portal and the functions associated with their account, including:

- Viewing assigned tasks.
- Submitting reports.
- Reviewing previous reports.
- Requesting an update to their information.

A volunteer should not be able to access the administration portal or other volunteers’ data.

### Visitor

A visitor can access public content only, such as the introduction, activities, partners, gallery, and join-request form.

A visitor does not need an account and cannot access administrative areas.

## Managing User Accounts

When creating or modifying an account in the system:

- Create a separate account for every person.
- Select the correct user type.
- Grant only the permission the user needs.
- Confirm that the account is active before delivering it.
- Ask the user to change the initial password.
- Disable the account when its owner stops working or volunteering.
- Do not reuse an old account for a new person.
- Do not share one administrator account among several staff members.

It is preferable to review the account list periodically to confirm that no unused accounts or unnecessary permissions remain.

## Difference Between Website and Service Permissions

User permissions inside the website differ from permissions for managing the project’s technical services.

- **Website permissions** determine what a user can see and do inside the platform.
- **GitHub and Firebase permissions** determine who can manage the code, hosting, data, and technical services.

Having an administrator account inside the website does not mean that its owner can manage GitHub or Firebase. Similarly, having Firebase access does not automatically grant an administrator account inside the website.

The two types must be managed separately.

## Managing GitHub Access

The GitHub repository contains the code, documentation, and change history.

Repository:

<https://github.com/jce-kehila-2026/kehila2026-Mitchabrim>

When adding a new developer:

- Add them using their personal or institutional account.
- Grant the access level appropriate for their work.
- Do not use a shared account among developers.
- Review changes before merging them into the main branch.
- Remove the developer’s access when their role ends.
- Keep the README and Wiki updated when operation or maintenance changes.

The following must not be uploaded to GitHub:

- Local environment files.
- Passwords.
- Private keys.
- Account sign-in details.
- Database copies.
- Real data that does not need to be in the repository.

## Managing Firebase Access

The project uses Firebase for authentication, data, storage, hosting, and cloud functions.

The institutional account responsible after handover is `mitchabrimjerusalem@gmail.com`. It must have the appropriate administrative permissions on Firebase, GitHub, and services connected to the project.

When adding a developer or technical staff member:

- Use a separate account for each person.
- Grant the minimum access level sufficient for their work.
- Do not share a Firebase account among several people.
- Review the people who have access periodically.
- Remove access when it is no longer needed.
- Ensure that an institutional account belonging to the organization has the appropriate administrative permissions.

Before making important Firebase changes:

- Confirm that the correct project is selected.
- Review the impact of the change.
- Test the change locally whenever possible.
- Take a backup before modifying important data.
- Verify the website and affected functions after deployment.

## Passwords

To protect accounts:

- Use strong passwords that are not used for other services.
- Do not send passwords in public messages or groups.
- Do not save passwords inside project files.
- Change the initial password after the first sign-in.
- Change a password when it is suspected that another person obtained it.
- Do not share the administrator account among staff members.
- Sign out when using a shared device.

## Environment Files and Keys

The project requires local configuration to run some services.

Handle it as follows:

- Store values in the local environment file only.
- Do not upload the environment file to GitHub.
- Do not place real values in the README or Wiki.
- Use the example file only to explain the names of required settings.
- Transfer values to the developer through a secure channel.
- Change keys when exposure is suspected.
- Remove the previous developer’s access when their responsibility ends.

## Handling Data

The system contains operational data belonging to the organization, beneficiaries, and volunteers, so it must be handled carefully.

- Do not copy production data to personal devices without a need.
- Do not use real data for testing when test data can be used.
- Do not share files or images containing personal information through insecure channels.
- Verify a person’s identity before granting access to data.
- Do not delete important data without review or a backup.
- Do not publish screenshots containing personal information in public documentation.
- Use the administrative account only when administrative operations are needed.

## Images and Files

When uploading or managing images:

- Confirm that the image is suitable for publication.
- Do not publish a private image on the public website without approval.
- Review the file’s visibility level before saving.
- Delete unnecessary files after confirming they are not used.
- Do not use public storage for sensitive documents.
- Do not share private links with unauthorized people.

## Reviewing Permissions

Permissions should be reviewed in the following cases:

- A new staff member or developer joins.
- A staff member, volunteer, or developer leaves.
- A user’s responsibilities change.
- The technical support period ends.
- Unauthorized access is suspected.
- The institutional email changes.
- Project-management responsibility is transferred to another person.

The review includes:

- Administrator accounts inside the website.
- Inactive volunteer accounts.
- People who have access to GitHub.
- People who have access to Firebase.
- External services connected to the project.

## When the Responsible Developer Changes

When maintenance responsibility moves from one developer to another:

- Add the new developer using a separate account.
- Grant only the required permissions.
- Provide operating configuration through a secure channel.
- Confirm that they can run the project locally.
- Confirm that they understand deployment and maintenance.
- After the transition is complete, remove or reduce the previous developer’s permissions.
- Change keys or passwords they could access when necessary.

## Handling a Suspected Security Problem

When a password or key leak or unauthorized access is suspected:

1. Change the affected password or key.
2. Disable the suspicious account.
3. Review the people who have permissions.
4. Inspect recent changes on GitHub and Firebase.
5. Verify the data or files that may have been affected.
6. Document what happened and the action taken.
7. Test the system after applying the changes.

Do not publish details of the incident or affected data on public Wiki pages.

## Basic Rules

- Every person has a separate account.
- Every user receives the minimum permission they need.
- Passwords are not shared.
- Secrets are not uploaded to GitHub.
- Real keys are not placed in documentation.
- Unnecessary accounts and permissions are removed.
- Permissions are reviewed periodically.
- Test data is used for testing.
- A backup is taken before major changes.
- This page is updated when account or service-management procedures change.
