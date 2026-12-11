# Jira ticket template

Use exactly this structure for each ticket.

---

## [EPIC] <CR-ID>: <CR title>

**Business goal:** <one or two sentences>
**Scope:** <in scope> · **Out of scope:** <out of scope>
**Source:** <CR document name, version, date>
**Child tickets:** <list>

---

### <TICKET-#> [Story | Task] <Short imperative title>

**Type:** Story | Task | Sub-task  ·  **Priority:** Highest/High/Medium/Low  ·  **Story points:** <n>
**Labels:** salesforce, <cr-id>, <area e.g. flow / apex / lwc / security / data>
**Components:** <Salesforce cloud/module>
**Dependencies:** Blocked by <TICKET-#> / none
**CR reference:** <section / page>

**User story** (Stories only)
As a <persona/profile>, I want <capability> so that <business value>.

**Background**
<Why this is needed, 2–4 lines, in plain language.>

**Technical requirements**
| # | Object | Component | Specification |
|---|--------|-----------|---------------|
| 1 | `Object__c` | Custom field | `Field__c`, Picklist (Values: A, B, C), required on layout, default A |
| 2 | `Object__c` | Record-triggered Flow (after save, on create/update) | Entry: `Status__c` changed to 'Approved' → … |
| 3 | — | Permission set `PS_Name` | Read/Edit on `Field__c` for <profile/persona> |

**Security & access:** <profiles / permission sets / FLS / sharing>
**Data / migration:** <backfill, data load, none>
**Assumptions:** <list or "None">

**Acceptance criteria**
1. **Given** <precondition>, **when** <action>, **then** <expected, specific result>.
2. **Given** …, **when** …, **then** the record is not saved and the error "<exact message>" is shown on `Field__c`.
3. **Given** a user without `PS_Name`, **when** they open the record, **then** `Field__c` is not visible.
4. **Given** 200 records are updated via Data Loader, **when** the update runs, **then** all succeed with no governor-limit errors.

**Test notes:** <profiles to test as, test data needed, sandbox>
**Definition of done:** Built in sandbox · peer reviewed · Apex tests ≥ 85% (if Apex) · ACs pass in QA/UAT · deployment steps documented.
