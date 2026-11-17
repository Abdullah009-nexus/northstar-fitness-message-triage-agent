# Northstar Fitness Message Triage Agent

A no-code customer-message triage workflow built with **Make**, **Google Gemini**, **Google Sheets**, and **Gmail**. It classifies incoming gym inquiries, drafts a concise response, records each result, and emails the gym owner when a message needs urgent attention.

> **Project status:** Setup and submission materials are provided; the connected Make scenario has not been run from this repository. The included PDF is a draft and still needs authentic screenshots, live test results, and a personally written reflection.

## Workflow

```mermaid
flowchart LR
    A[Custom Webhook] --> B[Gemini: classify and draft]
    B --> C[Google Sheets: log message]
    C --> D{Router}
    D -->|category = urgent| E[Gmail: notify owner]
    D -->|other categories| F[No email]
```

### Classification

The agent uses three categories:

| Category | Meaning |
| --- | --- |
| `urgent` | An injury, immediate safety concern, or facility hazard needing prompt staff attention. |
| `membership` | Membership pricing, joining, renewal, cancellation, or billing questions. |
| `general` | Hours, classes, equipment, location, and other non-urgent questions. |

Northstar Fitness is a **fictional** neighborhood gym used to demonstrate the assignment. The prompt avoids inventing business details or giving medical advice. Urgent messages are routed to the owner; the drafted reply is logged and is not automatically sent to the customer in this workflow.

## Repository contents

| File | Purpose |
| --- | --- |
| [`make-setup.md`](make-setup.md) | Step-by-step scenario setup, module mapping, filter configuration, and evidence checklist. |
| [`system-prompt.txt`](system-prompt.txt) | Gemini system instructions; paste into the Gemini module in Make. |
| [`test-cases.csv`](test-cases.csv) | Five test messages, expected categories, and columns for recording live results. |
| [`agent-log-headers.csv`](agent-log-headers.csv) | Header row for the Google Sheets Agent Log. |
| [`sample-gemini-output.json`](sample-gemini-output.json) | Example JSON shape for an urgent message; illustrative, not a live model response. |
| [`submission-draft.pdf`](submission-draft.pdf) | Printable assignment report draft with spaces for real evidence and a personal reflection. |

## Requirements

- Make account
- Gemini API key and a Gemini Flash model available in Make
- Personal Google account with Google Sheets and Gmail access (the worksheet recommends avoiding university accounts)

Connect accounts **directly in Make**. Never commit or share an API key, webhook URL, OAuth token, or private customer data.

## Quick start

1. Create a Google Sheet named **Agent Log** with a tab called `Sheet1`. Put the columns from `agent-log-headers.csv` in row 1.
2. In Make, create a scenario with **Webhooks > Custom webhook** and save the generated URL privately.
3. Add **Google Gemini AI > Generate a response**. Connect Gemini, insert the webhook `name` and `message` as mapped fields in a user message, and paste in [`system-prompt.txt`](system-prompt.txt) as the system prompt.
4. Add **Google Sheets > Add a Row**. Map the webhook name and message, plus Gemini's category, reason, and reply, to the matching columns.
5. Add a **Router** after Sheets. On the Gmail route, add **Gmail > Send an email** and set a filter where Gemini `category` **Equal to (case insensitive)** `urgent`. Address the notification to yourself.
6. Click **Run once** before each test. Follow [`make-setup.md`](make-setup.md) and record actual results in [`test-cases.csv`](test-cases.csv).

Do not treat the sample JSON or expected test categories as evidence of a live run. Verify the Gemini module returns structured fields; if it returns only a text block, parse that JSON in Make before mapping it to Sheets and the Router filter.

## Validation and submission

Run each test separately and verify:

- The webhook receives `name` and `message`.
- Gemini returns a category, reason, and reply in the required JSON shape.
- Every test creates a row in Agent Log.
- Only an `urgent` category passes the Gmail filter.
- At least four real rows are visible in the log.

For the assignment, add genuine screenshots of the log, complete Make scenario, and urgent email plus Router filter. Hide the webhook URL and API key. Finish the PDF or Google Doc with the observed test results and a **3–4 sentence reflection written by you**. The report draft intentionally marks these items as incomplete.

## Limitations

- This repository contains configuration and handoff materials, not a deployed or exported Make blueprint.
- Make, Google, and Gmail connections must be configured by the account owner.
- The workflow is a prototype, not an emergency-response or medical service. For immediate danger, contact local emergency services; do not rely on an automated workflow.

