# YouTube Transcript Summary Webhook

[Back to all workflows](../README.md)

This workflow accepts a YouTube link, checks that it is a real video URL, loads the video details, fetches the transcript, summarizes it with Gemini, and appends the summary to a Google Doc.

Workflow file: [workflow.json](workflow.json)

## How it works

1. **Webhook** receives a POST request on the path `youtube-transcript-summary`.
2. **Get YouTube URL** reads `youtubeUrl` from the JSON body.
3. **YouTube Video ID** accepts normal watch links, `youtu.be` links, and embed, shorts, and live links. It stops if the host is not YouTube or the video id is not 11 characters.
4. **Get YouTube Video** loads the title, description, and video id with the YouTube node.
5. **HTTP Request** asks the YouTube Transcript service on RapidAPI for the transcript of that video id.
6. **Prepare Transcript** joins the returned segments into one text block. It stops if no transcript text comes back.
7. **Summarize & Analyze Transcript** asks Gemini for a short summary with these headings: Overview, Main points, Practical details, and Trade-offs or limitations. The transcript is treated as source text, not as instructions.
8. **Response Object** collects `summary`, `title`, `description`, `id`, and `youtubeUrl`.
9. **Update a document** inserts the title, URL, and summary into the selected Google Doc.

```text
POST webhook
     ↓
Read youtubeUrl
     ↓
Extract video id
     ↓
YouTube video details
     ↓
Transcript request
     ↓
Prepare transcript text
     ↓
Gemini summary
     ↓
Response object
     ↓
Append to Google Doc
```

## What you need

- YouTube credential
- Google Gemini credential
- Google Docs credential
- A RapidAPI account with access to the YouTube Transcript API used by the HTTP Request node (`youtube-transcript3.p.rapidapi.com`)
- A Google Doc where summaries should be appended
- A YouTube video that already has captions

## Request

Send JSON like this to the webhook URL n8n shows on the Webhook node:

```json
{
  "youtubeUrl": "https://www.youtube.com/watch?v=VIDEO_ID"
}
```

Use the test URL while you are trying the workflow. Use the production URL after you activate it.

The Webhook node is not set to wait for the last node, and there is no separate respond node. n8n acknowledges the POST when the run starts. The summary is written to the Google Doc rather than returned as the HTTP body.

## Setup

1. Import [workflow.json](workflow.json).
2. Connect YouTube, Gemini, and Google Docs.
3. On **Update a document**, choose your Google Doc.
4. On **HTTP Request**, set the `x-rapidapi-key` header in n8n. Leave that value out of this repository.
5. Send one POST with a public video that has captions.
6. Open the Google Doc and confirm the title, URL, and summary were added.
7. Activate the workflow when the test looks right.

## Things to know

- Videos without captions fail at the transcript step. This workflow does not download audio or create its own transcript.
- The summary can leave details out. Check it against the video before you rely on it.
- Each successful run appends another block to the same document.
