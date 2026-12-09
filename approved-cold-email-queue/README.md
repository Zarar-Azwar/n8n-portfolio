# Approved Cold Email Queue with Rate Limit

[Back to all workflows](../README.md)

On a schedule, this workflow reads an email queue in Google Sheets, sends approved plain-text messages through Gmail, and marks each successful row as sent. It sends one message at a time and pauses between messages.

Workflow file: [workflow.json](workflow.json)

## How it works

1. **Set Timer** starts the workflow every 6 hours.
2. **Get Emails** reads the queue sheet.
3. **Limit** keeps at most 5 rows for that run.
4. **Loop Over Items** handles those rows one by one.
5. **If** keeps a row only when all of these are true:
   - `Email Address` is present
   - `Approved to Send` is exactly `Yes`
   - `Email Subject` is present
   - `Email Body` is present
   - `Email Address` looks like an email address
6. **Send Email** sends the subject and body as plain text to that address.
7. **Update Records** finds the same `Email Address` and sets `Email Sent` to `Yes`.
8. **Wait** pauses 10 seconds, then the loop continues with the next row.

```text
Schedule (every 6 hours)
        ↓
   Read sheet
        ↓
  Limit to 5 rows
        ↓
 Loop one row at a time
        ↓
 If approved and complete
        ↓
   Send with Gmail
        ↓
 Set Email Sent = Yes
        ↓
  Wait 10 seconds
        ↓
      next row
```

## What you need

- Google Sheets credential
- Gmail credential
- A spreadsheet used only for this queue
- Reviewed recipient, subject, and body values before any row is approved

## Sheet columns

Use these headers in the first row:

| Column | Used for |
| --- | --- |
| `Name` | Stored on the row. Not inserted into the email by this workflow |
| `Email Address` | Recipient. Also the value used to find the row after sending |
| `Email Subject` | Message subject |
| `Email Body` | Plain-text message |
| `Approved to Send` | Must be `Yes` or the row is skipped |
| `Email Sent` | Set to `Yes` after Gmail succeeds |
| `Sent on` | Present in the sheet layout. This workflow does not fill it |
| `Message Id` | Present in the sheet layout. This workflow does not fill it |

`Email Address` should be unique. The update matches on that column, so two rows with the same address can be updated together.

## Setup

1. Import [workflow.json](workflow.json).
2. Point **Get Emails** and **Update Records** at the same spreadsheet and tab.
3. Connect Google Sheets and Gmail.
4. Add a test row with your own mailbox. Leave `Approved to Send` as `No` until the text is final, then set it to `Yes`.
5. Run the workflow manually once and confirm one email arrives and `Email Sent` becomes `Yes`.
6. Activate it when the schedule, limit, and mailbox are correct.

## Things to know

- A run sends at most 5 messages, with 10 seconds between them.
- A row is not sent unless `Approved to Send` is `Yes` and the address, subject, and body are filled in.
- The read step in this export does not skip rows already marked `Email Sent = Yes`. Add that filter on **Get Emails** if you do not want a later run to send the same approved rows again.
- Rows that fail the If check are skipped. They are not marked with an error.
- Send only messages you are allowed to send, and keep an opt-out path for real outreach.
