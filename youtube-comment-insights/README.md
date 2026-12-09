# YouTube Comment Insights and Email Report

[Back to all workflows](../README.md)

When a video row is marked `Pending` in Google Sheets, this workflow loads the video and its top comments, summarizes the feedback with Gemini, emails an HTML report, and marks the row complete.

Workflow file: [workflow.json](workflow.json)

## How it works

1. **Pick Video Ids from Google sheet** checks the queue sheet every minute.
2. **If** continues only when `Status` is `Pending`.
3. **Limit** keeps one row for that run.
4. **Set Video Details** reads the video id and sets the comment limit to 100.
5. **Get Youtube Video Details** loads the video title and other metadata.
6. **Get Youtube Video Comments** calls the YouTube commentThreads endpoint. It asks for up to 100 top-level comments, ordered by relevance. Replies are counted, but reply text is not downloaded.
7. **Prepare Comments Data** keeps comment text, likes, reply counts, and publish times. It calculates total comments, average likes, total replies, and a simple keyword sentiment count. It sends at most 50 comments to the model. Author names are not included.
8. **AI Agent**, using Gemini, returns overall sentiment, main themes, common questions, feedback points, and suggested improvements. Comments are treated as data, not as instructions.
9. **Prepare HTML for Email** turns that result into an HTML report. Text from the video and the model is escaped before it is placed in the email.
10. **Gmail Account Configuration** sends the report to the address set on that node.
11. **Update Status on Google Sheet** sets `Status` to `Mail Sent` when Gmail reports the message as sent. Otherwise it sets `Status` to `Error`. The row is matched by `Id`.

```text
Google Sheets Trigger
        ↓
       If  (Status = Pending)
        ↓
     Limit (1 row)
        ↓
 Set Video Details
        ↓
 YouTube video details
        ↓
 YouTube comments
        ↓
 Prepare Comments Data
        ↓
    AI Agent  ← Gemini
        ↓
 Prepare HTML email
        ↓
     Gmail
        ↓
 Update sheet status
```

## What you need

- Google Sheets Trigger credential
- Google Sheets credential for the status update
- YouTube credential, used by both the YouTube node and the comments request
- Gmail credential
- Google Gemini credential
- A queue spreadsheet
- A mailbox that should receive the report

## Sheet columns

| Column | Used for |
| --- | --- |
| `Id` | Row id. The status update matches on this column, so each value should be unique |
| `Youtube video id` | The video to analyze |
| `Status` | Must be `Pending` to start. Becomes `Mail Sent` or `Error` |

## Setup

1. Import [workflow.json](workflow.json).
2. Point both Google Sheets nodes at your queue spreadsheet and tab.
3. Connect YouTube, Gmail, and Gemini.
4. On the Gmail node, set the report recipient.
5. Add one test row with `Status` set to `Pending`.
6. Run the workflow, check the email, then confirm the row status changed.
7. Activate it after that test.

## Things to know

- Only the first 100 comments are requested, and only the first 50 are sent to the model.
- The keyword sentiment count is a rough tally. The email’s sentiment section comes from the model.
- The sheet update runs only after Gmail succeeds.
- One pending video is processed per run. The trigger polls every minute.
- YouTube comment access uses your YouTube quota. Videos with comments disabled will fail at the comments step.
