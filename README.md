# AI Email Digest with n8n

A self-hosted workflow that summarizes recent Gmail messages
and sends a formatted HTML digest daily at 5 pm UAE time.

## How it works
1. Schedule Trigger starts the workflow.
2. Gmail retrieves emails from the previous 24 hours.
3. Edit Fields selects email subjects and bodies.
4. Aggregate combines the emails into one list.
5. Basic LLM Chain uses OpenRouter to generate an HTML digest.
6. Gmail sends the digest to the configured recipient.

## Tools
- n8n
- Gmail API and Google OAuth
- OpenRouter free models
- Node.js on Windows

## Setup
1. Install and start n8n.
2. Import workflow.json.
3. Create your own Gmail and OpenRouter credentials.
4. Select openrouter/free as the model.
5. Set the recipient in the Gmail sending node.
6. Set the workflow timezone to Asia/Dubai.
7. Test the workflow, then activate it.

## What I learned
- Connecting services through OAuth and API keys
- Mapping and aggregating data
- Writing AI prompts
- Formatting HTML emails
- Scheduling and debugging workflows

## Limitations
- The computer must remain awake with n8n running.
- Free AI models have usage limits and variable availability.
- AI summaries may miss details; original emails remain the source.
- Manual reruns can summarize the same emails again.

## Future improvements
- Calendar availability checks
- Volunteer opportunity alerts
- Better handling of empty inboxes and AI errors
