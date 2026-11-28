# DarvinOS Enterprise Business Apps and Agents

**Date:** 21 November 2026  
**Purpose:** Define how organizations use the DarvinOS ecosystem to configure their working environment, connect business applications, and delegate routine work while retaining control over decisions and data.

**Related documents:** [Ecosystem strategy and roadmap](./00_Ecosystem_Strategy_and_Phased_Roadmap.md) · [Browser OS](./01_DarvinOS_Browser_OS.md) · [Community and apps](./02_Community_and_App_Ecosystem.md) · [Local AI and shared intelligence](./03_Local_AI_and_Shared_Intelligence.md)

## 1. The enterprise proposition

DarvinOS gives an organization a common browser workspace in which its people find the applications, files, context, and responsibilities relevant to their work. The enterprise layer extends that environment through installable business applications and configurable solution bundles. It connects operational steps across departments without making one department’s process part of the OS itself.

A company should be able to onboard a team member, assign the appropriate role, and provide a prepared workspace. On signing in, the person sees permitted apps, relevant work queues, authorized documents, and the company’s configured procedures. The employee should not need to assemble a collection of accounts, repeat business context in every app, or learn the platform’s internal architecture.

Apps can work independently or cooperate through declared interfaces. Agents can retrieve information, prepare outputs, check requirements, and advance authorized routine steps. People primarily observe progress, resolve genuine exceptions, and approve consequential actions. Lower human effort is a product objective to measure, not a promise of unattended correctness.

This layer serves everyday professional and operational work. It does not require coding products, a development environment, or technical work as the initial customer use case. Contributor tools remain part of the platform so that DarvinOS, partners, and internal builders can deliver useful nontechnical applications.

## 2. Responsibilities and boundaries

| Responsibility | Owner |
| --- | --- |
| Identity, workspace membership, app installation policy, files, notifications, resource limits | DarvinOS platform |
| Domain records, forms, vocabulary, calculations, and specialist review requirements | Business application |
| Selection of apps, mappings, workflow rules, responsibilities, and company templates | Organization’s solution configuration |
| Durable task coordination, scoped delegation, execution records, and common approval interfaces | Shared platform services |
| Business decisions, source authority, permission policy, and acceptance criteria | Accountable organizational owners |
| Application quality, compatibility, release maintenance, and declared behavior | App publisher and maintainer |

Business applications must use the same documented services available to community publishers. A first-party app should not need hidden access to another app’s records or a special permission bypass. This makes the enterprise offering extensible and keeps the platform independent of any particular solution.

Company-specific logic belongs in configuration where practical, and in a separately maintained app or extension when necessary. The core desktop should not acquire a new hardcoded workflow for every customer.

## 3. The prepared company workspace

### 3.1 Organizational setup

Onboarding begins with a named organization owner, a deployment choice, and a clear distinction between organizational and personal work. Identify teams, administrators, process owners, reviewers, and initial users. Establish the approved app catalog, storage authority, resource budgets, retention requirements, and permitted processing locations.

Start with a small set of working apps and a bounded operational objective. Import or connect only the records needed for that scope. Large data migrations and broad integrations should follow explicit mapping, reconciliation, and rollback plans.

### 3.2 Roles and access

| Role | Typical responsibility | Important boundary |
| --- | --- | --- |
| Organization owner | Overall accountability, ownership transfer, commercial decisions | Ownership does not erase source-specific access restrictions |
| Workspace administrator | Membership, app policy, configuration access, operational support | Administration and authority to approve business commitments are separate |
| Process owner | Defines workflow, expected outcomes, escalation, and acceptance rules | Cannot grant permissions beyond organizational policy |
| Team lead or reviewer | Reviews work within assigned business authority | Approval is limited to the relevant action and record scope |
| Member | Uses assigned apps and completes permitted work | Installation does not grant access to all company records |
| Guest or external participant | Performs a narrow, time-limited collaboration role | Receives explicit access to selected work only |
| Publisher or internal builder | Maintains app releases and declared integrations | Publishing rights do not confer access to customer production data |

Basic membership and app controls belong in the first OS phase. Later enterprise capabilities can add identity federation, delegated administration, detailed audit exports, and more advanced retention policies once the foundation is dependable.

### 3.3 User onboarding and offboarding

The administrator assigns a team and role, enables approved apps, and applies the relevant workspace configuration. The user sees plain-language setup steps, data ownership, model readiness where needed, and any remaining approvals. Default installation should minimize setup without hiding what an app can access.

When a person moves teams or leaves, update membership and grants, stop new delegated work, reassign owned tasks, and handle company records according to retention policy. Personal data and organizational data need distinct treatment. Before resuming paused work, the server must recheck current authority. An offline device cannot receive immediate revocation; cached data and offline access require explicit expiry and recovery rules.

## 4. Business applications and solution bundles

### 4.1 Application families

| Application family | Examples of useful work | Boundaries to validate |
| --- | --- | --- |
| Customer and sales operations | Account records, opportunity preparation, proposals, follow-up drafts | Prices, commitments, external outreach, and customer permissions |
| Service and project operations | Work requests, handover checklists, task ownership, progress reporting | Changes to scope, responsibilities, dates, and contractual deliverables |
| Procurement and finance preparation | Purchase requests, document extraction, policy checks, reconciliation preparation | Exact calculations and financial authorization |
| People and administration | Onboarding checklists, policy retrieval, equipment requests, internal forms | Sensitive personnel data and consequential employment decisions |
| Customer support | Case summaries, evidence retrieval, response drafts, escalation | Account access, sensitive data, and promises made to customers |
| Marketing and communications | Approved content, brand-guided drafts, campaign preparation | Unsupported claims, publication, and audience permissions |
| Sector applications | Medical administration, legal matter preparation, specialist review work | Domain evidence, qualified judgment, and applicable operating obligations |

These families describe opportunities for DarvinOS and contributors. They do not imply that the platform will initially replace every function of an established CRM, ERP, finance, or collaboration suite.

### 4.2 A solution bundle

A bundle combines compatible app versions, record mappings, forms, templates, role assignments, approval rules, integrations, and evaluation examples for a recurring business process. It should identify its owner, supported deployment conditions, required permissions, and maintenance responsibility.

For example, a professional-services bundle might connect a customer app, proposal app, documents app, tasks app, and team chat. A medical administration bundle could use different record types and review rules on the same platform. Administrative coordination does not establish suitability for diagnosis or treatment.

Bundles should remain understandable and exportable. The organization should be able to see which apps and rules produce its behavior, and replace an app where a compatible alternative exists. Portability requires tested data and configuration mappings; it should not be advertised as automatic interchangeability between unrelated products.

## 5. Configuration without routine development

### 5.1 Progressive configuration

| Level | Business-user action | Product support |
| --- | --- | --- |
| Start | Choose a useful bundle and answer focused questions | Defaults, examples, required inputs, and a sample outcome |
| Adjust | Change fields, responsibilities, conditions, templates, or approval thresholds | Forms, visual steps, explanations, and immediate validation |
| Connect | Map records and actions across approved apps | Compatible schema choices, permission review, and test data |
| Extend | Add specialized logic or a new integration | Documented extension contracts and technical support where needed |

Natural-language input can help owners express intent. A request such as “discounts above our approved limit need Finance review” should become an explicit editable condition, reviewer assignment, and approval step. The product should show representative cases before publication. Business rules must not remain ambiguous instructions hidden in a model prompt.

### 5.2 Testing and publication

Owners need a preview environment with representative, authorized examples. Tests should cover normal cases, missing inputs, threshold boundaries, conflicts, rejection, and unavailable reviewers. Show what changes and which ongoing work could be affected.

Publishing creates a versioned process configuration. New work uses the approved version. Existing work either remains pinned to its original definition or follows an explicit migration. A change in policy must not silently reinterpret an earlier approval or bypass a required reviewer.

Common changes should require no code. Specialized connectors, unusual data transformations, and advanced domain algorithms may still require engineering. Track assistance and implementation effort so a supposedly configurable product does not conceal an expanding custom-services business.

## 6. Records, shared context, and authority

### 6.1 Authoritative business information

Every relevant record needs an owner, an authoritative source, a stable identifier, a version, and an access scope. Existing CRM, document, or accounting systems can remain authoritative. DarvinOS can reference or synchronize selected information rather than require a complete migration.

An app owns its domain interpretation. The platform supplies identity, permissions, references, and exchange mechanisms. Avoid one universal schema that attempts to make every company’s customer, order, project, and sensitive record identical.

### 6.2 Context supplied to work

A task receives the permitted facts, relevant documents, approved templates, and process rules needed for its purpose. Personal preferences supplement that context without overriding company policy or accepted facts. Downstream apps receive scoped results and source references, rather than unrestricted conversation histories.

Treat generated summaries as potentially sensitive. A summary derived from restricted material does not automatically become safe for every team. Access checks apply to retrieval, resulting artifacts, handovers, exports, and retained caches.

### 6.3 Durable storage and browser work

Business records and shared process state reside in their designated durable server or connected system. Browsers perform suitable interaction, validation, calculation, retrieval over permitted working sets, and local AI processing. A draft may exist locally before synchronization, but the interface must distinguish pending work from a committed shared record.

Offline preparation can continue within the declared policy. Final shared updates must check current permissions and source versions when connectivity returns. Conflicts should be visible and resolvable, not silently settled by overwriting another person’s work.

## 7. App-to-app cooperation

### 7.1 Declared contracts

An integrated app publishes the actions and events it supports, their inputs and outputs, record types, expected side effects, failure states, and compatibility versions. Actions should identify whether they only read, prepare a draft, change an internal record, or make an external commitment.

The receiving app validates requests rather than trust the sender’s claims. Entitlement, installation, organizational membership, record access, and action approval are distinct checks.

### 7.2 The handshake

A request identifies the requesting app and user, active workspace, target app, intended action, input references and versions, output expectations, applicable limits, and approval evidence. The platform validates authority and compatibility before dispatch. The target returns a structured result, source provenance where applicable, and an explicit completion or exception state.

Record the relationship between inputs, approval, and effect. If a source or proposed action changes materially, reevaluate the request. A granted integration scope should be independently revocable without deleting the apps or user files.

### 7.3 Integration reliability

For each connector, define duplicate prevention, retry behavior, timeouts, partial success, and reconciliation. If a server is unsure whether an external action completed, it must investigate the recorded result or external state before retrying. Closing an app window cannot be treated as proof that the business operation stopped.

Prefer declared APIs and actions for repeatable business work. A linked website remains useful as an app entry, but does not automatically provide the structured access and reliability needed for orchestration.

## 8. Agents within the organization

### 8.1 Capabilities and authority

Agents are bounded workers using approved models and tools within configured processes. A worker might retrieve evidence, extract specified fields, prepare a proposal, identify missing requirements, or draft a handover. Deterministic tools handle exact calculations, permission checks, and authoritative state transitions.

Each task must specify:

- The objective and expected output.
- Input records, source versions, and allowed context.
- Permitted tools, app actions, and access scope.
- Acceptance checks and the responsible process owner.
- Execution location, resource budget, time limit, and retry limit.
- Approval boundaries and the route for exceptions.

Subtasks inherit equal or narrower authority. Agents cannot grant themselves access, remove approval steps, change policies, or create unrestricted workers. Model-generated plans must be validated against the approved process before execution.

### 8.2 Choosing the method

Use a simple rule or tool when it solves the task reliably. Use one worker when one worker is sufficient. Add parallel or specialized agents only when measured quality, latency, or human-effort gains justify their cost. Multiple agents do not require multiple full model packages, and a modest device should not be expected to run unlimited workers concurrently.

The shared intelligence service handles approved model selection, device qualification, placement, quotas, and progress. The app supplies its task requirements and remains accountable for its output. The detailed execution and learning approach is defined in [Local AI and Shared Intelligence](./03_Local_AI_and_Shared_Intelligence.md).

### 8.3 Browser interaction

Agents can operate supported interfaces inside DarvinOS through explicit capabilities and constrained UI adapters where needed. The browser does not give them unrestricted access to other origins, the underlying computer, or every application screen. Cross-origin isolation and missing action interfaces can prevent direct control.

Use visual interaction only for a bounded, tested flow with permitted targets, action limits, evidence capture, and confirmation of the resulting state. Stop on unexpected pages, ambiguous controls, new permissions, or uncertain outcomes. Do not bypass an app’s approval rules because a button is visible. A self-hosted environment controls deployment choices; it does not automatically make every UI action safe or deterministic.

The proposition is native, controlled assistance within the organization’s approved environment. It does not require an external general-purpose assistant subscription, and it does not promise identical capabilities to every external browser agent.

### 8.4 Coordinating different agents

A configured process may assign different responsibilities to several workers while one durable coordinator tracks dependencies, permissions, and progress. These responsibilities can use a shared model service; they do not require one separately trained model per department.

| Responsibility | Contribution to the process | Completion requirement |
| --- | --- | --- |
| Coordinator | Select the approved process, assemble bounded tasks, track dependencies, and route exceptions | The next step is allowed by the configured process and has the required inputs |
| Context worker | Retrieve permitted records and identify relevant evidence | Sources, versions, and access scope are recorded; missing facts remain visible |
| Task worker | Prepare a document, extract fields, or perform another declared app operation | Output satisfies the app contract and stays within delegated authority |
| Validation worker or exact tool | Check required fields, calculations, source support, and process conditions | Defined checks pass or produce a specific issue for resolution |
| Handover worker | Deliver the approved result and permitted context to the next app or team | The receiving app acknowledges the expected result without a duplicate effect |

Execute independent preparation tasks in parallel only within resource limits. Run dependent steps after their prerequisites are accepted. Workers exchange structured outputs and references through the platform, with only the context needed for the receiving task.

The coordinator gathers compatible results, checks the current source versions, and presents one coherent decision when human approval is required. An AI validation worker can help identify problems; it cannot grant business authority or replace a required qualified reviewer. A failed prerequisite pauses affected downstream work while unrelated approved work may continue.

The user can give an outcome once and observe the process. The system asks again when a material fact, permission, or decision is missing, rather than requiring the user to move content manually between workers.

## 9. Human oversight with minimal interruption

The main experience should show what is running, waiting, completed, or requiring a decision. Routine progress remains observable without producing a notification for every worker action. Users can inspect supporting evidence, edit work, pause a process, or cancel permitted tasks.

An approval package should show the proposed output or action, recipient or target, material changes, source evidence, relevant cost or commitment, and remaining concerns. The reviewer can approve, edit, reject, or request revision. A brief approval card must not conceal information required for an informed decision.

Already authorized preparatory work should proceed without repeated questions. Missing facts, conflicts, exceeded limits, and decisions beyond delegated authority should produce one focused exception request explaining what is needed to continue.

| Operating mode | What proceeds | Human involvement |
| --- | --- | --- |
| Preparation | Retrieve, calculate, draft, and validate within an approved task | Observe progress and review the prepared result |
| Delegated routine execution | Perform specifically preauthorized internal actions within configured limits | Observe an activity record; intervene when desired |
| Approval required | Prepare a consequential action and its exact proposed effect | Approve, edit, or reject before execution |
| Exception | Preserve completed work and pause the affected step | Resolve the missing fact, conflict, or authority boundary |

Process owners configure these modes by action, role, and threshold. Offer batched review when it preserves enough detail to assess each action. Measure prompts and active human minutes alongside outcome quality so reduced interruption remains a concrete product requirement.

Approval is bound to the applicable content, target, record version, and scope. Silence is never approval. Reminders and escalation follow a configured owner policy; expiry leaves the action unexecuted. A material edit after approval requires the relevant checks and, where appropriate, renewed approval.

For consequential financial, legal, employment, clinical, or external-commitment decisions, qualified human judgment remains part of the process. Agent review can support that judgment but cannot establish correctness by agreement among models.

## 10. Durable orchestration and recovery

The server retains process state, task ownership, dependencies, approvals, execution identifiers, and audit history. A browser can perform local tasks, but closure or suspension may interrupt them. Checkpoint and resume where supported, or use a previously permitted server path. Never migrate local-only content to a remote model silently.

Define states such as queued, running, awaiting approval, awaiting input, paused, failed, cancelled, and completed. Completion requires verified acceptance of the expected output or effect. A successful model response is not enough.

Bound retries, replanning, elapsed time, tool calls, and spending. Stop loops that repeat the same failure without new evidence. Cancellation stops new dispatch and attempts to interrupt active work; actions already committed may need reversal or a compensating action. Clearly distinguish a reversible preparation step from an irreversible effect.

Track application, process, connector, and model versions separately. Rolling back code does not reverse a database migration or retract a sent communication. Define backup, reconciliation, and recovery procedures for each affected resource before release.

## 11. Illustrative connected process

Consider a services company handling an approved customer request:

| Step | App and automated preparation | Human decision |
| --- | --- | --- |
| Capture request | Customer app records the request and links approved account information | Resolve genuinely missing requirements |
| Prepare proposal | Documents app combines the service catalog, permitted context, and a proposal template; local AI drafts suitable language | Review scope, terms, and unsupported statements |
| Check figures | Spreadsheet or calculation service validates amounts and discount rules | Finance approves exceptions outside delegated thresholds |
| Prepare communication | Email app prepares the exact recipient, attachments, and message | Authorized user approves the external commitment |
| Handover | Tasks app receives approved deliverables, owners, and dates; team chat receives a permitted status notification | Operations resolves ownership or scheduling exceptions |
| Track completion | Work apps update shared status through declared events | People address exceptions and approve defined milestones |

The source of prices and terms remains authoritative. A changed quote after approval triggers revalidation. A network timeout after sending requires reconciliation before retrying. Sales does not receive unrelated personnel or finance records, and Operations receives only the information required for delivery.

The company can begin with drafts and controlled exports, then enable approved integrations. It should not need all six steps or all apps to obtain value. This example establishes requirements for cooperation; it is not a commitment to build every listed application at launch.

## 12. Deployment, integration, and portability

Support organization-controlled deployment as part of the open-source direction, with a documented responsibility model. An organization or hosting provider must own backups, upgrades, monitoring, availability, security patches, recovery testing, and capacity. Self-hosting does not eliminate operating cost or guarantee that all connected services remain on that server.

For each integration and AI service, document its location, data movement, credentials, retention, and support owner. Customer policies may permit selected external services or require specific work to stay local or within controlled infrastructure. Configuration must make that distinction enforceable.

Coexist with incumbent tools through scoped connectors, import/export, and clearly designated systems of record. Replacement should follow validated functional coverage, migration fidelity, user adoption, and support capacity. Define export formats and include relevant attachments, record relationships, permissions metadata where portable, and process configuration.

Before customer exit or app retirement, provide a tested path to recover business records and understand the remaining dependencies. Exportability is a product capability to verify, not merely a download button.

## 13. Learning, change control, and economics

Personal preferences and project memory should remain editable. Company improvements may change templates, retrieval, tools, configuration, or trained adaptations. Training requires eligible examples, explicit rights, central evaluation, and an approved release; ordinary synchronization and agent traces are not automatic training permission. Cross-company learning requires separate authorization.

Measure cost per accepted end-to-end outcome. Include setup, configuration, integrations, local device impact, downloads, server processing, storage, orchestration calls, retries, human review, support, and allocated learning costs. A cheap draft that creates expensive review or downstream correction is not an economical outcome.

Track customer-specific engineering separately from reusable product development. Price substantial integration, dedicated hosting, or specialist support transparently. Do not assume unlimited custom configuration or training can be absorbed into a low-cost subscription.

## 14. Phased delivery and evidence

| Ecosystem phase | Enterprise-related work | Required evidence |
| --- | --- | --- |
| Phase 1 — Browser OS and essential apps | Basic organizations, roles, app installation policy, durable files, and baseline app contracts | Users can work within correct access boundaries and administrators can onboard/offboard them |
| Phase 2 — Community and local AI | Approved publisher apps, private distribution, local AI app and shared services | Apps use documented interfaces and useful AI with controlled data movement and cost |
| Phase 3 — Connected business apps and agents | One connected process, versioned contracts, simple configuration, bounded delegation, approvals and recovery | Lower total human effort with accepted outcomes, reliable handovers, and no permission bypass |
| Phase 4 — Repeatable domain enterprise deployments | Reusable sector bundles, advanced administration, selected integrations and deployment support | Another organization adopts the solution with bounded adaptation effort and sustainable support |

Discovery can overlap phases, but release decisions depend on evidence. Do not postpone basic access control until enterprise expansion, and do not make advanced agents a prerequisite for ordinary OS use.

Measure configuration success without developer assistance, task completion, source accuracy, handover delay, correction effort, active human minutes, avoidable prompts, review quality, resource cost, and repeat use. Test revoked access, stale sources, incompatible app updates, conflicting edits, declined or expired approvals, browser closure, connector outages, uncertain external actions, and exhausted budgets.

Choose a focused process with an accountable owner and reviewers on both sides of a handover. Agree on acceptance thresholds before evaluation. Expand when connected work is useful, comprehensible, recoverable, and economical. The enterprise ecosystem succeeds when organizations can configure their way of working and delegate routine coordination without losing control of the work.
