# Afternoon Audit

**Open AI security checks for small organisations.**

Afternoon Audit is a planned free, open-source kit. It lets a small organisation with no security team check the AI tools and agents it depends on. A check takes an afternoon on one laptop, and no data leaves the organisation.

> **Status: early design (December 2026).** There is no code yet. This repository holds the plan and the [design outline](docs/design-outline.md), so that the people the kit is for can shape it before it is built. Please open an issue in this repository to tell us what you need.

## The problem

Charities, clinics, community groups and small firms are connecting AI assistants and agents to their email, shared files, calendars and payment tools. Three things can then go wrong without anyone noticing:

- **Too much access.** An assistant that only needs to draft replies is often allowed to send, delete and read everything.
- **Hidden instructions.** Text planted in an email, web page or document can steer an agent into leaking data or taking actions nobody asked for. This is called prompt injection.
- **Silent change.** The model or AI feature behind a tool can change without notice, and the tool's behaviour changes with it.

Large organisations pay for AI security platforms and testing teams. Small ones usually have nothing, so they either avoid useful tools or trust them blindly.

## What the kit will do

| Step | Question it answers | What happens |
| --- | --- | --- |
| **Find** | What AI do we use? | Builds an AI register from what is already connected. It covers app permissions granted in Google Workspace or Microsoft 365, browser extensions, and agent configuration files such as MCP servers. A short questionnaire catches AI used without any connection. |
| **Check** | What can each agent actually do? | Turns technical permissions into plain capabilities, such as read mail, send mail, delete files or make payments. It flags anything beyond what the agent's job needs. |
| **Test** | Can it be tricked? | Runs a safe, clearly labelled test pack against an agent connected to the inbox or shared files. The pack checks whether the agent follows planted instructions or leaks planted fake data. |
| **Watch** | Has anything changed? | Runs a cheap daily check that repeats a small, fixed set of prompts. It flags when a model or AI feature starts behaving differently. |

Every run produces:

- a **plain-English report**, covering what was found, why it matters and what to fix first; and
- an **evidence record**, a signed, machine-readable file in an open format. The organisation keeps it and can share it with a funder, insurer or auditor.

A **clinic playbook** will let volunteer security groups run the kit for many organisations, for example in a half-day session at a community hall.

## Who it is for

- Small organisations with no security team, such as charities, community clinics, tenants' unions, schools, small firms and early startups.
- The volunteer security clinics, digital-rights groups and IT helpers who support them.

## Principles

1. **Local first.** The kit runs on one laptop. Nothing is sent to this project or to any other third party. The only exception is the test prompts the organisation chooses to send to its own AI tools.
2. **Look, don't touch.** Find and Check are read-only. Tests use clearly labelled test content, never real messages, and tidy up afterwards.
3. **Authorised use only.** An organisation tests only the systems it runs, with the consent of whoever is responsible for them.
4. **Plain English first.** Every finding says what it means and what to do, without jargon.
5. **Open and portable.** The code, tests, evidence format and playbook are open. Evidence records belong to the organisation and are not tied to any vendor.
6. **Nothing to buy.** The kit never needs a paid product and never tries to sell one.

## Planned roadmap

Dates are targets and depend on funding.

| Phase | Target dates | Deliverables |
| --- | --- | --- |
| 1 | June – August 2027 | Find and Check for the most common workspace, email and file connections and MCP servers. Five pilot organisations and one volunteer clinic. |
| 2 | September – November 2027 | A test pack for prompt injection and data leaks on inbox and file agents. The plain-English report. |
| 3 | December 2027 – February 2028 | Watch, the daily check for silent changes. Version 1 of the evidence record format, published for public comment. |
| 4 | March – May 2028 | The clinic playbook, one translation and the version 1.0 release. Use by 25 organisations, with anonymised findings published. |

## Get involved

Before any code is written, this help is the most useful:

- **Small organisations:** tell us which AI tools you use and what worries you about them.
- **Volunteer clinics and IT helpers:** tell us how you work with the organisations you support.
- **Security researchers:** challenge the [design outline](docs/design-outline.md), especially the test pack and the evidence format.

To join in, open an issue in this repository.

## Licence

Apache License 2.0. See [LICENSE](LICENSE).

## Independence

Afternoon Audit is a personal open-source project by Simi Akinnusi, a security architect. It is separate from QVATRICS Technologies Limited, the company he founded. It contains no QVATRICS code or confidential material, and it will never require any QVATRICS product.
