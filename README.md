# n8n Workflows

Five n8n workflows. Each folder has the workflow file and a short guide that explains what it does, how it runs, and what you need before you turn it on.

Import a workflow in n8n with **Workflows → Import from File**, then open that folder’s `workflow.json`. After import, connect your own accounts on each node. These workflows are saved as inactive.

| Workflow | What it does | Guide |
| --- | --- | --- |
| Interview scheduling | Reads a new candidate row, books the next interview slot, and emails the candidate | [interview-scheduling](interview-scheduling/README.md) |
| YouTube comment insights | Reads a queued video, summarizes comments, and emails a report | [youtube-comment-insights](youtube-comment-insights/README.md) |
| Approved cold email queue | Sends approved sheet rows on a schedule, a few at a time | [approved-cold-email-queue](approved-cold-email-queue/README.md) |
| Company knowledge assistant | Indexes new Google Drive files and answers questions from those files | [company-knowledge-assistant](company-knowledge-assistant/README.md) |
| YouTube transcript summary | Accepts a YouTube link, summarizes the transcript, and writes it to a Google Doc | [youtube-transcript-summary](youtube-transcript-summary/README.md) |

## What you need in general

- An n8n instance where you can import workflows and create credentials
- The accounts listed in each workflow guide
- A test spreadsheet, test mailbox, or test folder before you activate a workflow

Credentials stay in n8n. Do not paste account secrets into these files.

## Before you publish this repository

The workflow files are exports from a working n8n instance. They still contain spreadsheet, folder, and document references, plus mailbox addresses used by those nodes. Replace those with your own before you make the repository public. The transcript workflow’s request header for the transcript service is blank on purpose. Set that value in n8n, not in this repository.
