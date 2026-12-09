# GrowthPro Lead Qualification & CRM Automation

An automated lead qualification system for a digital marketing agency, built with **GoHighLevel (GHL)** and **n8n**.

When a lead submits the GHL form, n8n receives the data by webhook, validates it, classifies the lead by monthly marketing budget, and writes the result back to GHL as a qualification status, a priority tag and a pipeline opportunity. If anything fails, a second n8n workflow records the failure so it can be investigated.

## Tech Stack

- **GoHighLevel:** CRM, pipeline, custom fields, lead capture form, workflows, emails
- **n8n:** webhook, validation, qualification logic, GHL API calls, error logging
- **GHL API v2** (`services.leadconnectorhq.com`) with header authentication

## Architecture

```
Lead submits GHL form
        |
        v
GHL workflow: create/update contact, store custom fields
        |
        v   (webhook POST)
n8n: GrowthPro Lead Qualification
  Webhook
    > Code in JavaScript       (clean, validate, qualify)
    > Update Contact in GHL    (Qualification Status custom field)
    > Remove Old Priority Tags (so a contact never holds two priorities)
    > Add Tag in GHL           (lead-high / medium / low / needs-review)
    > Prepare Opportunity      (pipeline, stage, value)
    > Create Opportunity in GHL (opportunities/upsert)
        |
        v
GHL workflow: acknowledgement email, sales notification for high priority

Any failed execution
        |
        v
n8n: GrowthPro - Error Logger
  Error Trigger > Code in JavaScript > Insert row (Failed Leads Log)
```

## Workflows in This Repo

| File | Purpose |
|------|---------|
| `GrowthPro Lead Qualification.json` | Main workflow. Receives the lead, validates and qualifies it, updates the contact, applies the tag and creates the opportunity in GHL. |
| `GrowthPro - Error Logger.json` | Error workflow. Runs when the main workflow fails and saves the failure details to an n8n data table called **Failed Leads Log**. |

## How It Works

1. A lead submits the GHL form with: full name, email, phone, company name, website URL, monthly marketing budget, required services and business description.
2. GHL creates the contact (or updates the existing one) and stores the answers in custom fields.
3. A GHL workflow sends the lead data to the n8n webhook, including the `contact_id`.
4. n8n cleans each value. The words `null`, `undefined`, `n/a`, `none` and `-` are treated as empty. The budget has `$`, commas and spaces stripped before it is converted to a number. The email is lowercased.
5. n8n checks the required fields and applies the qualification rules.
6. n8n updates the contact in GHL with the **Qualification Status** custom field.
7. n8n removes any old priority tags from the contact, then adds the correct one. This keeps a returning lead from carrying two priorities.
8. n8n creates the opportunity in the **GrowthPro Sales Pipeline**.
9. GHL sends the acknowledgement email and notifies the sales team when a lead is High Priority.

## Qualification Rules

| Status | Rule | Tag |
|--------|------|-----|
| High Priority | Monthly budget above $2,000 | `lead-high-priority` |
| Medium Priority | Monthly budget from $500 to $2,000 (inclusive) | `lead-medium-priority` |
| Low Priority | Monthly budget below $500 | `lead-low-priority` |
| Needs Review | Any required field missing or invalid | `lead-needs-review` |

**Required fields:** full name, valid email, company name, and a numeric budget of 0 or more.

Validation problems are written into a `problems` field (for example, `Missing company name; Missing or invalid budget`), so a reviewer can see exactly why a lead needs attention.

## Opportunity Handling

- The opportunity is created in **GrowthPro Sales Pipeline**.
- Opportunity name: `Company Name - Required Services` (falls back to the full name, and to "Inquiry" when no service is given).
- Opportunity value: the lead's monthly budget (0 when invalid).
- High and Medium Priority leads are placed in the qualified stage. Low Priority and Needs Review leads are placed in the New Lead stage.
- The `opportunities/upsert` endpoint is used, so a repeat submission from the same contact updates the existing opportunity instead of creating a duplicate.

## GHL Setup

**Pipeline: GrowthPro Sales Pipeline**

New Lead > Qualified > Contacted > Meeting Booked > Proposal Sent > Won > Lost

**Custom fields**

- Company Name
- Website URL
- Monthly Marketing Budget
- Required Services
- Qualification Status
- Business Description

**Tags**

`lead-high-priority`, `lead-medium-priority`, `lead-low-priority`, `lead-needs-review`

## Setup

1. In n8n, import both JSON files (**Workflows > Import from file**).
2. Create an **HTTP Header Auth** credential in n8n for GHL:
   - Name: `Authorization`
   - Value: `Bearer YOUR_PRIVATE_INTEGRATION_TOKEN`
3. Attach that credential to the four HTTP Request nodes: *Update Contact in GHL*, *Remove Old Priority Tags*, *Add Tag in GHL* and *Create Opportunity in GHL*.
4. Replace the placeholder IDs with your own:
   - `pipelineId`, `locationId` and the two `pipelineStageId` values in the **Prepare Opportunity** node
   - the custom field `id` for Qualification Status in the **Update Contact in GHL** node
5. In the main workflow, open **Settings** and set **Error Workflow** to *GrowthPro - Error Logger*.
6. In n8n, create a data table named **Failed Leads Log** with these string columns: `failed_at`, `workflow`, `failed_node`, `error_message`, `execution_url`, `status`. Then point the **Insert row** node at it.
7. Copy the **production** webhook URL from the Webhook node and paste it into the webhook action of the GHL workflow.
8. Map the form fields in the webhook payload: `contact_id`, `full_name`, `email`, `phone`, `company_name`, `website_url`, `monthly_budget`, `required_services`, `business_description`.
9. Activate both n8n workflows and publish the GHL workflow.

## Test Scenarios

| # | Scenario | Expected result |
|---|----------|-----------------|
| 1 | Budget of $3,000 | High Priority, `lead-high-priority` tag, opportunity created, sales team notified |
| 2 | Budget of $1,000 | Medium Priority, `lead-medium-priority` tag, opportunity created |
| 3 | Budget of $300 | Low Priority, `lead-low-priority` tag, opportunity created in New Lead |
| 4 | Missing required information | Needs Review, `lead-needs-review` tag, reason stored in `problems` |
| 5 | Existing contact submits another inquiry | Same contact updated, old priority tag replaced, no duplicate contact or opportunity |
| 6 | Webhook or API failure | Execution fails, Error Logger saves a row in **Failed Leads Log** |

## Error Handling

- **Bad data does not crash the flow.** Missing or invalid fields send the lead to *Needs Review* with the reason recorded.
- **Failed API or webhook calls are logged.** The main workflow points to the Error Logger, which stores the time of failure, the workflow name, the failed node, the error message, a direct link to the execution and a status of `To investigate`.
- **Investigating a failure:** open the **Failed Leads Log** data table, click the `execution_url`, and inspect or re-run the execution in n8n.
- The *Remove Old Priority Tags* node is set to continue on error, so a missing old tag never blocks the lead from being tagged and getting an opportunity.
- Note: n8n runs the error workflow for production executions (webhook-triggered), not for manual test runs from the editor.

## Security

- No API keys or access tokens are stored in this repository. Authentication uses an n8n credential, which is referenced by name only.
- Do not commit screenshots that show tokens or the credential value.
- The webhook URL acts as an entry point. Regenerate the webhook path before using this in production and keep the production URL private.

## Issues Encountered and Fixes

| Issue | Resolution |
|-------|------------|
| GHL sends the payload under `body`, and empty fields arrive as the text "null" | The Code node reads `$json.body` and treats `null`, `undefined`, `n/a`, `none` and `-` as empty |
| Budgets arrive as text such as "$2,500" | Symbols, commas and spaces are stripped, then the value is converted to a number |
| A returning lead could end up with two priority tags | The old priority tags are removed before the new one is added |
| A repeat submission could create duplicate opportunities | `opportunities/upsert` is used so the existing opportunity is updated |
| A failed tag removal could stop the whole run | The removal node is set to continue on error |
| Failures were hard to trace | A dedicated Error Logger workflow saves each failure with a link to the execution |

## Author

**Ali Hassnain Bhatti**
AI Automation Engineer
