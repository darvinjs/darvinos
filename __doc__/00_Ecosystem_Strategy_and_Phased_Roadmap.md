# DarvinOS Ecosystem Strategy and Phased Roadmap

**Date:** 21 November 2026  
**Purpose:** Establish the vision, product boundaries, operating principles, and delivery sequence for the DarvinOS ecosystem.

> **DarvinOS is an open-source browser OS at the center of an extensible app ecosystem. People and organizations use it for everyday work; contributors extend it with apps; shared computing services use the browser effectively while servers preserve durable records and coordination. Enterprise business processes and agents build on this foundation.**

This document set defines the intended product and the evidence required to deliver it. Feature availability, device support, operating commitments, and commercial claims must match tested releases.

## 1. Document map

| Document | Its responsibility | Primary readers |
| --- | --- | --- |
| **00 — Ecosystem Strategy and Phased Roadmap** | Connect the whole ecosystem, define its principles, and sequence investment and delivery | Founders, product leaders, contributors, and partners |
| [01 — DarvinOS Browser OS](./01_DarvinOS_Browser_OS.md) | Define the desktop, files, everyday apps, browser/server responsibilities, teams, administration, and deployment | Product, design, platform, and operations teams |
| [02 — Community and App Ecosystem](./02_Community_and_App_Ecosystem.md) | Define open-source participation, app creation, SDKs, the App Center, publisher governance, and community growth | Maintainers, app publishers, community leaders, and partners |
| [03 — Local AI and Shared Intelligence](./03_Local_AI_and_Shared_Intelligence.md) | Define the local AI app, reusable intelligence services, model lifecycle, processing placement, and cost measurement | App teams, platform teams, administrators, and AI specialists |
| [04 — Enterprise Business Apps and Agents](./04_Enterprise_Business_Apps_and_Agents.md) | Define prepared company workspaces, domain configuration, app cooperation, business processes, and controlled agents | Enterprise product teams, organizational owners, and solution partners |

The parent document owns the phase definitions and ecosystem boundaries. The supporting documents own the detailed requirements in their areas. Together they form one strategy; no application-level document should redefine the OS around its own department or use case.

## 2. Vision and mission

### 2.1 Vision

Give people and organizations an accessible place to do their work through the browser, with useful apps, shared services, and control over their environment. Let the ecosystem grow through independent contribution rather than requiring one company to build every tool.

### 2.2 Mission

Build a dependable open-source browser OS that makes everyday professional applications easy to access, install, operate, and manage. Use available device capabilities efficiently, preserve durable work on the designated server, and enable approved apps to cooperate as organizational needs become more sophisticated.

### 2.3 The central promise

A user should be able to enter one workspace, find the apps relevant to their work, create and recover files, communicate with colleagues, and receive assistance without managing infrastructure or repeatedly rebuilding context.

An administrator should be able to onboard people, organize teams, control app installation and permissions, and understand resource use.

A contributor should be able to build an app using documented services and distribute it through an accountable process without modifying the OS core.

An enterprise should be able to assemble its working environment from those apps, configure its own domain rules, and connect routine processes while retaining authority over decisions and data.

## 3. One ecosystem, two major parts

### 3.1 The foundation: DarvinOS and its app environment

The foundation provides the browser OS, essential everyday apps, team administration, open-source project, App Center, and shared computing services. It must be useful to individuals and teams before advanced business automation is introduced.

Documents, spreadsheets, notes, tasks, communication, and an AI assistant are applications inside this environment. Their users are primarily nontechnical professionals. A coding assistant, terminal, full development environment, or software-engineering suite is not part of the initial end-user proposition.

Developer tooling is nevertheless necessary for contributors to create those nontechnical apps. The SDK, app manifest, examples, test environment, and publishing tools are platform infrastructure, not a change in the initial customer audience.

### 3.2 The enterprise extension: connected business operations

The enterprise extension combines apps, authorized context, rules, responsibilities, and agents into configured business processes. A company supplies its domain requirements and chooses its apps; DarvinOS supplies the common environment and controlled execution services.

Customer management, service operations, procurement, finance preparation, and specialist processes belong in business apps and solution bundles. They should be able to evolve independently of the desktop and be supplied by DarvinOS, customers, or outside publishers.

The enterprise layer is an extension of the same ecosystem. It is not a separate incompatible platform, and it must not force every ordinary user into a process-management product.

## 4. How the ecosystem fits together

| Element | What it provides | How it connects |
| --- | --- | --- |
| **DarvinOS core** | Desktop, launcher, windows, identity, files, settings, notifications, and resource controls | Gives every compatible app a consistent environment |
| **App Center** | Discovery, publisher identity, installation, permissions, updates, private distribution, and removal | Connects users and organizations with first-party and contributor apps |
| **Everyday apps** | Documents, Sheets, Notes, Tasks, Team Chat, and later selected communication tools | Use common file, identity, permission, and interface services |
| **Local AI app** | A conversational workspace using approved models and authorized context | Makes shared intelligence accessible directly to users |
| **Shared intelligence service** | Model preparation, execution placement, quotas, progress, and capability updates | Lets other apps use AI without building separate infrastructure |
| **Community and publishers** | Core improvements, documentation, apps, integrations, and domain solutions | Extend the ecosystem through documented contribution and release paths |
| **Business apps and bundles** | Domain records, rules, templates, workflows, and specialist behavior | Cooperate through declared actions, events, and scoped context |
| **Organization administration** | Membership, teams, approved apps, budgets, data policies, and deployment choices | Determines what each person and app may access or do |
| **Coordination services and agents** | Durable jobs, bounded task delegation, review, and handovers | Carry approved work between apps with human oversight |

The AI app is one application, not another OS. Its reusable processing service belongs to the platform. A user may open the AI app directly; a document or spreadsheet app may request the same capability within its own interface. Neither path gives the model access to all workspace data.

## 5. Principles that govern every design

### 5.1 Use the browser as an active computing environment

The browser should render interfaces, apply edits, calculate supported formulas, prepare previews, validate ordinary inputs, and execute suitable AI tasks. The server should not receive work merely because the product is accessed through a URL.

Placement depends on supported capability, policy, quality, reliability, and total cost. Maximizing useful browser work does not mean forcing every computation onto an underpowered device. The desktop must remain responsive and useful when optional local AI is unavailable.

### 5.2 Preserve durable work on the designated server

The normal organizational file path is server-backed. A file created in an app receives an authoritative record through the shared storage service. Browser editing provides responsive interaction, while synchronization preserves the committed work.

A local pending change is not a completed server save. The interface must distinguish work being created, locally retained work awaiting synchronization, acknowledged saved work, and conflicts or failures. Returning from another device should recover the last committed state, not imply access to changes that never synchronized.

The authoritative server may be operated by DarvinOS, by the organization, or through an approved connected system. Browser caches and downloaded model packages remain disposable; clearing them must not erase already synchronized business records.

### 5.3 Keep ordinary work simple

People should not need to choose runtimes, coordinate agents, or configure infrastructure to write a note or open a spreadsheet. Install useful apps with understandable permissions and defaults. Expose advanced configuration when the user needs it.

### 5.4 Make openness operational

Publish the core platform and SDK under selected recognized open-source licenses, with build instructions, contribution guidance, and a reproducible self-hosting path. Openness includes usable documentation and maintainable releases, not source visibility alone.

Open-source platform rights, third-party app rights, model licenses, and hosted-service terms remain distinct. Select the licenses before public distribution and confirm compatibility with the chosen dependencies.

### 5.5 Keep apps independent and interoperable

Apps own their domain behavior and use shared services through explicit contracts. First-party apps should exercise the same supported interfaces offered to contributors. Shared installation does not create shared unrestricted data access.

### 5.6 Make automation accountable

Routine work can proceed within approved scope. Consequential actions require the applicable authorization and review. Agents cannot create new permissions, reinterpret an expired approval, or assume that a visible button is safe to press.

### 5.7 Validate value rather than assume it

The existence of an OS interface, an app catalog, or local AI does not establish superiority. Demonstrate usability, maintained apps, dependable data handling, efficient execution, and useful outcomes on representative devices.

## 6. The everyday app environment

The initial first-party portfolio should cover a coherent set of ordinary work. Deliver it incrementally, beginning with the smallest complete set that proves the workspace and storage contracts.

| App family | Intended everyday value | Delivery approach |
| --- | --- | --- |
| Documents | Write, format, save, share, and export business documents | Begin with clearly supported formats and editing features |
| Sheets | Organize tables, calculate, sort, chart, and export structured information | Exact calculations use deterministic software; publish formula and format limits |
| Notes | Capture and organize short information quickly | Preserve editable records and useful search |
| Tasks | Track personal or team work with owners, dates, and status | Establish simple task management before general process automation |
| Team Chat | Communicate in permitted conversations or channels with file references | Validate delivery, membership, history, retention, and moderation |
| Email and Meetings | Extend communication within the same workspace | Add after account, media, delivery, and operational dependencies are proven |
| Local AI | Draft, summarize, explain, and extract from authorized material | Add through the qualified local AI app and shared service |

The product ambition is to let organizations perform more everyday work in DarvinOS and reduce dependence on disconnected subscriptions where functional coverage supports that decision. Migration must account for data fidelity, missing features, integrations, user habits, and support. Broad replacement claims should follow evidence rather than precede it.

## 7. People and organization journeys

### 7.1 Individual journey

A person enters the workspace, opens an available app, creates work, sees its save status, and finds it on return. They can discover additional apps, inspect requested access, and remove an app while retaining their documents under the stated data policy.

### 7.2 Team journey

An owner creates an organization and teams, assigns roles, and selects approved apps. New members sign in to a prepared environment. Team files and communications use consistent membership and permissions; personal files remain distinct.

### 7.3 Contributor journey

A contributor reads the documentation, builds from a template, tests the app contract, creates a private preview, and submits an appropriate release. A maintained app can gain users without privileged core access. Contributions to the OS itself follow a separate maintainership and code-review process.

### 7.4 Enterprise journey

An organization selects compatible business apps, configures its vocabulary, sources, workflows, and approval rules, and assigns the resulting environment to teams. Apps can exchange authorized context and agents can prepare or advance routine steps. Users see their work and decisions, not the orchestration machinery.

## 8. Phased delivery

The ecosystem has four delivery phases within its two major parts. Technical discovery can overlap phases, but public capability claims and expansion follow evidence gates. Each phase must produce a useful result on its own.

### 8.1 Phase 1 — Browser OS and essential everyday apps

**Objective:** Establish DarvinOS as a usable open-source environment for ordinary professional work.

Deliver the desktop and home experience, identity, personal/organizational workspace context, baseline teams and roles, administrator app policy, dependable Files, an initial App Center, and a small set of everyday apps. Establish the baseline SDK, app manifest, isolated execution model, source release, contribution documentation, and reference self-hosted deployment.

The first acceptance loop is: sign in → install or enable an approved app → create a file → receive a confirmed server save → close and return → open the same committed work → share within scope → update or remove the app safely.

Include an ordinary user, an administrator, and a self-hosting operator in evaluation. Verify app isolation, save-state accuracy, conflict and recovery behavior, onboarding/offboarding, and the ability to build and restore the documented deployment.

**Exit evidence:** Ordinary work is usable, files are recoverable, membership and app controls work, and the environment can be operated from its published instructions. A polished empty desktop does not pass this gate.

### 8.2 Phase 2 — Community distribution and local AI

**Objective:** Extend the useful OS through independent apps and a practical local AI capability.

Broaden curated contribution, catalog review, private distribution, publisher support, and app release management. Deliver the local AI app and the shared capability service, including device qualification, approved downloads, model cache management, explicit remote policies, and resource controls.

Prove that an independent contributor can build and maintain an app using documented APIs. Demonstrate local inference after first setup, return-session readiness, recovery after cache eviction, and a supported app using the shared service without an overlapping private model infrastructure.

**Exit evidence:** Contributors can extend the platform, users can manage app access, and local AI produces useful results with acceptable desktop responsiveness and full cost. Local inference must be measured rather than inferred from a marketing label.

### 8.3 Phase 3 — Connected business apps and bounded agents

**Objective:** Let apps cooperate in useful business processes with less manual coordination.

Introduce versioned action and event contracts, scoped context handovers, durable jobs, process configuration, an approval/exception inbox, and bounded agent tasks. Begin with a connected outcome involving two or a few apps, rather than a complete enterprise suite.

Compare the connected process with the current workflow and a simpler non-agent approach. Test revoked permissions, changed records, declined approvals, interrupted actions, duplicate prevention, and budgets. Prefer declared app actions; a constrained browser interaction adapter is an optional tool for eligible flows, not general authority over the browser or host computer.

**Exit evidence:** The process reduces total human effort while preserving quality, informed approval, and recovery. Independent apps cooperate without shell changes or unrestricted data access.

### 8.4 Phase 4 — Repeatable domain enterprise deployments

**Objective:** Make the environment reusable across organizations with domain-specific requirements and sustainable support.

Provide maintained solution bundles, more advanced provisioning and administration, selected integrations, deployment hardening, operational reporting, and partner support. Company rules and domain behavior remain in applications and configuration.

Prove a second organizational deployment without substantial reinvention. Test user lifecycle, upgrade and migration, data export, business continuity, support ownership, and the cost of adaptation. Expand into another domain only with appropriate specialist validation.

**Exit evidence:** Organizations repeatedly adopt, operate, and update the configured environment with bounded implementation effort, retained use, and credible economics.

## 9. Platform and application ownership

| Area | Accountable owner | Required coordination |
| --- | --- | --- |
| Shell and common services | Platform maintainers | App compatibility, accessibility, security, and operations |
| Everyday first-party apps | App maintainers | Shared SDK and published service contracts |
| Community apps | Identified publishers | Catalog policy, support, compatibility, and incident response |
| Organization configuration | Authorized administrators and process owners | Source authority, app grants, business reviewers, and retention |
| Shared AI | Intelligence service maintainers | Model rights, app needs, device tests, privacy, and resource limits |
| Business outcomes | Organizational owners and qualified reviewers | Acceptance criteria and consequential decisions |
| Deployment operations | Hosting operator and stated service partners | Backups, upgrades, monitoring, recovery, and capacity |

A small team can hold multiple roles, but every responsibility needs an owner. Avoid leaving incidents between the platform, app publisher, and customer without a clear support route.

## 10. Adoption, community, and marketing

### 10.1 Reasons to adopt and stay

DarvinOS should earn preference through the experience and capabilities that accumulate around its common platform. Individual features can be reproduced; the strategic investment is in making the whole environment useful, dependable, adaptable, and maintainable.

| Source of value | What improves with sustained execution | Evidence of preference |
| --- | --- | --- |
| Coherent everyday work | Familiar apps, common files, predictable permissions, and reliable administration | Users complete work with less setup and return voluntarily |
| Efficient computing | Qualified task routing, device knowledge, reusable packages, and measured operating costs | Accepted outcomes use less total cost or effort under relevant conditions |
| Independent app supply | Documented interfaces, maintained publishers, and a reachable user community | Contributors ship useful apps without privileged assistance |
| Configurable business cooperation | Reusable app contracts, tested process bundles, and practical approval patterns | Another organization adapts a process with limited custom engineering |
| Trust and operational control | Open code, portable records, clear hosting choices, and dependable maintenance | Organizations adopt and retain the environment with understood responsibilities |

These advantages require evidence and continued investment. Community size does not automatically create a useful ecosystem, and customer data should not be treated as a freely available training asset. Retention should come from useful work and dependable service while preserving an effective exit path.

### 10.2 Product-led entry

Lead with a working environment and a complete everyday task. A short demonstration should show app use, a confirmed save, return to work, and transparent permissions. Offer accessible documentation and a safe sample workspace where practical.

### 10.3 Open-source growth

Publish usable releases, clear installation steps, a contribution path, and a small backlog of valuable improvements. Encourage documentation, localization, accessibility, testing, and app creation alongside core code contributions. Recruit a few contributors around observed user needs before treating catalog size as success.

### 10.4 Team adoption

Use a bounded team deployment with a named owner, clear app coverage, and migration/export expectations. Start where the everyday suite is sufficient, then expand according to repeat use and customer demand. A company should not need advanced agents or custom training to obtain value from the OS.

### 10.5 Enterprise adoption

Introduce business bundles through a specific process owner and an accepted-outcome measure. Demonstrate configuration, access, and recovery with representative records before expanding scope. Record implementation and support effort rather than hiding them in a custom pilot.

### 10.6 Honest positioning

Market DarvinOS as an open-source browser OS with extensible apps and efficient shared services. Describe tested capabilities, hosting choices, and limits. Do not claim zero infrastructure cost, universal offline operation, automatic token elimination, unrestricted agent control, or complete replacement of established suites without evidence.

## 11. Commercial and operational sustainability

Open-source availability is a commitment. Managed hosting, support, deployment assistance, partner services, and transparent resource plans can support the project commercially. The exact packaging should follow operating costs and customer demand.

Maintain a reproducible community deployment. Make required external services visible. Self-hosting transfers operational responsibility; it does not eliminate storage, bandwidth, backup, security, maintenance, or support expense.

Decide the payer for each resource: user, workspace, or publisher. Show applicable limits and charges before use. App pricing, platform subscriptions, and external-service consumption should be distinguishable. A future marketplace must address publisher payments, support, refunds, and retirement before commercial distribution expands.

Model operating costs per active workspace and app. For business use, measure cost per accepted outcome including setup, review, rework, integration, endpoint impact, distribution, server resources, and support. Avoid counting saved labor twice.

## 12. Evidence and success measures

| Strategic promise | Primary evidence |
| --- | --- |
| Easy access | New users complete useful work without coaching or infrastructure knowledge |
| Dependable OS | Correct launch, save, return, update, removal, and recovery behavior |
| Effective browser use | Responsive interaction, efficient local work, bounded resource use, and measured network/server demand |
| Useful app ecosystem | Retained use of maintained apps and successful independent contribution |
| Organizational control | Correct roles, installation policy, file access, offboarding, and resource limits |
| Practical local AI | Accepted outputs, local completion rate, first/warm readiness, review effort, and full cost |
| Connected enterprise work | Lower coordination effort, reliable handovers, informed approvals, and accepted outcomes |
| Repeatability | Another organization can adopt the solution with limited custom engineering and support |
| Sustainable growth | Retained users, responsive publishers, viable operating costs, and credible purchase intent |

Choose task-specific thresholds before evaluation. Report conditions, exceptions, failures, and assistance needed. Page speed, repository stars, model token rate, and app counts are useful diagnostics but do not independently establish customer value.

## 13. Investment boundaries and decisions

Prioritize the reusable foundation and a small maintained app portfolio. Reuse suitable libraries and engines after architecture and rights review. A proprietary inference engine, broad native bridge, full development environment, or complete office-suite replacement is a separate investment requiring evidence.

Before the first public release, settle the core and SDK licenses, source dependencies, support baseline, initial hosting arrangement, app-isolation contract, resource payer, and minimum app set. Before public catalog expansion, settle publisher review and maintenance responsibilities. Before enterprise automation, settle action contracts, approval authority, recovery, and measurable acceptance criteria.

The durable strategic objective is a coherent ecosystem: a useful OS at the center, independent applications around it, efficient computing beneath it, and configurable organizational work above it.
