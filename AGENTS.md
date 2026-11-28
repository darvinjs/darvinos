# DarvinOS project context

DarvinOS is a planned open-source browser OS for everyday professional work. People use familiar apps in a shared workspace, administrators manage teams and app access, and contributors build installable apps. The [ecosystem strategy and phased roadmap](./__doc__/00_Ecosystem_Strategy_and_Phased_Roadmap.md) defines product scope, delivery order, and the evidence required to advance. Treat roadmap features as planned until verified in a release.

## Where to look before making a change

- For desktop behavior, files, teams, administration, and self-hosting, read the [browser OS strategy](./__doc__/01_DarvinOS_Browser_OS.md). Use the browser for responsive editing and suitable computation. Show a file as saved only after its designated server acknowledges the version. Make pending changes and conflicts visible.
- For app installation, publishing, permissions, and updates, read the [community and app ecosystem strategy](./__doc__/02_Community_and_App_Ecosystem.md). First-party, community, and private organizational apps use documented interfaces and scoped grants. The SDK serves contributors building apps for nontechnical users.
- For the AI app or an app using shared AI capabilities, read the [local AI strategy](./__doc__/03_Local_AI_and_Shared_Intelligence.md). Use deterministic tools for exact work and qualify devices before offering local inference. WebLLM is an initial engine candidate. Respect the authorized processing location and separate permission to process, sync, share, and train. Keep editable context independent of disposable model caches. Evaluate approved model updates before staged rollout.
- For domain rules, app handovers, automation, and approvals, read the [enterprise apps and agents strategy](./__doc__/04_Enterprise_Business_Apps_and_Agents.md). Keep company rules in apps and configuration. Use declared app actions, enforce scoped authority, and record durable process state. Let authorized routine steps proceed while people observe progress, resolve exceptions, and approve consequential actions.

## Delivery priorities

1. **Browser OS and essential apps.** Prove that a member can sign in, install an approved app, create and save a file, reopen the committed version, share it within scope, and update or remove the app safely. Include baseline team administration, the App Center, a contributor SDK, and a reproducible self-hosted deployment.
2. **Community distribution and local AI.** Demonstrate that an independent publisher can ship and maintain an app. Test the optional AI app and shared service on representative devices, including first download, return-session readiness, and recovery after cache eviction. Measure cost per accepted task, including review and rework.
3. **Connected business apps and bounded agents.** Prove one cross-app process with scoped handovers, human approvals, duplicate prevention, and interruption recovery. Measure the change in human effort and outcome quality against the existing workflow.
4. **Repeatable enterprise deployments.** Validate that a second organization can configure, operate, upgrade, and recover a domain solution with sustainable support effort.
