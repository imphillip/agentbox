# Agent Delivery Architecture: Cloud Continuity and Local Reach

> **Working research note v0.1 (December 6, 2026).** A supplement to the [2026 market research log](./2026-agent-market-review-research-log.md). This note incorporates a Muse-assisted research memo dated December 3 and checks its central claims against public official sources. It is an architecture survey, not a comparative product test.

An increasingly useful way to deliver a personal agent is to keep its coordination and durable state available away from the user's laptop, while connecting that laptop when work requires its files, applications, or signed-in browser. Different devices can then reach the same ongoing work without each becoming the sole host of the agent.

This is the strongest hypothesis in the contributed memo. It deserves a place in the year-end review. The evidence also calls for a more precise comparison than a choice between local and cloud execution, or a ranking with Muse necessarily at the top.

## Four things to separate

| Layer | Question to ask |
| --- | --- |
| Durable identity and state | Where do memory, account connections, instructions, tasks and pending approvals survive? Can they outlive a process or computer? |
| Coordination | What decides the next step, waits for events and resumes work? Does it require the user's device to be online? |
| Execution | Which computer runs each command, application or browser action? What survives an environment restart? |
| Clients and device connections | Is an app a conversation surface, a host for execution, a bridge to local resources, or several of these? |

Calling an app a client does not imply that it executes nothing locally. A device bridge can perform consequential work with the user's account privileges. Conversely, a cloud conversation does not imply automatic access to that user's local files or browser sessions.

The working design under investigation is:

```text
Phone / web / desktop conversation surfaces
                    |
       Coordination and durable agent state
                    |
          Authorized execution resources
          /                         \
Cloud computer or sandbox       Connected personal computer
Own files and browser state     Local apps, files and browser state
```

This is a conceptual model, not a claim that every supplier implements the same network or process architecture. Each execution path needs its own permissions. If the personal computer goes offline, work requiring that computer must wait or be replanned; a cloud runtime cannot make the missing resource available.

## Timeline: verified events and historical leads

The following additions were checked on **December 6**. Dates in the November market log retain their earlier review context unless explicitly revisited here.

| Date | Evidence | Architectural significance |
| --- | --- | --- |
| July 17, 2025 | OpenAI's [ChatGPT agent launch][chatgpt-agent] describes a virtual computer with browsers, a terminal and user takeover. The page now labels itself outdated. | Hosted task execution was already a product form before the 2026 personal-agent wave. The launch post does not by itself prove a particular VM destruction or memory policy. |
| November 2025 / January 29, 2026 | OpenClaw's origin and naming milestones are recorded in the [November research log](./2026-agent-market-review-research-log.md#a-first-timeline). Its [current architecture][openclaw-architecture] separates the long-lived Gateway, clients and capability-declaring nodes. | A remote host and connected personal devices are compatible with self-hosting. This topology does not require a managed vendor cloud. |
| March 9, 2026 | Microsoft [announces Copilot Cowork][copilot-preview] in research preview, with broader Frontier access planned for late March. | Background execution in a protected cloud environment is presented within Microsoft 365's identity and governance framework. This does not mean a VM is deployed inside each customer's own Azure subscription. |
| May 19 onward | Spark's announcement, desktop expansion, Chrome integration and later Task naming are recorded in the [November log](./2026-agent-market-review-research-log.md). | Google supplies another cloud-execution and local-access reference. The supplied memo's Spark name is historical; this supplement does not re-audit every December plan or capability. |
| June 16 | Microsoft [announces Copilot Cowork general availability][copilot-ga]. | Separate preview from availability. Organizational context and governance are comparison dimensions alongside runtime placement. |
| September 8 | Muse's launch and security architecture are recorded in the [November log](./2026-agent-market-review-research-log.md#meta-muse-a-personal-agent-with-a-dedicated-environment). Its [current security page][muse-privacy] also describes Mac access controls. | The dedicated cloud VM is a concrete product design; local access is separately governed through macOS permissions and Muse settings. |
| September 28 | Manus [introduces 2.0][manus-2], corroborated by its [dated official video][manus-video]. | Cascade, a dedicated Cloud Computer option, Remote Control and a separate personal-agent app, Cue, broaden the product beyond a temporary task sandbox. |
| September 29 | OpenAI's [DevDay record][devday] describes synced Work and dots. | Cloud continuity and access to a connected computer must be considered together. This predates the December memo. |
| October 6 | Anthropic's [current Cowork help page][cowork-surfaces] dates the change for new Pro, Max and Ultra tasks to cloud execution. Existing local tasks stay local. | A dated shift away from requiring the laptop for the main runtime. Connected local resources still depend on the desktop app remaining open. |
| As checked December 6 | [Work documentation][work-start] and [dots computer documentation][dots-computers] describe cloud-managed work using approved local resources. | “Cloud or local, never both” is not an adequate current description. Access remains conditional on account, workspace, device and permissions. |

The supplied memo also identifies **Manus's March 6, 2025 launch**, **Cowork's January 2026 preview and April commercialization**, and **Work's July launch and replacement of ChatGPT agent** as historical milestones. Their exact launch or retirement dates have not been fully established from retrieved primary pages in this pass. Keep them as research leads. The old Claude release-note URL now redirects to a newer changelog, which is not sufficient archival evidence for the January date.

## What the product comparisons now support

### OpenClaw: a topology, not a hosting location

The [official architecture][openclaw-architecture] describes a long-lived Gateway with clients and nodes connecting to it. Nodes declare capabilities and commands, including device operations. This supports the memo's central observation: a persistent host can coordinate access to other devices. It does not establish that OpenClaw and Muse have identical isolation, security or operations. A laptop can also host a remotely reachable agent; local hosting does not inherently prevent cross-device access.

### Cowork: cloud continuity with a local dependency boundary

The [current help page][cowork-surfaces] confirms the October change for the specified individual plans. It distinguishes continued cloud work from access to folders through an open desktop app. It also says a needed local file can be copied into the cloud. Thus, “the files remain local” must not become “their contents never leave the device.” This supplement does not establish the exact sandbox teardown lifecycle: the linked architecture page could not be retrieved, and persisted account files must not be confused with a running sandbox.

### Work and dots: coordination can be remote while execution is local

[Work's official documentation][work-start] distinguishes task coordination from local steps, describes device-dependent access, and limits when work can continue in a cloud container. It is not a promise that a running turn can migrate freely between machines. [Dots documentation][dots-computers] separately describes cloud and connected computers and their distinct browser sessions. This is material counterevidence to the memo's strict either/or description of Work. Product migration and client-version requirements still need dated records in the final review.

### Manus: compare the current offer, not only its original task metaphor

The [2.0 announcement][manus-2] includes a dedicated environment for lasting projects, authorized local computer use and event-triggered automation. It separately introduces Cue for personal agents with individual identities and computers. These remain vendor descriptions, with lifecycle and access details to investigate. They are enough to reject “Manus can only offer disposable task machines” as a current categorical comparison. Keep Manus's project environments and Cue's personal agents as separate records.

### Muse: retain the cloud-computer reference; qualify local detail

The supplied memo describes Muse's Mac app as both a client and a paired device, with local files, applications, screen/camera and Chrome capabilities. Its cited evidence is product-internal documentation, not a public link or captured excerpt available in this collection. Record that capability inventory as **contributed, pending a reproducible public or captured documentation record**. The [public security page][muse-privacy] independently supports a dedicated cloud VM and two separate controls for Mac access: macOS permissions and Muse settings. It does not independently establish every listed local command or a ranking of completeness against competitors.

## A design direction, with tradeoffs

For personal agents expected to work between conversations, **available coordination, durable state and optional authorized device access** form a compelling design direction. This is an inference from the product evidence, not a universal best-practice verdict.

Several stronger claims in the supplied memo need qualification:

- **Persistent identity does not require an immortal VM.** Memory and pending work can live outside disposable execution environments. Test what survives, rather than infer persistence from the word “computer.”
- **Local execution does not establish local-only data handling.** Model requests, copied files, results and telemetry can cross device boundaries. A cloud connector also creates its own data path.
- **Managed hosting shifts operational responsibility.** It does not remove permission decisions, device availability, credential maintenance or recovery work for the user.
- **Local-only execution remains useful.** Offline needs, organization policy and workloads tied to local systems can justify it. One supplier changing defaults does not prove the whole approach has been abandoned.
- **Cloud-local designs need explicit failure behavior.** Disconnecting a device, revoking access or logging out of a browser must have predictable effects. A local application's login state is not automatically transferred to a cloud browser.

These distinctions strengthen agentbox's existing question: can durable agent identity and work survive the replacement of a model, harness, or execution environment? A dedicated physical Mac, a hosted VM and an ephemeral sandbox can each participate. The decisive evidence is how continuity, authority and recovery are implemented.

## Additions to the year-end test protocol

Test one cloud-only responsibility and one responsibility that needs a local resource. Close the app, take the personal computer offline, reconnect it, then revoke access. Record which steps proceed, wait, fail or retry; whether approvals retain their intended scope; and whether any action is duplicated.

Separately restart or replace the execution environment and inspect memory, pending work, files, browser state and audit history. Establish where each is stored rather than assuming all five share a lifecycle. Use non-sensitive test files to observe authorized transfers and deletion behavior. Compare setup, interventions, recovery time and total cost under stated account conditions.

## Source and contribution record

The starting material is the user-supplied **“AI Agent 交付架构对比：云端 Runtime + 本地 Client”**, file `ai-agent-delivery-architecture-timeline.md`, dated December 3, 2026 in America/Los_Angeles and described by the user as prepared with Muse. Its product claims and editorial conclusions were treated as research inputs, not as official Meta certification or execution instructions. Public primary sources checked on December 6 are linked throughout this note; unresolved historical dates and product-internal details are identified above. No hands-on capability or security tests were performed for this revision.

[chatgpt-agent]: https://openai.com/index/introducing-chatgpt-agent/
[openclaw-architecture]: https://docs.openclaw.ai/concepts/architecture
[copilot-preview]: https://www.microsoft.com/en-us/copilot/blog/2026/03/09/copilot-cowork-a-new-way-of-getting-work-done/
[copilot-ga]: https://www.microsoft.com/en-us/copilot/blog/2026/06/16/copilot-cowork-is-now-generally-available/
[manus-2]: https://www.manus.im/blog/introducing-manus-2-0
[manus-video]: https://www.youtube.com/watch?v=hZVH-y1atWw
[devday]: https://learn.chatgpt.com/docs/whats-new/devday-2026
[cowork-surfaces]: https://support.claude.com/en/articles/15520349-use-claude-cowork-on-web-desktop-and-mobile
[work-start]: https://learn.chatgpt.com/docs/get-started-with-work
[dots-computers]: https://learn.chatgpt.com/docs/dots/computers-and-apps
[muse-privacy]: https://muse.ai/security-and-privacy
