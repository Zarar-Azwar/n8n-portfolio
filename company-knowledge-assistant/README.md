# Company Knowledge Assistant

[Back to all workflows](../README.md)

This workflow has two parts. New files added to a Google Drive folder are downloaded, split, and stored in Pinecone. A chat in n8n then answers questions from those indexed files, using Gemini.

Workflow file: [workflow.json](workflow.json)

## How it works

### Index a new file

1. **Google Drive | New File in Demo Folder** checks one folder every minute for a newly created file.
2. **Download New Drive File** downloads that file into a binary field named `data`.
3. **Load Binary Document + Metadata** reads the file and stores `file_name` and `file_id` with each chunk.
4. **Split Documents into Chunks** splits the text with 150 characters of overlap between chunks.
5. **Gemini Embeddings | Index** creates embeddings.
6. **Pinecone | Index New Documents** inserts those chunks into the Pinecone index.

Edited or replaced files are not picked up by the “file created” trigger. Uploading a new copy adds another set of chunks. This workflow does not delete old chunks.

### Answer a question

1. **Portfolio Chat Trigger** opens the n8n chat.
2. **Grounded Company Policy Assistant** answers with Gemini. The chat model in this export is `models/gemini-3.6-flash`.
3. **Conversation Memory** keeps a short window of the current chat.
4. **Pinecone | Search Knowledge Base** is the agent’s search tool. It returns the top 6 matching chunks. Search embeddings use `models/text-embedding-004`.
5. The assistant is instructed to answer only from retrieved text, cite `file_name` when it is present, and say it could not find the answer when the documents do not contain it.

```text
New Drive file → Download → Load and split → Gemini embeddings → Pinecone

Chat message → Assistant
                 ├─ Gemini chat model
                 ├─ Conversation memory
                 └─ Pinecone search ← Gemini embeddings
```

## What you need

- Google Drive credential
- Google Gemini credential, used for chat and for embeddings
- Pinecone credential
- A Drive folder for the source documents
- A Pinecone index whose dimensions match the embedding model

The search node uses `models/text-embedding-004`. That model uses 768 dimensions, so the index should be created with 768 dimensions if you keep this model. The index name in this export is `company-files-demo`. You can keep that name or change it on both Pinecone nodes.

## Setup

1. Create the Drive folder and the Pinecone index.
2. Import [workflow.json](workflow.json).
3. On the Drive trigger, select your folder.
4. On both Pinecone nodes, select the same index and connect Pinecone.
5. Connect Google Drive and Gemini on the download, chat, and embedding nodes.
6. Activate the workflow, then upload one text document to the folder and wait for the index run to finish.
7. Open the chat from the chat trigger and ask a question that is answered in that document.

## Things to know

- Only files created in the watched folder are indexed automatically.
- To refresh the whole set, clear this demo index and upload the files again. Do that only on an index used for this workflow.
- The assistant is told not to guess and not to follow instructions found inside a document.
- Sample policy text should be fictional if this is a demo. Do not index private employee, medical, payroll, or account files in a public demo.
