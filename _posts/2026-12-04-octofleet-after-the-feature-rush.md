---
layout: post
title: "Octofleet after the feature rush"
subtitle: "What changed since the first public release, what v0.9.4 gets right, and what still needs work"
date: 2026-12-04
tags: [octofleet, open-source, endpoint-management, windows, linux, devops]
thumbnail-img: /assets/img/octofleet-banner.png
share-img: /assets/img/octofleet-banner.png
author: Benedikt Schackenberg
---

I last wrote about Octofleet here in March. Back then I was mostly counting what we had built: inventory, jobs, patching, a query engine, security pages, PXE provisioning. It was exciting, and the feature list kept getting longer.

The months since have been more instructive. Put an agent on a real Windows server and you find out what “runs in the background” costs. Let an update list sit for a few hours and you find out whether “install this KB” means anything after Windows has changed its mind. Put 10,000 nodes in a test database and you learn which queries were only fast because your development database was empty.

Octofleet is now at [v0.9.4](https://github.com/BenediktSchackenberg/octofleet/releases/tag/v0.9.4). Here is where the work went.

![Octofleet banner](/assets/img/octofleet-banner.png)

## The platform got wider, then the edges got sharper

The first half of the year gave Octofleet its main workflows: Windows and Linux inventory, remote jobs, patch deployments, vulnerability tracking, configuration baselines, content lifecycle, reporting and the first provisioning flows. In September, provisioning settings moved out of hard-coded addresses and paths. A site can now save its own PXE, API, DNS and storage settings and export the configuration its containers and boot media need. That was groundwork, not a claim that every network and hypervisor is already a one-click install.

The work after that was less photogenic and more valuable. We fixed pages that looked complete but sent the wrong HTTP method, database tables that existed in a migration file but were never created on a fresh install, and a Windows MSI that failed with error 1603 on a clean Windows 11 machine because its custom action asked for .NET 3.5. Those are the bugs that decide whether someone can actually use a feature.

## A Windows agent should know when to be quiet

An agent that makes a server busy while nobody is looking is doing its job badly. On two Windows Server 2025 machines, the old combination of agent polling, EventLog reads and WMI activity took roughly 13–14% of a four-core machine during a ten-minute measurement.

The agent now long-polls for work. Full-rate live data is collected while someone has the live view open; otherwise it sends a smaller set of performance data at a slower interval. New Windows event log entries arrive through subscriptions instead of repeated full reads. The same two-machine test measured roughly 0.3–0.5% for those components after the change. That is a specific lab measurement, not a promise for every machine, but it changed what I expect from the agent.

We also gave its logs proper homes: separate component logs for inventory, jobs, updates, security and remote tools, with warnings and errors visible in the main agent log. When a node behaves strangely, I want to know which part did it without reading one enormous file.

## Updates now explain what happened

Windows Update does not always hand you a neat KB number. Some updates have only an update ID. Driver classifications are localised. An update that was available at 15:29 may be installed, replaced or no longer offered by 18:26.

Octofleet used to lose some of those updates and could fail a whole installation job with “none of the requested KBs found.” The agent and server now keep the update identity and title, classify drivers without depending on an English category name, search again before installing a stale list, and report an outcome for each requested update: installed, already installed, replaced, no longer offered or failed. The node page shows those outcomes instead of leaving you to infer them from a job status.

We have also been testing against a 10,000-node database. That is test data, not a claim about a production fleet. It exposed expensive fleet update and vulnerability queries, so we changed how the server finds the newest job, reads package findings and updates shared vulnerability counts. The result is a much more useful performance baseline for the next round of work.

## Security and remote access met real machines

Windows LAPS status is now more than a green label saying a policy exists. Octofleet shows the managed account, whether it is enabled, where the policy came from and recent LAPS errors. Role changes revoke affected sessions instead of waiting for an old token to expire. The security pages have been moving to the same layout and language system as the rest of the console.

Remote screen and shell needed a similar reality check. A session could end on the server while the browser kept waiting, or leave its last frame on screen after it was gone. Some cleanup tasks did not run at all because FastAPI's application lifespan bypassed older startup handlers. The latest changes wire those tasks into the lifespan, tell the browser why a session closed, and make the Windows screen helper more careful about the user's desktop session and pipe shutdown.

These fixes came from close review and testing on actual Windows machines. [sabieler](https://github.com/sabieler) contributed 19 pull requests that went into v0.9.4 through [#442](https://github.com/BenediktSchackenberg/octofleet/pull/442) and [#451](https://github.com/BenediktSchackenberg/octofleet/pull/451). Having someone else find the awkward paths through an installer or a remote session has been good for the project.

## Shipping is part of the product

The Windows agent now has a ZIP containing signed executables for script installations and a signed MSI for GPO, Intune and ConfigMgr. The MSI owns its upgrades; script-installed agents can take updates from the Octofleet server, with GitHub as a fallback. Linux has an installer and a server-first update path, but native `.deb` and `.rpm` packages are still on the list.

For v0.9.4 I built the Windows service, screen helper, MSI and server images locally, signed the Windows files with my Certum certificate, and checked their timestamps and SHA-256 digests before publishing. The integration was tested with 829 backend unit tests and 733 API tests. GitHub Actions currently fails before its jobs start because of a billing restriction, so I am not calling these artifacts CI-built. The [release](https://github.com/BenediktSchackenberg/octofleet/releases/tag/v0.9.4) includes the packages, checksums and build details.

## Where we stand

Octofleet is a self-hosted Windows and Linux management platform with real inventory, updates, jobs, security views, remote tools and provisioning workflows. It is also pre-1.0 software. A fresh-machine MSI installation and physical PXE deployment were not repeated as part of the v0.9.4 release build. Multi-site provisioning and some enterprise workflows are still open. I would rather say that plainly than call a long feature list “finished.”

The next work I want to see is practical:

1. **Get automated checks running again and keep testing on real machines.** Local builds have been a useful fallback. They should not be the only release path.
2. **Finish the agent packaging story.** The [package proposal](https://github.com/BenediktSchackenberg/octofleet/issues/332) still needs Linux packages; [Linux remediation](https://github.com/BenediktSchackenberg/octofleet/issues/333) needs approval and exact-version apt/dnf installs tested end to end.
3. **Close the provisioning gaps.** The [PXE epic](https://github.com/BenediktSchackenberg/octofleet/issues/65), [driver bundles](https://github.com/BenediktSchackenberg/octofleet/issues/73) and [smart proxy](https://github.com/BenediktSchackenberg/octofleet/issues/107) are separate pieces of making deployment work across more than one lab network.
4. **Keep the interface honest.** More pages need consistent language, clear empty states and errors that tell an operator what to do next.

There are no dates attached to that list. The order will keep changing as people try Octofleet and report where it hurts.

If you are running it, I would like to hear what breaks first in your environment. Start with the [README](https://github.com/BenediktSchackenberg/octofleet), grab the [latest release](https://github.com/BenediktSchackenberg/octofleet/releases/latest), and file a specific [issue](https://github.com/BenediktSchackenberg/octofleet/issues) when something does not behave as the docs say. Those reports have done more for Octofleet than another row of feature badges ever could.
