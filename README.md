# Sofotonic AI SharkFlow

Sofotonic AI SharkFlow is an **n8n form-based startup review workflow**. A founder submits a pitch through an n8n form; the workflow saves the submission to Google Sheets, runs funding, technical, and marketing reviews in parallel, asks a final evaluator for a verdict, applies score guardrails, and sends a report through configured notification channels.

> **Use of AI:** Scores, recommendations, and any funding or equity figures are AI-generated assessments for human review. They are not investment advice, an offer, or a funding commitment.

## Workflow at a glance

1. The **Startup Submission** form collects the startup details.
2. **Save Idea to Sheet** appends the submission to the configured Google Sheets tab.
3. **Validate and Normalize** checks the submission and creates a text brief for the agents.
4. The Funding and Investor, Senior Developer, and Marketing and Market Research agents evaluate the brief in parallel using Groq chat models.
5. The workflow checks that all three agents returned parseable output with a score from 0 to 100. If an agent result is missing or invalid, it records an incomplete evaluation.
6. The Final Shark Evaluator recommends `FUNDING`, `OFFER`, or `REJECTION`. A code node applies deterministic score and risk caps before selecting a report.
7. The workflow sends the report through the configured email and Discord nodes and appends the outcome and notification status to Google Sheets.
8. A separate error-trigger workflow emails the configured administrator when an execution fails.

## Form fields and validation

The form currently defines these fields:

| Field | Form required? | Workflow validation |
| --- | --- | --- |
| Name | Yes | Must be non-empty |
| Email | Yes | Form uses an email field; custom validation does not inspect it |
| Pitch | Yes | Must be non-empty |
| Category | No | No additional validation |
| Stage | Yes | Must be `Idea`, `MVP`, `Early Traction`, or `Growth` (case-insensitive) |
| Problem | No | No additional validation |
| Solution | No | No additional validation |
| Ask (PKR) | Yes | Must be numeric |
| Equity (%) | Yes | Must be numeric and between 0 and 100 |

**Stage mismatch to be aware of:** the form offers `Other`, but the validation code rejects it. Select one of the four supported stages for a submission to proceed. Although the form marks Email, Stage, Ask, and Equity as required, the custom validator only explicitly requires Name and Pitch; numeric validation rejects non-numeric Ask or Equity values, while a blank value is not rejected by that code.

The form endpoint path in the workflow is `sharkflow-pitch`. Use the production form URL shown by your n8n instance after the workflow is activated; the URL depends on your n8n host and deployment mode.

## Evaluation and decision rules

- Weighted score: **Funding 35%, Technical 30%, Marketing 35%**, rounded to one decimal place.
- Any score below 45 overall, or below 25 in any individual area, caps the verdict at `REJECTION`.
- Any score below 70 overall, or below 45 in any individual area, caps the verdict at `OFFER`.
- A critical technical or market risk caps a verdict at `OFFER`.
- These rules can lower the final evaluator's recommendation; they cannot raise it.
- Funding and equity suggestions are included only when supported by the final evaluator's output, and are labeled as AI-generated estimates or suggestions.

The specialist prompts tell the agents to treat missing information as unknown and not invent financial figures, market statistics, competitor facts, or technical details. The linked business plan/PDF field from the earlier version is **not** part of this form workflow.

## Google Sheets

The workflow writes to Google Sheets tabs configured in the export:

- **Appending Data** — form submissions.
- **Marks Invalid Data** — submissions that fail custom validation.
- **Result** — completed evaluations and notification status.
- **Results** — incomplete evaluations (`Name`, `Decision`, `Reason`, `Time`).

The first three Sheets nodes use auto-map input data. Ensure their target tabs have headers matching the fields supplied by their respective nodes, and verify the selected spreadsheet and tabs in n8n before running the workflow. The incomplete-evaluation node uses the `Results` tab, while completed results use `Result`; these are separate tabs and the names are case-sensitive.

## Requirements

- An n8n instance with Form Trigger, Google Sheets, Code, IF, Merge, Switch, Gmail, Discord, and LangChain nodes.
- Google Sheets OAuth credentials with access to the configured spreadsheet.
- Groq credentials for the specialist chat model `openai/gpt-oss-120b`.
- A model/credential configured on the **Final Shark Model** node. The current export names `meta-llama/llama-prompt-guard-2-86m`; verify that this is the intended chat model and is available to your Groq account before activation.
- Gmail credentials for reports and error alerts.
- A Discord credential/webhook if Discord reports are enabled.

## Import and configure

1. Import `Sofotonic AI SharkFlow.json` into n8n.
2. Review the **Startup Submission** form fields, including the `Other` stage mismatch described above.
3. Open each Google Sheets node and select the spreadsheet and correct tabs. Confirm the headers support the node's mapped input fields.
4. Set up Google Sheets and Groq credentials on the relevant nodes. Confirm the model configured on **Final Shark Model** is valid for your account.
5. Review the report recipient in **Send Email** and the administrator recipient in **Send Error Alert**. The form collects a submitter email, but the report node uses its own configured recipient; confirm the actual delivery behavior in n8n.
6. Configure Discord credentials/webhook and choose whether email and Discord are enabled in **Notification Config**. Both switches are currently set to `true` in the workflow.
7. Verify all destinations and test with a non-sensitive sample submission before inviting founders to use the form.

The JSON export contains environment-specific spreadsheet references, credential references, webhook configuration, and recipient settings. Treat it as sensitive. Replace values with credentials and destinations you control, and rotate any webhook that has been exposed.

## Known workflow limitations

- Duplicate detection is not implemented: `Validate and Normalize` currently sets `duplicate` to `false`, so submissions are not deduplicated.
- The form offers `Other` as a stage, but validation rejects it.
- The form asks for the submitter's email, but the report recipient is configured on the Gmail node; verify whether reports are intended for the founder, an internal reviewer, or both.
- Completed evaluations append to the `Result` tab, whereas incomplete evaluations append to `Results`. They do not update the original submission row.
- Email is sent before Discord and before the completed result is appended. A downstream notification or sheet failure can therefore occur after an email has already been sent.
- The submission is saved before custom validation, so invalid submissions are still present in the submissions tab as well as the invalid-data tab.
- The linked PDF behavior documented in older versions does not apply: this form does not accept a PDF URL or download/parse a document.
- AI analysis can be incorrect or incomplete. Review the source submission, data gaps, risk flags, and any estimates before making business or investment decisions.

## Privacy and security

Startup pitches and contact details are sent to the configured AI provider and Google Sheets, and evaluation reports may be sent to configured email and Discord destinations. Share the form only after confirming credentials, access controls, retention settings, and recipients are appropriate for the data you collect. Do not commit real API keys, OAuth secrets, or live webhook URLs to a public repository.
