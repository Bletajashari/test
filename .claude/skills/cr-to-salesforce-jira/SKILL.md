---
name: cr-to-salesforce-jira
description: Turn a Change Request (CR) PDF into technical Salesforce requirements, written as Jira-ready tickets (Epic + Stories/Tasks) with Given/When/Then acceptance criteria. Use when the user uploads or points to a CR, change request, BRD or requirements PDF and asks for Salesforce requirements, Jira tickets, user stories, a backlog, or acceptance criteria. Can optionally create the tickets in Jira.
---

# CR PDF → Salesforce technical requirements → Jira tickets

You take a business Change Request (usually a PDF) and produce a set of
technical Salesforce requirements, split into Jira tickets that a Salesforce
admin or developer can pick up and build, each with testable acceptance criteria.

## Step 0 — Data handling check (always)

Before analysing, skim the document. A CR should describe *what to change*,
not contain production data.

- If it contains bulk personal data of Flextrack customers or their end users
  (contact exports, worker/candidate records, ticket dumps, logs with
  identifiers) or **any** highly sensitive data (government IDs, bank/card
  numbers, health info, passwords/API keys/tokens): stop, tell the user that
  customer production data isn't permitted, and ask for a redacted version or
  synthetic/anonymised sample data instead.
- A few named business stakeholders (requester, approver) is fine.

## Step 1 — Extract the text

1. Locate the PDF (path the user gave, or an upload in the working folder).
2. Extract text, keeping layout so tables survive:
   ```bash
   pdftotext -layout "<file>.pdf" /tmp/cr.txt
   ```
   If that's empty or garbled (scanned PDF), fall back to the `anthropic-skills:pdf`
   skill (OCR) or read the PDF pages directly with the Read tool.
3. Read the whole extract. Note page numbers so requirements can cite their source.

## Step 2 — Understand the CR

Capture, briefly, for your own working:
- **CR ID / title / requester / priority / target date** (if present)
- **Business problem & goal** — why the change is wanted
- **Current state vs. desired state**
- **In scope / out of scope**
- **Users / profiles / personas affected**
- **Business rules, calculations, validations, thresholds**
- **Integrations / external systems / data loads**
- **Reporting needs**
- **Open questions, ambiguities, contradictions**

## Step 3 — Translate into Salesforce technical requirements

Map every business need to concrete Salesforce components. Use the checklist in
`references/salesforce-mapping.md`. For each requirement state:

- The **object(s)** (standard or custom, API name e.g. `Placement__c`)
- The **component type** (field, validation rule, Flow, Apex trigger/class, LWC,
  permission set, page layout / Lightning record page, report, integration, etc.)
- **Exact specs**: field API name, data type, length, picklist values, formula,
  required/unique, default, entry criteria, trigger timing (before/after save),
  who sees/edits it (profile, permission set, FLS)
- **Declarative-first**: prefer config (Flow, validation rules, formula fields)
  over Apex; recommend Apex only when there's a clear reason (complex logic,
  bulk volume, callouts, governor limits) and say why.
- **Non-functional**: bulk-safe (200 records), governor limits, sharing/security
  model, test coverage ≥ 75% (aim 85%+) for Apex, deployment notes (change set /
  SFDX package, data migration, post-deploy steps).

Never invent business rules. If the CR is silent or ambiguous, write the
requirement with an explicit **Assumption** or put it under **Open Questions**.

## Step 4 — Split into Jira tickets

- **1 Epic** for the CR.
- **Stories** for user-facing value ("As a … I want … so that …").
- **Tasks / Sub-tasks** for purely technical work (e.g. permission set,
  data migration, integration user setup, deployment).
- Size each ticket so it's buildable and testable on its own (roughly ≤ 1 sprint).
  Split by object/feature, not by layer, where possible.
- Order them by dependency and note `Blocked by` links.
- Suggest story points (Fibonacci 1/2/3/5/8/13) and priority.

Use the exact ticket format in `references/ticket-template.md`.

## Step 5 — Acceptance criteria rules

Every Story/Task gets acceptance criteria in **Given / When / Then** form:
- Cover the **happy path**, **negative/validation** cases, **edge cases**
  (blank values, bulk updates, record type differences) and **security**
  (a user without the permission can't see/edit).
- Make each one **testable and specific** — exact field names, values, error
  messages, which profile.
- 3–8 criteria per ticket is typical.
- Add a short **Test notes** line for QA (test data, profiles to log in as).

## Step 6 — Output

1. Write the full result to a Markdown file in the working directory:
   `CR-<id-or-short-name>-jira-tickets.md`, containing:
   - CR summary (5–8 lines)
   - Requirements traceability table: `Req ID | CR section/page | Salesforce component | Ticket`
   - The Epic, then every ticket in template format
   - Open Questions & Assumptions
   - Deployment / release notes
2. In chat, give a short summary: number of tickets, key components, and the
   open questions that need the business's answer.
3. Ask whether to create the tickets in Jira.

## Step 7 — (Optional) Create in Jira

Only after the user says yes and gives (or confirms) the project key:
1. Load the Atlassian tools via ToolSearch
   (`select:mcp__Atlassian_MCP__getAccessibleAtlassianResources,mcp__Atlassian_MCP__createJiraIssue,mcp__Atlassian_MCP__editJiraIssue`).
2. Get the `cloudId`, create the Epic first, then each Story/Task linked to the
   Epic (parent). Put acceptance criteria in the description (or the project's
   Acceptance Criteria field if it has one — ask if unsure).
3. Report back a table of created keys and links. If any create fails, say
   which and why; don't silently skip.
