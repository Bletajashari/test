# Jira ticket template (single ticket per CR)

Use exactly this structure. One ticket only: no Epic, no child tickets.

---

# [Story] <Short imperative title of the CR>

**Type:** Story · **Priority:** <Highest/High/Medium/Low> · **Story points:** <n>
**Labels:** salesforce, <cr-short-name>
**CR reference:** <CR document name, version, date>

**User story**
As a <persona>, I want <capability> so that <business value>.

---

## Requirements

**Data model**
- <Object/field API name, type, values, default, required/unique>
- …

**Automation**
- <Flow/trigger: object, timing, entry criteria, logic, error handling, bulk-safe>
- …

**<Business rules / Validation / Calculations>**
- …

**User interface**
- <Record page, Path, Dynamic Forms, related lists, LWC, Experience Cloud>
- …

**Reporting**
- <List views, report types, reports, dashboards, folder access>
- …

**Security**
- <Custom permission, permission set / group, FLS, sharing, who has no access>
- …

**Go-live**
- <Data backfill/migration, deployment order, post-deploy steps, regression>
- …

(Leave out any group the CR doesn't need.)

---

## Acceptance Criteria

1. **Given** <precondition>, **when** <action>, **then** <specific expected result>.
2. **Given** …, **when** …, **then** the record is not saved and the error "<exact message>" is shown.
3. **Given** a user without `<Permission_Set>`, **when** they open the record, **then** <field/section> is not visible.
4. **Given** 200 records are updated in one transaction, **when** the automation runs, **then** all succeed with no governor-limit errors.
…

---

## Assumptions and open questions
- <Assumption or question for the business>
