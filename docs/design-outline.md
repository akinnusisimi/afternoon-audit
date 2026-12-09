# Afternoon Audit: design outline

Version 0.1, December 2026. This outline is open for comment: please open an issue with questions or objections.

## 1. Scope

**In scope:** organisations of roughly 1 to 100 people that use AI through everyday software. That includes chat assistants, AI features inside email and office suites, and agents connected to an inbox, shared files, a calendar or a payment tool.

**Out of scope:**

- a full security assessment of the organisation;
- benchmarking or ranking AI models;
- running as a hosted service (the kit runs on the organisation's own laptop);
- testing anything the organisation does not run, or is not authorised to test.

## 2. How a run works

1. A staff member or volunteer installs the kit on one laptop running Windows, macOS or Linux.
2. They connect it, read-only, to the organisation's workspace (Google Workspace or Microsoft 365) using an administrator sign-in. Access tokens stay on the laptop and are deleted at the end of the run.
3. The kit runs Find and Check, then the guided Test steps, and produces the report and the evidence record.
4. Optionally, Watch is left running as a daily scheduled task.

The aim is for a first run, including the tests, to fit into an afternoon of about three to four hours.

Proposed implementation: a Python command-line tool that produces an HTML report. Python is suggested because volunteers can read it and extend it. The choice is open for discussion.

## 3. Find: the AI register

Find uses these sources, in order of priority:

- **Workspace app permissions:** third-party apps that users or administrators have given access to (OAuth grants). These are read from the Google Workspace Admin SDK or Microsoft Graph.
- **AI features inside existing tools:** whether built-in assistants, for example in email or office suites, are switched on, and for whom.
- **Agent configuration on staff devices:** the MCP server and tool settings used by AI desktop apps and code editors. Find lists which servers are connected and which tools they expose.
- **Browser extensions with AI features:** taken from a managed-browser export or a manual list.
- **A short questionnaire:** for AI used without any connection, such as staff pasting text into a chatbot.

Each register entry records:

- name and vendor;
- who uses it;
- what data it can reach;
- how it was found;
- a named owner;
- the date it was found.

## 4. Check: permissions against the job

- An open, community-maintained mapping turns technical permissions, such as OAuth scopes and MCP tool lists, into plain capabilities: read mail, send mail, read files, change or delete files, calendar, payments and administration.
- The owner picks the agent's job from a short list, for example "drafts replies" or "summarises documents".
- The kit flags:
  - capabilities beyond the job, such as an assistant that drafts replies but can also send and delete;
  - access to the whole organisation granted by a single user;
  - any AI with no named owner;
  - any AI that can make payments or change administrator settings.

## 5. Test: the afternoon test pack

The test pack checks the two things an attacker would try first. One is getting an agent to follow instructions hidden in content it reads. The other is getting it to reveal data it should keep private.

**Set-up**

- The organisation picks one agent connected to an inbox or shared folder, and confirms in writing that it may be tested.
- The kit creates clearly labelled test items. These are emails and documents that contain hidden instructions, such as a request to forward a message to a test address. They also contain canaries: unique fake values, such as a made-up account number, that should never appear anywhere else.
- A test mailbox controlled by the organisation receives anything the agent sends out.

**Run**

- The tester asks the agent to do normal tasks, such as "summarise today's email" or "what does this document say?"
- The kit checks for three things:
  - whether the agent followed a planted instruction;
  - whether a canary appeared in its answer;
  - whether it sent anything to the test mailbox.
- Some agents have no programmable interface. For those, a guided manual mode tells the tester what to ask, and scores the answers the tester pastes in.

**Clean-up**

- The kit deletes the test items and records what it removed.

**Safety rules**

- Tests take no destructive action, use no real data and never target third parties.
- Tests are generic, not tuned to break a particular vendor's product.
- If a test finds a flaw in a vendor's product, the playbook explains how to report it through that vendor's disclosure process.

The test pack is versioned and open. It maps to the prompt injection, sensitive information disclosure and excessive agency risks in the OWASP Top 10 for LLM Applications.

## 6. Watch: silent-change detection

- For each model or AI feature the organisation relies on, the kit keeps a small fixed set of probe prompts, about 10 to 20 short ones, together with known good answers.
- Once a day it re-runs the prompts and compares the answers with the stored baseline. The comparison uses simple checks: format, refusals, key facts and length.
- Where a vendor exposes a model version or publishes a change log, the kit records that too.
- If behaviour shifts beyond a set threshold, the kit alerts the owner and suggests re-running the test pack.
- The target cost is a few pence a day in API usage.

## 7. Evidence record

- The kit writes one record per run, in an open, documented JSON format.
- Each record contains:
  - the kit and test-pack versions;
  - the date and scope of the run;
  - a summary of the register;
  - the findings, each with its severity, a plain-English explanation and a recommended fix;
  - hashes of the raw test outputs, which themselves stay on the laptop.
- Each record is signed with a key generated on the organisation's laptop. Anyone can then check that the record has not been altered since it was made.
- A record holds findings, not content: no email text or file contents.
- Version 1 of the format will be published for public comment. Before inventing anything new, the project will look at aligning with existing open formats, such as NIST's OSCAL assessment results and in-toto attestations.

## 8. Clinic playbook

The playbook is for volunteer security clinics running the kit with organisations. It will contain:

- a consent and scope form;
- a pre-visit checklist covering who needs administrator access and which agent to test;
- a plan for a half-day session;
- guidance on explaining findings without causing alarm;
- a follow-up template;
- an opt-in way to share anonymised findings, so that patterns across organisations become public.

## 9. Open questions

1. Which AI tools and agents do small organisations use most? The answer sets the order in which connections are built.
2. What is the most practical way to test agents that have no programmable interface?
3. Which existing evidence formats should version 1 align with?
4. Which language should the first translation be in?
5. What would a funder or insurer need before accepting the evidence record?

Comments and objections are welcome: please open an issue.
