# Make scenario setup

## Use case and categories

**Business:** Northstar Fitness, a fictional neighborhood gym.

- **urgent** — an injury, immediate safety concern, or facility hazard that needs prompt staff attention.
- **membership** — questions about membership prices, joining, renewal, cancellation, or billing.
- **general** — questions about hours, classes, equipment, location, and other non-urgent gym information.

## Prerequisites

- Make account
- Gemini API key
- Personal Google account with Sheets and Gmail access (not a university account)

Enter credentials only in the relevant Make connection screens. Do not send them in chat or put them in screenshots. Keep the custom webhook URL private.

## 1. Create the log

Create a Google Sheet named **Agent Log**, with a tab named `Sheet1`. Put these exact headers in row 1, columns A-E:

`Name | Message | Category | Reason | Reply`

`agent-log-headers.csv` contains the same header row for convenient import.

## 2. Create and test the webhook

1. Create a new Make scenario and add **Webhooks > Custom webhook**.
2. Add and save a webhook. Keep its URL private.
3. Click **Run once** so Make listens.
4. Send a test request from a browser by adding URL-encoded query parameters to your private webhook URL:

   `?name=Sam&message=What time does the gym open on Saturday%3F`

5. Confirm the webhook output contains `name` and `message`. Use **Run once** before each later test as well.

## 3. Add Gemini

1. Add **Google Gemini AI > Generate a response** after the webhook.
2. Create the Gemini connection inside Make using your own API key; select an available Flash model.
3. Add one User message. In its text part, write:

   `Name: ` followed by the mapped webhook `name` token

   `Message: ` followed by the mapped webhook `message` token

4. Paste the contents of `system-prompt.txt` into the system instructions.
5. Run a test and inspect the module output. Confirm `category`, `reason`, and `reply` are separate JSON fields. If the module returns only a text block, add Make's JSON Parse module after Gemini and map its parsed fields downstream.

## 4. Log every message

1. Add **Google Sheets > Add a Row** after Gemini.
2. Connect your personal Google account and select `Agent Log` > `Sheet1`.
3. Set **Table contains headers** to Yes.
4. Map fields:

   | Sheet column | Source |
   | --- | --- |
   | Name | Webhook `name` |
   | Message | Webhook `message` |
   | Category | Gemini `category` |
   | Reason | Gemini `reason` |
   | Reply | Gemini `reply` |

5. Run once and confirm a row is appended.

## 5. Route urgent messages to Gmail

1. Add a **Router** after Google Sheets.
2. Add a Gmail module (**Send an email**) on the urgent route, connected to your own personal Gmail. Address it to yourself.
3. Set subject to `Urgent: ` plus the mapped webhook name.
4. Include the incoming message, Gemini reason, and Gemini reply in the email body.
5. Set the filter on the line from Router to Gmail:
   - Left operand: Gemini `category`
   - Operator: **Equal to (case insensitive)**
   - Right operand: `urgent`
6. Test an urgent message and a non-urgent message separately. The urgent message should add a row and send an email; the non-urgent message should add a row but not send an email.

## 6. Run the test plan

Run each row in `test-cases.csv` as a separate test. Click **Run once** before sending each request. Use the actual observed Gemini category in the AI category column, then mark whether it agrees with the expected category. Include the resulting rows in the Sheet; do not type test data into the log as if it came from a live execution.

If a result is wrong, refine category definitions in the system prompt and repeat the affected tests. Do not change the urgent filter to compensate for a classification error.

## Evidence and submission

Capture genuine screenshots showing:

1. The Agent Log sheet with at least four rows.
2. The full Make scenario.
3. The urgent email and the Router filter.

Before capturing, hide or crop the webhook URL, API key, personal email addresses if desired, and any other private information. Add the screenshots and your own 3–4 sentence reflection to `submission-draft.pdf` (or transfer its contents to a Google Doc). Do not present illustrative sample output as a live run.

## Safe handling

This is a routing and drafting assistant, not a medical service. It must not diagnose, recommend treatment, promise availability, or invent prices, hours, or policies. For serious immediate danger, the draft directs the sender to local emergency services; the Gmail route alerts the gym owner. The automated reply is not sent to the customer in this worksheet scenario.
