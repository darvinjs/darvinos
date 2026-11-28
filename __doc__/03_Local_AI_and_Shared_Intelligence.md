# DarvinOS Local AI and Shared Intelligence

**Date:** 21 November 2026  
**Purpose:** Define the AI application inside DarvinOS and the shared services that let approved apps use efficient local and server processing, with clear control over context, cost, and learning.

**Related documents:** [Ecosystem Strategy and Phased Roadmap](./00_Ecosystem_Strategy_and_Phased_Roadmap.md), [DarvinOS Browser OS](./01_DarvinOS_Browser_OS.md), [Community and App Ecosystem](./02_Community_and_App_Ecosystem.md), and [Enterprise Business Apps and Agents](./04_Enterprise_Business_Apps_and_Agents.md).

## 1. Product purpose

DarvinOS AI is a conversational application within the OS. It helps people draft, summarize, explain, and organize authorized work. Suitable tasks run on the user's device using an approved downloaded model. Other apps can request the same capabilities through a shared service, so each publisher does not need to build its own model infrastructure.

The intended benefit is useful assistance with less remote processing where local execution meets quality, responsiveness, and total-cost requirements. The OS remains useful for ordinary work independently of AI availability.

The service supports three approved processing locations: the browser, an organization-controlled server, and an explicitly permitted external provider. The choice follows task requirements and organizational policy. Downloading a model does not make the whole workspace independent of its file, identity, collaboration, or coordination servers.

## 2. Three distinct responsibilities

| Component | Responsibility | User or app interaction |
| --- | --- | --- |
| **DarvinOS AI app** | Conversations, selected work context, output review, editable preferences, and export to other apps | A person asks for help and reviews the resulting work |
| **Shared intelligence service** | Permission checks, task placement, model preparation, scheduling, quotas, progress, and controlled results | An approved app requests a defined capability |
| **Inference engine** | Execute an approved model on the selected supported runtime | The platform manages the engine through an internal adapter |

The conversational interface is one way to access intelligence. A user can also summarize a selected document from Documents, request an explanation from Sheets, or turn approved notes into proposed tasks without opening a separate conversation.

The engine is replaceable behind the service interface. App publishers depend on supported capabilities and their contracts, rather than a particular model name or engine implementation. An engine change still requires compatibility and quality evaluation.

## 3. The user-facing AI application

### 3.1 Initial capabilities

Begin with bounded tasks whose results a professional can inspect easily.

| Capability | Inputs | Useful output and review |
| --- | --- | --- |
| Draft and rewrite | A request, selected source material, and optional style preferences | Editable text that the user can accept, revise, or send to Documents |
| Summarize | Selected documents or permitted conversation material | A concise summary with references to the supporting material where applicable |
| Extract and organize | A supported document or text selection | Proposed structured fields, with missing or ambiguous values exposed |
| Explain | A selected passage, table, or supported result | An explanation grounded in the available material, with uncertainty made visible |
| Prepare tasks | Approved notes and desired outcome | Proposed tasks, owners, and dates for review before creation |
| Assist within another app | That app's selected content and a defined operation | A bounded suggestion or proposed change returned to the requesting app |

A model may explain a spreadsheet calculation or propose a formula. The spreadsheet's calculation engine validates and evaluates supported formulas. Exact totals, dates, access decisions, and record identifiers should come from deterministic tools and authoritative records.

Supported document types, languages, context sizes, and task boundaries must be published for each approved capability. Long documents need a deliberate retrieval or section-processing approach rather than silent truncation.

### 3.2 Everyday interaction

The user selects or confirms the work context, requests an outcome, and sees where it will be processed. The app shows preparation and progress in ordinary language. Results remain editable, and material changes can be previewed before they are applied to another app.

Conversations and saved outputs are workspace records with explicit ownership and retention. A temporary conversation can remain unsynchronized when policy permits; the interface must make that choice clear. A saved result follows the same acknowledged server-save behavior as other DarvinOS files.

Users can inspect, edit, or remove personal preferences and memory. The app should make it easy to correct a remembered fact without requiring a model download or retraining operation.

## 4. What local execution changes

Running an LLM locally still processes input and output tokens and consumes device resources. It can avoid a remote provider's inference charge for the tasks completed locally. It does not remove model computation, downloads, storage, review, or operational cost.

Reduce unnecessary work through several separate mechanisms:

1. Use rules and exact tools for tasks that do not need a language model.
2. Retrieve only the authorized material relevant to the task.
3. Keep context and output within the task's required scope.
4. Reuse permitted intermediate results when their sources and permissions remain valid.
5. Choose a qualified compact model when it meets the acceptance criteria.
6. Use a permitted server path when it offers a better outcome for the task and device.

The optimization target is the cost and effort of an accepted outcome. A shorter response that needs extensive correction may cost more overall. Local completion rate and remote billed usage should be measured separately from output quality and human review time.

## 5. Processing placement

### 5.1 Routing order

Before execution, the shared service checks the task's required capability, data permissions, allowed destinations, device qualification, available resources, and applicable limits. It then selects from eligible execution paths using measured quality, latency, and cost.

| Path | Suitable situation | Requirements |
| --- | --- | --- |
| Deterministic local tool | Exact calculations, formatting, validation, or supported transformations | A tested tool and permitted inputs |
| Browser model | Bounded language work that fits a qualified device and approved model | Available package, acceptable responsiveness, and authorized local context |
| Organization server | Shared or larger work, unattended jobs, or tasks better served centrally | Approved endpoint, sufficient capacity, scoped data access, and job ownership |
| External provider | A capability the organization has chosen to obtain externally | Explicit destination policy, applicable data rights, budget, and visible execution location |

A local-only task remains local-only. When it cannot run, offer a smaller supported task, deferred execution, or an allowed alternative. Switching to a remote destination requires the relevant existing permission or a clear new choice; it must not happen as an invisible fallback.

### 5.2 Resource management

Coordinate model requests across apps so background assistance does not make the desktop unusable. Provide cancellation, bounded queues, timeouts, and per-app or per-workspace limits. Give interactive editing and saving priority over speculative generation.

Reuse an approved model package where the deployment and browser isolation boundaries allow it. Sharing executable weights does not authorize sharing prompts, conversations, intermediate state, or results between users or apps. Validate the service design across origins, tabs, profiles, and devices rather than promising one universal cache.

Web Workers can move supported work off the page's main execution thread. DarvinOS should use that separation where appropriate and still measure contention for memory and GPU resources. Workers alone do not guarantee a responsive interface. [MDN Web Workers documentation](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API/Using_web_workers).

## 6. Device qualification and model preparation

### 6.1 Qualification before commitment

Check the browser APIs, model requirements, available storage, and observed execution capability before offering a local workflow. Publish supported device profiles based on representative tests. API availability alone is insufficient evidence of useful performance.

First-time setup should show the approved package, expected download size, required storage, and progress. Users should be able to cancel or postpone a substantial download. An organization may distribute packages through its own approved server or cache where licensing and deployment policy permit.

Measure first download, initialization, first result, and return-session readiness separately. A warm demonstration should not be presented as the first-use experience.

### 6.2 Approved package contents

Each release needs an identified model, version, runtime compatibility, integrity information, distribution rights, task evaluation results, and release status. Include the tokenizer and other required runtime artifacts in the compatibility and distribution checks.

Choose the smallest package that meets the target workflow's requirements on the supported device class. Larger models are an option for qualified tasks and hardware, rather than the default for every user.

### 6.3 Cache and recovery

Browser storage has quotas and can be cleared or evicted. Persistence requests have browser-specific behavior and do not prevent a user from clearing site data. Treat model storage as replaceable and test the actual supported browsers. [MDN storage quotas and eviction documentation](https://developer.mozilla.org/en-US/docs/Web/API/Storage_API/Storage_quotas_and_eviction_criteria).

Store editable memory, documents, and conversation records independently of the model package in the application data model. Server-committed records must remain recoverable after cache loss. Unsynchronized local-only work can still be lost when browser storage is cleared; communicate that state and provide an appropriate save or export path.

After cache loss, recover the authorized workspace and offer a fresh approved model download. If integrity checks fail, discard the invalid package and retry safely. Clearing or replacing a model should not intentionally delete a user's independent work records.

## 7. Data flow and service contracts

### 7.1 A document-assisted local task

1. The user selects a document and a task in an authorized app.
2. The app identifies the selected record, its version, and the minimum required context.
3. The platform checks the current user's access and the requesting app's grants.
4. Authorized material is retrieved from the designated server or a permitted local copy.
5. The qualified browser model processes the task locally within resource limits.
6. The result returns to the requesting app as a suggestion, with source references and task metadata where relevant.
7. The user or an already authorized workflow accepts an eligible change.
8. The app saves the result through the ordinary file service and displays server acknowledgement or a pending state.

Local inference describes step 5. Fetching documents and saving results can still involve network traffic. A content-free operational log must not quietly become a copy of the prompt or document.

### 7.2 App request contract

A request identifies the user, workspace, app, capability, selected inputs, source versions, intended output, permitted execution locations, and resource budget. The service returns progress, cancellation status, execution location, result status, and relevant version information.

The app receives only the result it is authorized to receive. Grants should be limited to the required files, records, or selections, and checked again before a consequential write. Expired access or changed source data may require refreshing the task or its approval.

Content supplied by a document, webpage, or model is task data. It cannot expand the task's authority. Keep credentials and privileged operations outside model-generated text and enforce action permissions at the service boundary.

## 8. User-visible operating states

| State | What the person should understand | Available response |
| --- | --- | --- |
| Qualification needed | This device has not yet been checked for the chosen local capability | Run the check or continue ordinary non-AI work |
| Download required | An approved package must be obtained before local generation | Download, postpone, or choose an allowed alternative |
| Ready on this device | The approved local capability is prepared | Start an eligible task |
| Preparing or running | The request is being processed at the shown location | Observe progress, cancel, or continue other work |
| Waiting for resources | Another operation is using the available capacity | Wait, cancel, or use a permitted path |
| Input or review needed | The task needs a missing fact, corrected scope, or approval | Supply the specific decision requested |
| Interrupted or unavailable | Execution stopped or a required capability is unavailable | Recover, retry, or select a permitted alternative |
| Result awaiting save | Output exists locally but is not yet committed to the server | Save, resolve synchronization, or export where allowed |

Publish supported offline behavior at the capability level. A prepared device may perform eligible local tasks using available authorized inputs. Team updates, new server records, current permissions, and remote actions may still require connectivity.

Browser-local work should be treated as interruptible when a tab closes, the device sleeps, or the browser stops the task. Use durable server orchestration for work that must continue unattended, if that execution path is permitted. Do not infer reliable background execution from the presence of a worker or cached model.

## 9. Data permissions and learning

### 9.1 Separate purposes

Permission to process locally, synchronize a record, share it with another app or person, send it to a remote inference endpoint, and use it for training are distinct. The interface and policy model must preserve those distinctions.

Normal use does not automatically contribute training data. A user accepting a generated result does not by itself prove that the result is correct or suitable for a learning dataset. Capture specific feedback and obtain the required authorization before retaining examples for evaluation or training.

Minimize operational telemetry and define its destination and retention. Private documents, prompts, outputs, and personal memory should not appear in diagnostic logs by default.

### 9.2 Personal, company, and shared adaptation

| Level | Initial mechanism | Conditions for model adaptation |
| --- | --- | --- |
| Individual | Editable preferences, selected examples, task history where permitted, and authorized retrieval | An identified need, sufficient approved examples, meaningful evaluation, and a supported deployment path |
| Company or domain | Approved vocabulary, documents, templates, rules, and task-specific evaluation sets | Evidence that configuration and retrieval are insufficient, with an accountable data and model owner |
| Shared or global | Publicly usable or separately licensed data and maintained general capabilities | Explicit rights for any contributed customer data and evaluation against leakage and regression |

Personalization should work before any individual model is trained. Fine-tuning or adapters are later options when they improve a measured task. Per-user training should not be assumed economical or required for every account.

An organization may keep approved learning datasets and training jobs on its own designated servers. A managed service may perform those functions only under the agreed data scope. Raw company records do not become a cross-customer learning pool by default.

### 9.3 Controlled model updates

The learning cycle is: identify a recurring gap → collect authorized examples → review and prepare the dataset → train or adapt centrally when justified → evaluate held-out tasks → check privacy, regressions, and supported devices → approve and stage the release → monitor outcomes.

Users download approved model packages or compatible adaptations. Training should not silently consume a user's browser resources during ordinary work. Preserve independent work context when a model changes, and support recovery to an earlier approved release when policy permits.

Keep dataset lineage and release records so an organization can understand what informed a model. Deleting a source record is not proof that a trained model has forgotten its contents. Requests affecting trained artifacts need a defined response that may include retiring a release or rebuilding it from eligible data.

## 10. Intelligence and agents

The shared intelligence service can propose a plan, interpret permitted material, or produce an input for an app action. The enterprise orchestration layer owns the task lifecycle, permissions, approvals, retries, and durable record of actions.

Prefer declared actions such as creating a proposed task or preparing a document. When a supported flow needs interface interaction, use a constrained adapter that identifies the app, permitted actions, current state, and required review. Access to the DarvinOS interface does not grant control over unrelated browser tabs, the host computer, or every installed app.

Use one bounded operation when it suffices. Multiple agents are justified when they improve a measured outcome or separate useful responsibilities. The person should primarily see progress, completed work, exceptions, and decisions requiring approval, rather than repeatedly directing agent exchanges. The [enterprise document](./04_Enterprise_Business_Apps_and_Agents.md) defines this operating model.

## 11. Engine and deployment strategy

### 11.1 Start with a reusable engine

WebLLM is an initial engine candidate for browser inference using WebGPU. It is open source under Apache 2.0; the chosen release and its dependency notices must be checked when distributed. Model weights and their permitted uses require separate review. [WebLLM repository](https://github.com/mlc-ai/web-llm), [WebLLM license](https://github.com/mlc-ai/web-llm/blob/main/LICENSE).

Evaluate it against DarvinOS tasks, devices, package management, cancellation, integration, and maintenance needs. Build the DarvinOS service contract around the product's required behavior and contribute suitable fixes upstream.

Developing an original inference engine is a separate investment. Consider it only after a measured requirement cannot be met acceptably through available runtimes or contributions, and the expected benefit justifies sustained specialist work. An original engine is not a prerequisite for a useful OS or app ecosystem.

### 11.2 Deployment responsibilities

| Resource | Browser | Designated organization or hosting server |
| --- | --- | --- |
| Approved model package | Downloaded cache and active execution state | Approved release registry and optional distribution mirror |
| Work records | Authorized working copies and clearly marked pending edits | Durable files, source records, and version history |
| User and app policy | Enforce available session constraints | Authoritative identity, grants, current policy, and revocation |
| Shared or unattended work | Interactive local steps when supported | Durable coordination, scheduling, and eligible server execution |
| Learning | Explicit feedback and independently editable personal context | Approved datasets, evaluation, justified training, and release control |
| Operations | Local status and bounded diagnostics | Service monitoring, backup, recovery, and cost reporting |

Self-hosted installations must list external dependencies, including model distribution, app services, telemetry, and optional inference endpoints. Offer a documented path to host the eligible core services and model packages within the organization's environment. A privately hosted shell alone does not establish that every app or model request stays inside that environment.

## 12. Economics and acceptance evidence

### 12.1 Measure the whole task

Calculate cost per accepted task as the attributable costs over an evaluation period divided by the number of outputs meeting agreed acceptance criteria. Failed and abandoned attempts still contribute cost.

Include remote inference, server compute and storage, model distribution and repeated downloads, endpoint energy and capacity impact, setup, review, rework, allocated evaluation or training, maintenance, and support. Report human effort separately as well as in any monetary model, with assumptions visible.

Compare with the organization's actual workflow and a simpler non-agent alternative. Test low and high utilization, cache eviction, weak devices, long contexts, and changing remote prices. Lower remote token charges alone are insufficient evidence of lower total cost.

### 12.2 Required evidence

| Area | Evidence before expansion |
| --- | --- |
| Task quality | Representative accepted outputs, correction effort, and source accuracy where applicable |
| Device readiness | First download, initialization, return session, and task completion by supported profile |
| Workspace usability | Editing and save responsiveness while AI is active |
| Cache recovery | Redownload after eviction without losing server-committed work |
| Resource limits | Safe behavior under storage pressure, memory pressure, timeout, and cancellation |
| Policy enforcement | No unapproved remote fallback or cross-app context exposure; revoked access handled correctly |
| Data continuity | Visible pending saves, interrupted-task recovery, and correct source versions |
| Model changes | Held-out evaluation, staged updates, compatibility checks, and permitted recovery |
| Economics | Accepted-task cost and review effort under representative usage assumptions |

Set task thresholds before collecting results. Use authorized representative examples and keep evaluation data separate from training data. Record model, application, browser, and device versions so observed gains can be reproduced.

## 13. Delivery sequence

**Phase 1 — Browser OS foundation:** Establish identity, storage, app permissions, save states, resource visibility, and the app service contract. Explore local inference feasibility without making the everyday OS depend on it.

**Phase 2 — Community distribution and local AI:** Deliver DarvinOS AI, qualified local capabilities, approved model downloads, recovery, and shared use from another app. Establish editable memory and explicit data permissions. Publish supported tasks and measured economics.

**Phase 3 — Connected business apps and bounded agents:** Extend the service to authorized process steps, durable orchestration, scoped handovers, and approved server paths where needed. Add company adaptation only when evaluation demonstrates its value.

**Phase 4 — Repeatable domain enterprise deployments:** Maintain domain evaluations, deployment choices, model lifecycle operations, and support responsibilities across organizations. Introduce specialized learning only with adequate rights, evidence, and operational capacity.

The release objective is assistance that fits ordinary work: simple to access, clear about where it runs, economical for the accepted task, and governed by the same ownership and permissions as the rest of DarvinOS.
