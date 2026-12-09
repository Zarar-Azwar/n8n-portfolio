# Interview Scheduling and Candidate Email

[Back to all workflows](../README.md)

When a new candidate row appears in Google Sheets, this workflow picks the next standard interview time, creates a Google Calendar event, drafts a short invitation with Gemini, and sends that invitation with Gmail.

Workflow file: [workflow.json](workflow.json)

## How it works

1. **Google Sheets Trigger** checks the candidate sheet every minute.
2. **Code** checks that the row has a name and a valid email. It then picks the next Monday, Wednesday, or Friday at 3:00 PM, Asia/Karachi. It skips today. The event length is one hour. This step does not look at the calendar to see if that time is free.
3. **Google Calendar** creates the event, invites the candidate, and sends calendar updates.
4. **Basic LLM Chain** asks Gemini to write a short professional email. It may use only the candidate name, education, calendar link, and scheduled time. The **Structured Output Parser** requires the model to return JSON with one field, `body`.
5. **Gmail** sends that body to the candidate. The subject is `Interview Details`.

```text
Google Sheets Trigger
        ↓
      Code
        ↓
 Google Calendar
        ↓
 Basic LLM Chain  ← Gemini chat model
        ↑            ← Structured Output Parser
      Gmail
```

## What you need

- Google Sheets Trigger credential
- Google Calendar credential
- Gmail credential
- Google Gemini credential
- A Google Sheet with a tab for interview candidates
- A calendar you are willing to create events on
- A mailbox you are willing to send from

## Sheet columns

| Column | Used for |
| --- | --- |
| `NAME` | Candidate name and calendar event title |
| `EMAIL` | Calendar guest and email recipient |
| `EDUCATIONAL` | Education line in the email prompt |

The first row must be these headers. A row without `NAME`, or with an invalid `EMAIL`, stops at the Code node.

## Setup

1. Import [workflow.json](workflow.json).
2. On the Google Sheets Trigger, choose your spreadsheet and the candidate tab.
3. On Google Calendar, choose your calendar.
4. Connect Gmail and Gemini on their nodes.
5. In the LLM prompt, replace the sender name and company placeholders with your own.
6. Run it once with a test row and a test mailbox.
7. Activate the workflow when the test event and email look right.

## Things to know

- The time rule is fixed: next Monday, Wednesday, or Friday at 3:00 PM Asia/Karachi. It does not check whether you are already busy.
- Creating the event and sending the email both happen as soon as a new row is seen. There is no approval step.
- The sheet is polled every minute, so leave the workflow inactive until the sheet and mailbox are the ones you mean to use.
