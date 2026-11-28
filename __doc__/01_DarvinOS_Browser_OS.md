# DarvinOS Browser OS and Everyday Workspace

**Date:** 21 November 2026  
**Purpose:** Define the foundation of the DarvinOS ecosystem: an open-source browser OS for everyday professional work, designed to use the device efficiently while preserving dependable shared services and server-backed records.

**Related documents:** [Ecosystem strategy and phased roadmap](./00_Ecosystem_Strategy_and_Phased_Roadmap.md), [Community and app ecosystem](./02_Community_and_App_Ecosystem.md), [Local AI and shared intelligence](./03_Local_AI_and_Shared_Intelligence.md), and [Enterprise business apps and agents](./04_Enterprise_Business_Apps_and_Agents.md).

## 1. Purpose and product promise

DarvinOS is the central environment in which individuals and organizations use applications, manage files, organize teams, and control access to shared computing services. People enter through a browser and receive a coherent workspace rather than a collection of unrelated websites.

The foundation must be useful for ordinary work before advanced AI or business automation is enabled. Users should be able to write a document, maintain a spreadsheet, capture a note, manage tasks, and communicate with a team through apps that share predictable navigation, identity, file handling, and permissions.

DarvinOS is open source. The core platform should be available for inspection, contribution, and deployment under published licensing terms, with documented builds and installation procedures. Managed hosting and paid support can make adoption easier without making the source or essential platform behavior inaccessible. Third-party app licenses, model licenses, and hosted-service terms remain separate and must be visible.

The central design principle is **use browser and device capabilities wherever they deliver responsive, efficient, dependable work; use the server for durable shared authority and the capabilities that require it**. This principle applies to ordinary apps as well as AI. File persistence on a server does not require every edit, calculation, layout operation, or AI request to be processed there.

This document defines intended product behavior and delivery requirements. Release claims must follow demonstrated functionality, supported-device testing, and operational readiness.

## 2. Product boundary

### 2.1 A browser OS

DarvinOS provides a desktop and application environment within the user’s existing browser and operating system. Its responsibilities include the shell, windows, launcher, files, accounts, teams, app lifecycle, permissions, notifications, and resource visibility.

It does not promise a replacement hardware kernel, unrestricted host-device access, arbitrary native executable support, or continuous local processing after the browser closes. Supported web applications are the initial app model. Installing DarvinOS as a standalone web experience, where supported, is separate from installing an application inside its App Center.

### 2.2 Apps above the platform

Documents, Sheets, Notes, Tasks, Team Chat, Email, and the local AI assistant are apps. They use common services but retain their own interfaces, domain behavior, release cycles, and support ownership. Business applications and industry-specific workflows also sit above the platform.

The OS should avoid embedding department-specific assumptions in its core. A company can configure an app for its work without changing the desktop or creating a company-specific fork of the OS.

### 2.3 Initial audience

The initial environment serves nontechnical professional users. Coding assistants, terminals, integrated development environments, and software-engineering workflows are outside the initial user-facing app scope.

A contributor SDK, app registration, documentation, and publishing tools are nevertheless necessary platform infrastructure. They enable other people to build ordinary applications for DarvinOS; they do not make software development the initial customer use case.

## 3. Browser and server responsibilities

### 3.1 Placement principles

Processing location is an explicit design choice for each operation. Prefer local execution when it gives acceptable quality, responsiveness, privacy characteristics, and full cost on a supported device. Use server execution when persistence, shared coordination, scale, device constraints, or policy requires it.

| Work | Browser/device responsibility | Server responsibility |
| --- | --- | --- |
| Interface | Render windows, editors, navigation, previews, and interaction feedback | Deliver approved application resources and configuration |
| Document editing | Apply edits, layout text, maintain local undo, and prepare changes | Store durable versions, enforce access, and coordinate shared updates |
| Spreadsheet work | Execute supported calculations, formatting, sorting, and visualization | Persist workbook state and handle approved shared or large workloads |
| Files | Display folders, prepare uploads, cache permitted working data | Maintain authoritative metadata, content, access, retention, and recovery |
| Collaboration | Present messages, presence, and shared editing state | Coordinate participants, delivery, history, and membership |
| AI | Run approved local models on qualified devices | Distribute packages, manage policy, and execute approved remote work |
| Jobs | Run bounded interactive tasks and report progress | Maintain durable jobs that must outlive a browser session |
| Administration | Display controls and validate form input | Enforce identity, permissions, quotas, entitlement, and audit records |

A locally displayed result is not automatically authoritative. Permission checks, shared ownership changes, and consequential commitments must be validated by the responsible server or connected system.

### 3.2 Efficient use of the device

The platform should keep navigation responsive while apps work. Schedule expensive tasks, limit concurrency, support cancellation, and prevent one busy app from making every other app unusable. Download and cache approved resources for reuse where feasible. Load app capabilities when needed rather than requiring every user to prepare every installed app at sign-in.

Browser storage and execution boundaries must be respected. Shared caches across independently hosted apps cannot be assumed. The architecture should validate which resources can be reused within its supported arrangement and report the actual download, memory, and storage costs.

Efficiency is measured through complete work: startup, processing, synchronization, recovery, endpoint impact, and user correction. Moving computation to a device is not a saving if it creates excessive waiting, repeated downloads, or hardware pressure.

### 3.3 Durable save semantics

When a user creates a file online, DarvinOS should create its authoritative server record and persist content through the shared file service. Editing can begin in the browser while that operation completes, but the interface must distinguish a local draft from a confirmed server save.

| Visible state | Meaning |
| --- | --- |
| Creating | The file is being established; durable creation is not yet confirmed |
| Saved on this device; sync pending | Changes are locally retained within the stated storage limits and await server confirmation |
| Saving | A synchronization operation is in progress |
| Saved | The intended server or authoritative repository has acknowledged the relevant version |
| Needs attention | A conflict, access change, quota limit, or failure prevents a dependable save |

Never show “Saved” merely because content exists in memory. If server creation fails, retain recoverable local work when possible, explain the issue, and offer retry or export. Offline creation uses a clearly marked pending record that is reconciled when authorized connectivity returns.

## 4. The everyday experience

### 4.1 Entry and workspace selection

Users sign in and enter a personal or organizational workspace. The active workspace, ownership context, and connection state must be clear. A home screen provides recent work, pinned apps, notifications, and useful next actions. A desktop view supports users who prefer multiple app windows.

Onboarding asks only for information needed to begin. Administrative setup and advanced configuration should not obstruct a new member opening an assigned app. Device qualification for optional AI can occur when that capability is first requested.

### 4.2 Desktop and window management

Provide a consistent launcher, dock or taskbar, window focus, movement, resizing, minimizing, maximizing, and closing. App identity should remain visible. Keyboard navigation and accessible controls are requirements, not later decoration.

Restore useful session context where allowed without replaying past actions. Reopening a window must not resend a message, rerun a chargeable job, or recommit a record. Closing an app with unsaved or pending work must make the consequence clear and offer an appropriate recovery path.

### 4.3 Search and notifications

Start with search across installed apps and authorized files. Apps may later contribute searchable records through a scoped contract. Search results must respect current access, including in previews and snippets.

Notifications should distinguish information, action required, and failure. Routine progress belongs in an activity view rather than repeated interruptions. Users should reach the relevant app, file, or approval directly and control ordinary notification preferences.

### 4.4 Resource and activity view

Expose meaningful status for running apps, active jobs, storage, downloads, synchronization, and resource limits. Users should be able to stop eligible work and understand why a task is waiting. Administrators need aggregate usage and policy visibility without automatic access to private content.

### 4.5 Usability standard

A new user should complete the basic loop without training: sign in, open an app, create work, save it, close it, and find it again. Assess smoothness through observed task success, interaction delay, focus behavior, and recovery—not appearance alone.

## 5. Files and work continuity

### 5.1 File service

Files is a system app over a shared service. Its initial scope includes folders, listing and search, open/save dialogs, upload/download, rename, move, copy, sharing, trash/restore, and clear quota reporting. App-specific formats should expose their supported open and export paths.

Each record carries an identity, owner or workspace, content type, version, permissions, timestamps, and retention treatment. An app can receive access to a specific file through the platform without receiving the user’s entire storage.

### 5.2 Ownership and app data

Distinguish user-owned documents, organization-owned documents, private app data, and caches. Removing an app must not unexpectedly remove documents the user owns. Files that require the removed app should remain discoverable, with an export or replacement-app path where available.

Personal data and organizational data need clear boundaries. Team membership alone must not expose personal files. Organizational retention and ownership rules should be stated before users begin creating work in that context.

### 5.3 Synchronization and conflicts

Use version-aware updates and identify conflicts explicitly. Apps should preserve both recoverable contributions where appropriate rather than silently overwriting newer work. Real-time collaboration, where provided, requires a tested consistency and conflict model; autosave alone is not collaborative editing.

After reconnection, recheck permissions and reconcile pending changes. A user who lost access while offline may need an export or owner-assisted resolution, but must not silently overwrite the shared record.

### 5.4 Recovery and portability

Test browser restart, cache eviction, interrupted upload, server failure, quota exhaustion, device loss, and accidental deletion. Establish backup and restore procedures for authoritative records. Publish what users and operators can recover and within which retention boundaries.

Provide export in useful supported formats and explain fidelity limits. Compatibility with complex office formats, macros, embedded media, and specialist features must be tested before advertised. A file that opens is not necessarily a file that round-trips without loss.

## 6. Everyday app portfolio

The platform should seed enough first-party apps to create everyday value and demonstrate its interfaces. These apps should use the supported SDK rather than hidden privileges unavailable to contributors.

| App | Initial useful capability | Scope discipline |
| --- | --- | --- |
| Documents | Writing, essential formatting, open/save, export, and permitted sharing | Advanced layout and format fidelity require separate evaluation |
| Sheets | Structured tables, selected formulas, sorting, formatting, charts, and export | Publish supported calculations and formats; exact work uses deterministic computation |
| Notes | Fast capture, organization, search, and linking to permitted files | Notes remain editable records independent of AI memory |
| Tasks | Personal/team tasks, owners, due dates, status, and notifications | Basic task management precedes a general business-process engine |
| Team Chat | Channels or conversations, membership, message history, and file references | Administration, delivery, retention, and abuse handling must be dependable |
| Email | Connection to approved mail services and a clear reading/composition experience | Delivery, threading, attachments, and account security need dedicated validation |
| Meetings | Joining and hosting supported communication sessions | Media quality, device permissions, reliability, and resource costs need dedicated validation |
| Local AI assistant | Conversational assistance using approved local capability and authorized context | Delivered through the shared intelligence service and its device/policy limits |

Phase 1 should choose a small, cohesive set from Documents, Sheets, Notes, Tasks, and Team Chat. Email and Meetings can be added after their operational dependencies are proven. The local AI app enters the broader Phase 2 capability release, with feasibility work allowed earlier.

The aim is a credible path for organizations to adopt DarvinOS for more daily work. Migration from an existing collaboration suite must be earned through useful functions, data portability, reliability, and support. Full parity with a mature suite is not a launch promise.

## 7. Users, teams, and administration

### 7.1 Membership model

Define account identity, workspace membership, team membership, ownership, and guest access separately. A practical initial role model includes owner, administrator, member, and guest, with explicit capabilities rather than ambiguous titles.

An individual may belong to more than one workspace. Switching between them must not carry over another workspace’s app credentials, search results, pending actions, or private context.

### 7.2 App policies

Administrators decide which apps are approved, which users or teams may install them, and which are assigned by default. Policies can permit self-service within an approved catalog, require approval for selected apps, or restrict installation to administrators.

Installation, entitlement, and access are different decisions. An installed app may still require a scoped grant for a file or service. A paid entitlement does not grant permission to read organizational records.

### 7.3 Member lifecycle

Support invitation, onboarding, role change, suspension, removal, and transfer or retention of organization-owned work. Onboarding should place the user in the correct workspace with their assigned apps and relevant settings. Offboarding must revoke new server access and cancel or reassess delegated jobs.

Local copies on an offline or unmanaged device have limits that should be explained. The platform cannot guarantee immediate remote deletion or revocation without contact with that device.

### 7.4 Administrative visibility

Provide member and app inventories, granted access, resource budgets, relevant audit events, and service health. Administrator access to user content must be deliberate and governed, not an unexplained consequence of owning the subscription.

Advanced identity federation, detailed retention programs, and large-scale provisioning can enter enterprise expansion. Baseline membership, app policy, and data ownership are Phase 1 responsibilities.

## 8. App runtime and lifecycle

### 8.1 App contract

Each integrated app declares its identity, publisher, release, entry point, compatible platform version, file types, permissions, storage needs, network dependencies, supported offline behavior, and support contact. Apps with AI or automation declare those capabilities and their resource expectations.

The initial runtime should isolate apps and mediate privileged services. The implementation must validate communication origins, file handles, service requests, and resource boundaries. A visual window around a website is not evidence of platform integration or safe containment.

### 8.2 Install, update, and remove

The App Center explains purpose, compatibility, publisher, permissions, price or resource charges, and support. Installation establishes scope, entitlement, grants, and required resources. Launch creates an app instance in the selected workspace.

Updates must account for compatibility, new permissions, and data migrations. Material permission expansion requires review. Support staged rollout and recovery for approved releases; reversing code does not necessarily reverse migrated data.

Uninstall revokes the app’s grants and removes its execution entry. Explain retained documents, private data, dependencies, and export/delete choices. An app withdrawal needs an orderly recovery route for affected users.

### 8.3 Integration tiers

A registered external link, an embedded hosted app, and a fully integrated app have different capabilities. Label them accurately. Full file access, offline use, shared intelligence, and agent control require the corresponding supported contracts and permissions.

Private organizational apps use the same core isolation and lifecycle requirements as public catalog apps. Private distribution is not a bypass for security or compatibility.

## 9. Open-source and deployment requirements

### 9.1 Open-source foundation

Publish the core source, dependency information, build instructions, contributor guidance, release notes, and the selected open-source license. License and trademark rules should distinguish the project, an official release, a community deployment, and a commercial managed service.

The platform should remain deployable without hidden dependencies that contradict its stated self-hosting scope. Any externally hosted feature, optional provider, or paid operational service must be identified. The licensing and service boundaries for each app and model remain explicit.

### 9.2 Deployment options

| Route | Intended experience | Operator responsibility |
| --- | --- | --- |
| Community self-hosted | Deploy the documented core and compatible apps under the published license | Installation, certificates, security updates, backups, monitoring, and capacity |
| Managed service | Accessible sign-up and workspace use with operated infrastructure | DarvinOS operator maintains the stated service and support commitments |
| Organization-controlled deployment | Organization-selected hosting, identity, policies, and approved services | Responsibilities divided explicitly between customer and service provider |

Use one reference deployment to establish reproducibility and recovery before promising multiple supported environments. Self-hosting is part of the platform commitment; enterprise operational guarantees require a separate, tested service offer.

### 9.3 Operations and upgrades

Define deployment configuration, secrets handling, monitoring, backup verification, restore procedures, and upgrade order. Keep app, platform, and model versions identifiable. Publish support windows and migration instructions. Operational simplicity is measured by a new operator successfully installing, updating, and restoring the system using the documentation.

## 10. Security and data responsibility

Apply least-privilege access to app services and records, enforce important checks outside the browser interface, and isolate workspaces. Model output, retrieved documents, and third-party app messages cannot grant permissions or change policies.

Protect persisted sensitive data with an appropriate storage and key policy. Use transport protection, secure session handling, and clear sign-out behavior. Shared computers need a reliable way to clear permitted local working data and end access without deleting durable organizational work.

Separate operational telemetry from document content and AI prompts. Define collection purpose, retention, access, and opt-out where applicable. Local processing, synchronization, cross-app sharing, remote inference, and training are distinct data decisions.

Test a compromised app, malicious content, revoked access, cross-workspace leakage, resource exhaustion, and unsafe update requests. Open source improves inspectability; it does not replace security engineering, testing, maintenance, or a response process.

The platform governs its application boundary. It cannot guarantee control over the host OS, malicious browser extensions, physical screen capture, or every user-managed device.

## 11. Delivery and acceptance

### 11.1 Phase 1: OS and essential everyday work

Deliver the shell, personal/organization context, baseline identity and app policy, dependable files, a small set of useful apps, documented source deployment, and a baseline SDK. Prove install, launch, create, save, reopen, share within scope, update, remove, and recover. Include an ordinary user, an administrator, and an operator in evaluation.

### 11.2 Phase 2: Community distribution and local AI

Broaden the catalog and contributor lifecycle while adding the local AI app and shared intelligence service. The desktop must remain responsive under AI load. Non-AI users should not need to download a model. Verify that contributors can integrate without privileged core-team assistance.

### 11.3 Phase 3: Connected business apps and agents

Use stable app interfaces for shared context, actions, events, approvals, and bounded coordination. Preserve basic app usability for users who do not enable automation. Detailed business rules belong in apps and solution configuration.

### 11.4 Phase 4: Repeatable domain enterprise deployment

Expand provisioning, governance, app bundles, domain configuration, and support after recurring deployments demonstrate workable economics and reliability. Discovery may overlap phases; release claims depend on the relevant evidence gates.

### 11.5 Acceptance measures

| Area | Required evidence |
| --- | --- |
| Everyday usability | New users complete the create/save/reopen loop and find their work without coaching |
| Browser efficiency | Responsive interaction under representative app loads; measured memory, network, and endpoint impact |
| Persistence | Correct save-state reporting; no silent loss or overwrite in tested failure and conflict scenarios |
| App lifecycle | Correct installation scope, update permissions, migration, withdrawal, and removal behavior |
| Team administration | Accurate onboarding, app assignment, access changes, and ownership handling during offboarding |
| Interoperability foundation | Apps use common file and identity contracts without unrestricted data access |
| Deployment | An independent operator can build, deploy, update, back up, and restore the reference environment |
| Sustainability | Hosting, support, app maintenance, and user effort measured per active workspace and useful outcome |

Publish supported devices, tested workload conditions, format support, and material limitations. Choose measurable thresholds before release evaluation and report failures as well as averages. The foundation is ready to expand when it consistently supports ordinary work, preserves user data, respects organizational boundaries, and gives independent apps a dependable place to run.
