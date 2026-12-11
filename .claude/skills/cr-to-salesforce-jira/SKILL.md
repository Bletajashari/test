---
name: cr-to-salesforce-jira
description: Turn a Change Request (CR) PDF into technical Salesforce requirements, written as a single Jira-ready ticket with bullet-pointed requirements and a separate Given/When/Then acceptance criteria section. Use when the user uploads or points to a CR, change request, BRD or requirements PDF and asks for Salesforce requirements, Jira tickets, user stories, a backlog, or acceptance criteria. Can optionally create the ticket in Jira.
---

# CR PDF → Salesforce technical requirements → Jira tickets

You take a business Change Request (usually a PDF) and produce a set of
technical Salesforce requirements, written up as one Jira ticket that a Salesforce admin or developer can pick
up and build: bulleted requirements plus a separate section of testable
acceptance criteria.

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

## Step 4 — Write ONE Jira ticket

Produce a **single ticket** for the whole CR. Do not split it into an Epic,
Stories, Tasks or Sub-tasks unless the user explicitly asks.

- Put **all** technical requirements on the one ticket as **bullet points**,
  grouped under short bold sub-headings (e.g. Data model, Automation,
  Delay/business rules, User interface, Reporting, Security, Go-live).
- Keep each bullet concrete: object/field API names, types, picklist values,
  Flow trigger and logic, permission set names.
- Suggest one story point estimate and priority for the ticket.

Use the exact format in `references/ticket-template.md`.

## Step 5 — Acceptance criteria rules

Acceptance criteria go in their **own separate section** after the requirements,
as one numbered list in **Given / When / Then** form:
- Cover the **happy path**, **negative/validation** cases, **edge cases**
  (blank values, bulk updates of 200 records, out-of-order events) and
  **security** (a user without the permission can't see/edit).
- Make each one **testable and specific**: exact field names, values,
  error messages and the profile or persona involved.
- Cover every requirement group with at least one criterion.

## Step 6 — Output

1. Write the full result to a Markdown file in the working directory:
   `CR-<id-or-short-name>-jira-tickets.md`, containing:
   - The single ticket in template format (summary, user story, bulleted
     requirements, separate Acceptance Criteria section, short
     Assumptions & open questions list)
2. In chat, give a short summary of the key components and the open
   questions that need the business's answer.
3. Ask whether to create the ticket in Jira.
4. The output quotes the CR, which may be confidential: don't commit it to
   git unless the user asks and the repository is private.

## Step 7 — (Optional) Create in Jira

Only after the user says yes and gives (or confirms) the project key:
1. Load the Atlassian tools via ToolSearch
   (`select:mcp__Atlassian_MCP__getAccessibleAtlassianResources,mcp__Atlassian_MCP__createJiraIssue,mcp__Atlassian_MCP__editJiraIssue`).
2. Get the `cloudId` and create the one issue. Put the requirements in the
   description, and the acceptance criteria in the project's Acceptance
   Criteria field if it has one (ask if unsure), otherwise as a separate
   section of the description.
3. Report back the created key and link. If the create fails, say why.
