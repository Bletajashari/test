# Business need → Salesforce component checklist

Use this to decide how each CR need is built. Prefer the first option that fits.

| Business need in the CR | Usually built with | Spec details to capture |
|---|---|---|
| Store new information | Custom field (or custom object if 1-to-many / own lifecycle) | API name, type, length, picklist values, required, unique, default, help text, history tracking |
| Relate records | Lookup vs. Master-Detail | Cascade delete? Roll-ups needed? Sharing inherited? |
| Calculated value | Formula field → Roll-up summary → Flow → Apex | Formula, null handling, recalculation timing |
| "Must not save if…" | Validation rule | Rule formula, error message text, error location, bypass (e.g. integration user custom permission) |
| Automatic update / task / email when something happens | Record-triggered Flow (before-save for same-record updates, after-save for related records/emails) | Object, trigger event, entry criteria, actions, fault path |
| Scheduled / batch processing | Scheduled Flow → Batch/Schedulable Apex for volume | Schedule, volume, error handling |
| Approval steps | Approval Process or Flow Orchestration | Approvers, steps, recall, locked fields |
| Complex logic, callouts, high volume | Apex trigger (one per object, handler pattern) / class | Bulkification, limits, test classes, error handling |
| Custom UI | Lightning record page + Dynamic Forms → Screen Flow → LWC | Placement, visibility rules, mobile? |
| Who can see / edit | Permission sets / permission set groups, FLS, sharing rules, OWD, record types | Personas → perm sets; avoid profile changes |
| Different processes per type | Record types + page layouts + picklist per record type | Record type assignment by persona |
| Reports / dashboards | Report types, reports, dashboards | Filters, groupings, folder & access |
| Integration with another system | Named Credential + External Credential, Platform Events, REST/SOAP API, MuleSoft, middleware | Direction, frequency, auth, payload/field mapping, error/retry, integration user |
| Data load / backfill | Data Loader / Data Import Wizard / script | Volume, mapping, order, rollback plan |
| Notifications | Email alerts / templates, custom notifications, Slack | Recipients, template, trigger condition |
| Audit | Field history tracking, Shield Field Audit Trail | Fields, retention |

## Always consider
- Impact on existing automation on the same object (order of execution, recursion).
- Bulk: behaviour when 200 records are inserted/updated at once.
- Integration users and data loads bypassing validation where needed.
- Sandbox → UAT → Production deployment path and post-deployment manual steps.
- Regression risk: which existing features/tests could break.
