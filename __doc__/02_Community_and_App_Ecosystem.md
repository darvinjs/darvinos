# DarvinOS Community and App Ecosystem

**Date:** 21 November 2026  
**Purpose:** Define how people contribute to DarvinOS, build applications, distribute them through the App Center, and sustain a useful ecosystem for individuals and organizations.

**Related documents:** [Ecosystem strategy and phased roadmap](./00_Ecosystem_Strategy_and_Phased_Roadmap.md) · [DarvinOS browser OS](./01_DarvinOS_Browser_OS.md) · [Local AI and shared intelligence](./03_Local_AI_and_Shared_Intelligence.md) · [Enterprise business apps and agents](./04_Enterprise_Business_Apps_and_Agents.md)

## 1. Ecosystem purpose

DarvinOS should grow through useful applications and shared contribution. The platform provides the browser workspace, identity, files, permissions, and computing services. App creators use those foundations to deliver everyday tools and specialist solutions. Users and organizations choose what to install, while administrators control the available catalog and access within their workspaces.

The early app audience is nontechnical professional work: documents, spreadsheets, notes, tasks, communication, and related business needs. Contributor tools are necessary to make those apps possible, but a general coding environment or developer productivity suite is not an initial end-user product.

DarvinOS must offer value before a large community exists. A small set of dependable first-party apps establishes that value and demonstrates the platform contract. Independent contributors then extend coverage. Success is a growing supply of maintained apps that people return to, rather than a large directory of unfinished projects.

## 2. Open-source commitment

### 2.1 What will be open

DarvinOS commits to publishing the browser OS platform and its SDK as open-source software. The core repository should include the source and instructions needed to build, test, run, and operate the published platform. Documentation, sample apps, contribution guidance, and a usable self-hosting path are part of that commitment.

The project must choose and publish appropriate recognized open-source licenses before accepting public contributions or distributing a public release. The exact license selection remains a decision to resolve against the intended architecture, dependencies, contribution model, and commercial approach. Source visibility without clear reuse rights is not a sufficient implementation of the commitment.

The public core should include the services required for its advertised ordinary use. Any separately operated service, optional paid capability, or third-party dependency must be identified clearly. Self-hosters need to know which functions they can operate themselves, which require external providers, and what work remains their responsibility.

### 2.2 Platform, SDK, and app rights

Platform code, SDK code, documentation, reference apps, third-party apps, model packages, and visual assets require separately recorded rights where their licenses differ. Publishing an app in the App Center must not imply that DarvinOS owns its source or that the app uses the platform’s source license.

The intended catalog can accommodate open-source community apps and, where the selected licenses and distribution terms permit, proprietary or commercial apps. This compatibility must be resolved explicitly before publishers rely on it. The project should not promise that every proprietary app structure is compatible with an undecided platform license.

First-party reference apps should favor open-source publication so contributors can learn from complete working examples. Each listing must state the relevant app license and source availability. An open-source app can still use a paid external service; that dependency and its payer must be visible.

### 2.3 Contributor rights and independence

Contribution terms should explain ownership, the rights granted to the project, and how third-party material is handled. Contributors must identify borrowed code, data, media, and dependencies rather than assume that publicly available material is reusable.

Branding and official distribution rules should be separate from code licensing. A self-hosted or modified deployment must be able to describe its relationship to the project accurately without implying official support. User files and organization data remain subject to their own ownership and access rules; open platform code does not make business content public.

## 3. Two contribution paths

| Path | What the contributor changes | How it reaches users |
| --- | --- | --- |
| Platform contribution | Shell behavior, shared services, SDK, documentation, accessibility, tests, translations, and operational tooling | Reviewed changes enter a maintained platform release |
| Application contribution | An app, integration, app template, or solution bundle using supported platform interfaces | A publisher releases it privately or submits it to the App Center |

These paths should have different review criteria and release lifecycles. A useful app should not require a pull request into the OS. A core security fix should not wait for marketplace publication. Community members should also be able to contribute through usability feedback, reproducible bug reports, documentation, localization, and support triage.

Platform maintainers protect the reliability of shared services. App publishers own their domain behavior, release quality, and user support. The platform team can maintain first-party apps while following the same documented app contract that independent publishers use.

## 4. Community governance and maintenance

### 4.1 Responsibilities

| Role | Responsibility |
| --- | --- |
| Project stewards | Product boundaries, governance policy, release priorities, and long-term project continuity |
| Component maintainers | Review changes, maintain compatibility, triage issues, and own release quality for their components |
| Security maintainers | Receive private reports, coordinate investigation, and manage security releases |
| App publishers | Maintain app functionality, disclosures, compatibility, and support channels |
| Catalog reviewers | Assess submissions and updates against published catalog requirements |
| Community contributors | Provide changes, examples, documentation, translations, and constructive feedback |

A small founding team may hold several responsibilities initially. The responsibilities still need named owners, backup coverage, and clear escalation paths. As participation grows, publish how contributors become maintainers and how inactive maintainers are replaced.

### 4.2 Contribution workflow

Provide issue templates for defects, feature requests, accessibility problems, documentation gaps, and compatibility failures. Defect reports should request the smallest useful reproduction, platform/app versions, supported environment, and relevant sanitized diagnostics. They should not require users to post credentials or private business files publicly.

Pull requests should explain the problem, expected behavior, compatibility impact, and relevant verification. Maintainers review architecture, security boundaries, usability, and tests appropriate to the change. Significant changes to app interfaces or data formats require a written design proposal and a migration plan before implementation is merged.

Keep small improvements easy to submit. Publish review expectations and report actual response times rather than promising service levels the community cannot maintain. A code of conduct, moderation process, and appeal path should keep discussion productive without making every disagreement a governance event.

### 4.3 Release discipline

Publish supported release lines, security-update guidance, and release notes. Tag releases reproducibly where practical and document required operational changes. Automated checks should cover the shared service contracts and representative apps, while human review covers changes that automation cannot assess adequately.

Use a private reporting channel for vulnerabilities. Public disclosure should follow a documented coordination policy that considers affected deployments and publishers. An urgent fix may follow an accelerated review path, but should retain an audit trail and subsequent review.

## 5. Contributor onboarding and development experience

### 5.1 A complete first-app path

A new contributor should be able to:

1. Run a supported development environment or use an isolated preview workspace.
2. Start from a small app template with a valid manifest.
3. Open an app window, identify the active workspace, and request a permitted file.
4. Edit or process content and save it through the documented storage interface.
5. Handle rejected permissions, missing connectivity, and ordinary errors.
6. Validate compatibility and create a private release.
7. Prepare a catalog listing and submit the release for review.

The initial SDK should make this path reliable before adding a broad collection of incomplete APIs. Templates should explain what each capability does and why it is requested. A contributor should not need privileged internal knowledge, undocumented database access, or direct assistance from the core team to finish the path.

### 5.2 Platform services

The SDK should provide coherent access to identity and workspace context, scoped file operations, private app data, shared UI components, notifications, resource status, and the applicable app lifecycle. Shared AI, events, background execution, and cross-app actions become available through documented capability contracts as those services mature.

Browser execution should be the ordinary location for app interaction and suitable computation. Contributors must understand how to keep the interface responsive, limit resource use, save durable work, and handle a local pending save separately from server confirmation. An app must not describe an operation as synchronized before the server acknowledges it.

Server execution belongs behind an explicit service boundary. Apps must declare the backend they depend on, the data it receives, its operator, and the associated cost. Browser packages must not contain privileged server credentials.

### 5.3 Documentation and examples

Provide a getting-started guide, API reference, permissions guide, data-lifecycle guide, accessibility guidance, release checklist, and troubleshooting examples. Examples should include ordinary non-AI apps as well as AI-enabled apps. The OS must not require a model download merely to use a task list or open a document.

## 6. App identity and manifest

Every integrated app needs a stable identity independent of its display name. Releases should declare the following information in a machine-readable manifest and a human-readable listing:

| Area | Required declaration |
| --- | --- |
| Identity | App identifier, name, publisher, contact, version, and support location |
| Compatibility | SDK/platform range, tested browsers/devices, and required capabilities |
| Launch | Entry point, hosting arrangement, file handlers, and permitted launch inputs |
| Access | File, record, network, device, team, and cross-app permissions |
| Data | Ownership assumptions, storage locations, retention, export, and removal behavior |
| Resources | Expected downloads, local memory/compute needs, server dependencies, and payer |
| Automation | Declared actions/events, input/output contracts, side effects, and approval requirements |
| Distribution | Source availability, license, commercial terms, and update channel |

Validate declarations against actual behavior. A manifest is a contract, not evidence that an app complies with it. Package integrity and publisher verification establish provenance; functional and security review remain necessary.

Existing websites can be offered as links or approved integrations, but their integration level must be clear. A shortcut does not automatically support platform files, offline work, app isolation, or agent actions.

## 7. App Center and distribution channels

### 7.1 Three channels

The App Center should distinguish first-party maintained apps, reviewed community apps, and private organizational apps. Users should be able to see the publisher and support owner without inferring quality solely from a familiar icon.

A private app can be distributed to an organization without becoming publicly discoverable. It still needs compatibility checks, declared permissions, and an accountable owner. Organizations may require their own additional approval before any catalog app is installed.

### 7.2 Discovery and installation

A listing should explain the purpose, screenshots, supported environment, source/license status, permissions, storage behavior, required services, price or resource charges, and support arrangement. Search and categories should favor relevant, maintained apps. Sponsored placement, if introduced, must be labeled and separated from security or quality assessments.

Installation establishes the app’s user or team scope, entitlement, release version, and approved grants. A personal installation must not silently become team-wide. An administrator can make an app available without automatically authorizing every member to read every organizational record.

Before installing, the user should understand what will run locally, what requires a connection, and what service may incur charges. Required permissions and optional integrations should be separated so an app does not ask for broad access before a user needs it.

### 7.3 Submission and review

Publish review criteria covering working functionality, accurate claims, usable navigation, accessibility, permissions, network behavior, dependencies, data handling, resource expectations, and support readiness. Require a reproducible demonstration and a test account or synthetic sample when needed. Do not require access to customer production data for routine review.

Provide review outcomes, actionable rejection reasons, a resubmission path, and an appeal route. Catalog approval means the submitted release met the defined checks; it is not a guarantee of correctness, professional suitability, or complete security.

## 8. Updates, removal, and publisher continuity

Updates should declare changes to permissions, resource use, external services, data formats, and automation behavior. Broader grants require the applicable user or administrator decision. Existing authorization must not be stretched to cover materially different access.

Test compatibility and data migration before rollout. Stage releases, observe failures, and retain a recovery plan. Reverting app code may not reverse a data migration, so recovery must cover both. Organizations need a supported way to delay noncritical updates within a defined support policy without retaining unsafe versions indefinitely.

Uninstallation should revoke app access and stop future jobs. It must explain whether user documents remain, whether private app data is retained, and how to export or delete that data. A job already completed in another system cannot be undone merely by removing the app; outstanding actions must be reconciled.

Publishers should provide deprecation notice and migration/export guidance before planned retirement. The platform needs procedures for abandoned apps, compromised publishers, urgent withdrawal, and ownership transfer. Changes of publisher or backend operator should be visible because they may alter trust and data responsibilities.

## 9. Organizational app policies and private hosting

Organizations should configure who may install apps, which publishers or categories are allowed, whether private apps are permitted, and which capabilities require administrator approval. Policies should also cover model packages, remote processing, network destinations, and resource budgets.

These controls must be enforced by the relevant platform services rather than rely on app cooperation alone. Source openness helps inspection and adaptation but does not replace runtime isolation, permission checks, or operational monitoring.

Support a documented self-hosted platform path. For each app, state whether its backend can also be self-hosted or whether it depends on an external service. Installing an app into a self-hosted OS does not automatically bring that app’s email provider, AI provider, analytics, or backend into the organization’s environment.

Private catalogs should let companies approve a known release and distribute configuration to relevant teams. Company-specific workflow logic belongs in those apps and configurations; it should not require permanent forks of the OS for ordinary operational differences.

## 10. App cooperation and AI capability policy

Apps can cooperate through versioned actions, events, files, and scoped record references. Publishers should declare inputs, outputs, side effects, failure states, and authorization requirements. Cross-app access is a separate grant; common installation does not create a shared unrestricted database.

Apps that use local AI should request the shared capability described in [Local AI and Shared Intelligence](./03_Local_AI_and_Shared_Intelligence.md), rather than independently downloading overlapping models wherever practical. They must report unsupported devices, required preparation, and any approved remote processing accurately. Local inference can reduce remote inference consumption; it does not eliminate computational work or automatically reduce the number of generated tokens.

Agent-enabled actions need the additional contracts described in [Enterprise Business Apps and Agents](./04_Enterprise_Business_Apps_and_Agents.md). Human-facing apps can remain fully useful without automation. Automated access must not gain more authority than the user, workspace, and app grants permit.

App publication and installation do not authorize training on user content. Any learning contribution must follow the separate permission, provenance, and evaluation process. Publishers must not use diagnostics or agent traces as an undisclosed collection channel.

## 11. Sustainable support and commercial participation

Assign support clearly. Platform incidents belong to platform maintainers or the hosting operator; application defects belong to the publisher; private configuration issues belong to the organization or its service partner. Users need one understandable route to report a problem, with internal routing that does not leave them negotiating ownership.

Open-source access does not remove hosting, bandwidth, storage, review, security maintenance, or support expenses. Define who pays for each resource and expose applicable limits before use. Avoid offering unlimited AI, storage, or publisher support before the cost model is established.

Paid apps, subscriptions, donations, implementation services, and managed hosting can be explored without making a marketplace payment system a prerequisite for the first useful release. Before commercial app distribution, establish purchase terms, refunds, taxes, publisher payouts, support obligations, and treatment of retired apps. Revenue shares and prices remain commercial decisions to validate.

A sustainable ecosystem needs maintainers as well as new publishers. Budget time for documentation, release compatibility, dependency upgrades, and incident handling. Measure maintenance burden against active use; adding apps should not outpace the ability to operate the catalog responsibly.

## 12. Community growth and product marketing

### 12.1 Positioning

Communicate DarvinOS as an open-source browser workspace where people and teams use familiar apps with shared files, administration, and optional AI. Show complete tasks and clear data behavior. Self-hosting, local processing, and app extensibility should be demonstrated under stated conditions rather than presented as universal guarantees.

### 12.2 Early growth program

Start with a small set of useful first-party apps, guided onboarding, public documentation, and reliable releases. Invite contributors around specific unmet user needs: a better note workflow, a useful file utility, a team task view, or a specialized document tool. Give each partner a realistic path to real users and feedback.

Use short demonstrations, sample workspaces, tutorials, release notes, community sessions, and reproducible examples. Meet users where they already discuss professional tools and open-source software. Community outreach should be useful and permission-respecting, not mass unsolicited promotion.

### 12.3 Evidence and claims

Publish tested browser/device requirements, measured download and startup behavior, known limitations, and supported deployment options. Describe a comparison only when equivalent workloads and review criteria have been measured. Do not claim that local AI is free, that every app works offline, or that the platform replaces complete enterprise suites without feature and migration evidence.

The marketing goal is retained productive use. Track the path from discovery to workspace creation, first successful saved task, return use, app adoption, and team expansion. For contributors, track documentation discovery, first running app, submitted release, accepted release, maintained usage, and repeat contribution. Pair these measures with abandonment reasons and support effort rather than relying on visits, stars, or app counts alone.

## 13. Delivery phases and acceptance evidence

| Phase | Community and app work | Required evidence |
| --- | --- | --- |
| 1 — OS foundation | Publish core and SDK under selected licenses; establish governance, build/self-host instructions, contribution guides, and reference apps | A contributor can build the core and run a reference app; an ordinary user completes and saves useful work |
| 2 — Community and local AI | Open curated contribution/distribution, private previews, catalog review, updates, and shared local-AI integration | An independent publisher ships and maintains an app through documented interfaces; installation and revocation behave correctly |
| 3 — Connected business apps | Add declared action/event contracts, bounded agent integration, and solution bundles | Independently maintained apps cooperate with correct scope, recovery, and human approvals |
| 4 — Enterprise repeatability | Mature private catalogs, domain partners, policy distribution, support, and deployment operations | Multiple organizations adopt and update solutions with viable support effort and clear ownership |

Public source, governance, and the first contribution path begin with the OS foundation. Broader catalog access follows working controls; it is not a reason to postpone openness. Discovery and prototyping may overlap phases, while release decisions remain tied to evidence.

## 14. Success measures and operating decisions

The project should measure time to a contributor’s first useful app, undocumented dependencies, review turnaround, installation/update failures, permission comprehension, retained app use, publisher responsiveness, and maintenance effort. Test revocation, malicious app behavior, broken migrations, unavailable backends, and publisher retirement before claiming mature lifecycle support.

Before public release, resolve the core/SDK licenses, contribution terms, maintainership policy, initial hosting route, app-isolation contract, catalog review criteria, supported SDK versions, and resource payer model. Before commercial distribution, resolve commercial and support terms. Before broad enterprise distribution, prove organizational policy enforcement and repeatable deployment.

The ecosystem is successful when the OS remains dependable, users can choose useful apps confidently, and contributors can extend the environment without recreating its foundations or depending on hidden access to the core team.
