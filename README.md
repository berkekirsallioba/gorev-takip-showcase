# Görev Takip

### ERP-integrated task coordination for on-premises teams

Görev Takip connects day-to-day work with the company and user context of an existing Wolvox ERP environment. A responsive web workspace brings assignments, subtasks, deadlines, recurring work and task history together, and reminders reach people in the browser, on their phone and on the Windows desktop.

**C# / .NET 10 · ASP.NET Core · React 19 · TypeScript · Firebird · Microsoft SQL Server**

**Current version: 1.4.0 (January 2027)**

![Overview page with open work by person and deadline, synthetic data](assets/screenshots/dashboard-desktop.png)

> Documentation-only showcase. The images show version 1.4.0 running locally on a throwaway database filled with invented data. Names, companies, tasks and metrics are fabricated for presentation; they are not customer records or production screenshots. The application's Turkish interface is preserved.

## Business Problem

Operational work often spans an ERP system, informal messages and individual reminders. Teams need a clear answer to who owns a task, when it is due, what changed and whether follow-up is still required. Introducing another tool should not require moving the existing ERP database or losing company-specific access boundaries.

## Solution

Görev Takip adds a task-oriented workspace alongside the existing ERP environment. Users work within a selected company and period, while server-side rules determine which records and actions they may access. The application runs on the customer's own server, keeps its own task data and does not treat ERP business tables as general-purpose task storage.

## Main Capabilities

| Area | Implemented scope |
| --- | --- |
| Task lifecycle | Create, edit, complete, reopen, cancel and transfer tasks; deleted tasks can be restored by an administrator. |
| Subtasks | Split a task into parts with their own owner and deadline; progress is shown and the last part closes the main task. |
| List and board | A filterable task list as the main view, with saved views; a second board view by deadline or by person, with drag and drop. |
| Planning | Deadlines, planned starts, recurring work, task templates and a calendar by day, week and month. |
| Responsibility and visibility | Several assignees, watchers and administrative views, with authorization enforced by the API. |
| Year change | Earlier periods become read-only; unfinished work is carried into the new year in one guided step. |
| Reminders | One window per event in the app, notifications on the device while the app is closed, and a Windows desktop companion as a backup. |
| Collaboration | Notes, chronological history, attachments with in-page preview of pictures and PDF files, and company documents. |
| Reporting | Open work by person and deadline, and a completion report with spreadsheet export. |
| Identity and administration | ERP-aware users, administrators chosen during setup and a phone code as second factor for administrators. |
| Installation | One setup for a new installation, update, repair and removal, with a check that the chosen database fits. |

## Application Preview

### Task list

Filtering, responsibility, due dates and row-level actions stay visible. Late work, work due today and partly finished work are easy to tell apart.

![Task list with late, due and partly finished synthetic tasks](assets/screenshots/tasks-desktop.png)

### Board

The same tasks arranged by deadline. Moving a card asks for the new date; the board can also be arranged by person.

![Board of synthetic tasks in columns from late to recently finished](assets/screenshots/board-desktop.png)

### Task with subtasks

Each part has its own owner, deadline and state, next to the notes and the history of the task.

![Task page with four subtasks, notes and history using invented events](assets/screenshots/task-detail-desktop.png)

### Calendar

The calendar is another way into the same tasks; subtasks appear on their own due day.

![Monthly calendar with synthetic tasks](assets/screenshots/calendar-desktop.png)

### Reminders

A single window per event. New work, approaching deadlines and late work each have their own look.

![Window in the lower right corner announcing a newly assigned synthetic task](assets/screenshots/reminder-desktop.png)

### Performance report

![Completion report by person with invented figures](assets/screenshots/performance-desktop.png)

### On a phone

<img src="assets/screenshots/tasks-mobile.png" alt="Task list on a phone-sized screen with synthetic data" width="340" /> <img src="assets/screenshots/board-mobile.png" alt="Board on a phone-sized screen with synthetic data" width="340" />

## Technology Stack

| Layer | Technologies used |
| --- | --- |
| Backend | C#, .NET 10, ASP.NET Core, ADO.NET with provider-specific SQL |
| Frontend | React 19, TypeScript, Vite, React Router, TanStack Query, the product's own design system |
| Databases and integration | Firebird and Microsoft SQL Server; Wolvox ERP integration |
| Notifications | Web Push with a service worker, and a Windows desktop companion |
| Windows components | Windows Service hosting and a native setup program |
| Testing | xUnit, architecture tests, Vitest, Playwright, accessibility checks |
| Development quality | Pinned tools and packages, ESLint, secret scanning, automated checks on every push, installation trials on clean Windows machines |

## High-Level Architecture

- **Web client:** task screens, forms, board, calendar and reports. Query state is scoped to the selected user, company and period.
- **ASP.NET Core application:** authenticates requests, applies company and task authorization, coordinates task workflows and handles protected file access.
- **Database providers:** adapt access to the existing Firebird or SQL Server environment and application-owned task storage.
- **Windows companion:** shows desktop reminders without putting database credentials on client PCs.
- **Setup and maintenance:** controlled installation, update, repair and recovery.

This intentionally omits private schemas, queries, endpoints, infrastructure addresses and deployment configuration.

## Engineering Challenges

### Preserving the ERP boundary

The application must fit an existing business environment, not replace it. Company and period context and ERP identities have to coexist with application-owned records. Read-only historical periods and explicit integration boundaries are part of that design.

### One behaviour on two database engines

Firebird and SQL Server differ in locking, text comparison and query planning. The same rules, including Turkish letter handling and concurrent changes, are tested on both.

### Keeping authorization consistent across views

Lists, board, calendar, file access and administrative screens must agree on who can see or change a record. Frontend controls guide the user, but the API remains the authority; a hidden button is not an access-control mechanism.

### Reminding without becoming noise

Browser, phone and desktop could each announce the same event. Deliveries are coordinated by the server so that one event leads to one window, and everything less urgent stays in the notification list.

### Treating installation as part of the product

On-premises delivery includes service identity, protected configuration, certificate validation, database compatibility, backup before an update and recovery when a step fails. A successful build is not treated as evidence of a successful installation.

## Development Status

**Version 1.4.0 is released and installed.**

It has been installed without problems on two separate servers, one with Microsoft SQL Server and one with Firebird. Before that, installation, update, repair and removal were tried for both databases on clean Windows machines with invented data.

This page makes no claim about customer identity, number of users or performance. Version 1.4.0 has not had an external security audit, and its setup program does not carry a commercial code-signing certificate.

## Privacy and Source Code

Application source code is not included in this public repository. Source access is private. Customer configuration, business records, database exports, SQL/schema definitions, credentials, private keys, internal release reports and installation packages are excluded from this showcase.

See [NOTICE.md](NOTICE.md) for the presentation and confidentiality boundary.

## Developer

**Berke Kırşallıoba**

Full-Stack .NET Developer

[GitHub](https://github.com/berkekirsallioba) · [LinkedIn](https://www.linkedin.com/in/berkekirsallioba)
