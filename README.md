# Autonomous Email Intelligence Agent (n8n + Google Gemini)

An automated workflow built in **n8n** using **Google Gemini** and the **Gmail API** to read incoming emails, sort them by priority, and write reply drafts automatically.

![Workflow Architecture](architecture.png)

## What It Does
- **Watches Inbox:** Checks Gmail automatically when new emails arrive.
- **Reads & Sorts:** Uses Google Gemini AI to classify emails (*Urgent*, *Action Required*, *Informational*, or *Spam*) and find deadlines.
- **Filters Noise:** Skips newsletters, offers, and automated alerts that do not need a reply.
- **Writes Reply Drafts:** Creates a ready-to-send reply inside your Gmail Drafts folder so you can review it before sending.

## Workflow Steps
1. **Gmail Trigger:** Fetches new incoming emails.
2. **AI Agent (Gemini + Output Parser):** Summarizes the email and returns clean JSON fields.
3. **If Node:** Checks if `needs_reply` is `true`.
4. **Create a Draft:** Saves the AI-generated reply in Gmail Drafts.

## How to Run
1. Download `workflow.json` from this repository.
2. Open n8n and click **Import JSON**.
3. Connect your **Gmail** account and add your **Google Gemini API** key.
4. Click **Publish** to run it automatically in the background.
