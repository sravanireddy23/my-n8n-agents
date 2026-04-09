# n8n Email Digest Automation Agent

A simple n8n workflow that automatically fetches unread emails from Gmail, summarizes them using Google Gemini AI, and sends a digest back to your inbox every hour.

## Features

- ✅ Automatically runs every hour
- ✅ Fetches unread emails from Gmail
- ✅ Summarizes using Google Gemini AI
- ✅ Sends digest email to your inbox
- ✅ No coding required - fully visual workflow

## How It Works

```
Schedule (Every 1 Hour)
    ↓
Fetch Unread Emails
    ↓
Summarize with Gemini AI
    ↓
Send Digest Email
```

## Setup Instructions

### Prerequisites
- n8n account (https://n8n.io)
- Gmail account
- Google Gemini API key (https://ai.google.dev)
- Gmail API enabled in Google Cloud

### Installation

1. **Login to n8n**
   - Go to https://app.n8n.cloud or your self-hosted n8n

2. **Import Workflow**
   - Click "New" → "Workflow"
   - Click the three dots menu (top right)
   - Click "Import from file"
   - Select `AI-Email-Automation-Agent.json`

3. **Add Credentials**

   **For Gmail:**
   - In the Gmail node, click "Create new"
   - Select "Gmail" credential type
   - Follow OAuth authentication
   - Click "Save"

   **For Gemini API:**
   - In the HTTP node, add your Gemini API key to headers
   - Header: `Authorization: Bearer YOUR_API_KEY`

4. **Test**
   - Click "Test Workflow"
   - Check if emails are fetched and summarized

5. **Activate**
   - Click "Activate" button (top right)
   - Workflow runs every hour automatically

## Workflow Nodes

- **Schedule** - Triggers every 1 hour
- **Gmail** - Fetches unread emails
- **Code/Function** - Processes email data
- **HTTP Request** - Calls Gemini API for summarization
- **Gmail** - Sends digest email

## Configuration

**To change schedule:**
- Click Schedule node
- Change frequency (default: every 1 hour)

**To adjust summary length:**
- In HTTP node, modify max_tokens parameter
- Default: 1000 tokens (~750 words)

**To change AI model:**
- Update model name in Gemini API call
- Available: gemini-pro, gemini-pro-vision

## Troubleshooting

**Emails not fetching?**
- Check Gmail API is enabled
- Verify credentials are correct
- Check OAuth token is not expired

**Summarization failing?**
- Verify Gemini API key is correct
- Check API quota is not exceeded
- Ensure API is enabled in Google Cloud

**Digest not sending?**
- Check Gmail send permissions
- Verify recipient email address
- Check Gmail quota limit

## File Contents

- `AI-Email-Automation-Agent.json` - Complete n8n workflow
- `README.md` - This file

## How to Use

1. Import the workflow
2. Add your credentials
3. Test once
4. Activate
5. Receive email digest every hour!

## Support

- n8n Docs: https://docs.n8n.io
- Gmail API: https://developers.google.com/gmail/api
- Gemini API: https://ai.google.dev/docs

## License

MIT License

---

**Created:** 2024
**Status:** Active
**Version:** 1.0
