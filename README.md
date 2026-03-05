# LinkedIn Automation Workflow

An automated n8n workflow that scrapes AI/ML/Data Science articles from multiple RSS feeds, uses AI to generate engaging LinkedIn posts, and publishes them with human approval.

## Features

- **Automated RSS Feed Aggregation**: Collects articles from 5 major tech publications:
  - Towards Data Science
  - KDnuggets
  - Analytics Vidhya
  - VentureBeat (AI category)
  - MIT Technology Review

- **AI-Powered Content Generation**: Uses Groq LLM to craft thought-leadership LinkedIn posts from curated articles

- **Smart Filtering**: Automatically filters for AI/ML/Data Science/Automation-related content

- **Human Approval Workflow**: Sends generated posts to your email for approval before publishing

- **Revision Loop**: Automatically revises posts based on rejection feedback

- **Direct LinkedIn Publishing**: Posts approved content directly to your LinkedIn profile

## Prerequisites

Before running this workflow, ensure you have:

1. **n8n Instance**
   - Self-hosted n8n or n8n Cloud account
   - Access to n8n editor

2. **API Credentials**
   - **Groq API Key**: Get from [console.groq.com](https://console.groq.com)
   - **LinkedIn OAuth2 Credentials**: Configure via LinkedIn Developer Portal
   - **Microsoft Outlook Account**: For email-based approvals
   - **Groq Account**: Connected to n8n as `Groq account`

3. **Accounts**
   - Active LinkedIn profile
   - Microsoft Outlook/Office 365 account
   - Groq account with API access

## Installation

### Step 1: Import the Workflow
1. Open your n8n instance
2. Click **Workflows** → **Create new**
3. Click **Import from URL** or **Import from File**
4. Select `Linkedin-outlook.json`
5. Click **Import**

### Step 2: Configure Credentials

#### Groq API Credential
1. In the workflow, click on **Groq Chat Model** node
2. Select or create a new **Groq account** credential
3. Add your Groq API key from [console.groq.com](https://console.groq.com)
4. Save and test the connection

#### LinkedIn OAuth2
1. Click on **Create a post** node
2. Configure **LinkedIn OAuth2API** credentials
3. Authorize your LinkedIn account
4. Verify you have permission to post as the selected person

#### Microsoft Outlook
1. Click on **Send message and wait for response1** node
2. Configure **Microsoft Outlook OAuth2API** credentials
3. Authorize with your Outlook/Office 365 account
4. Update the email recipient in the node settings (change from `jkrishna@aziro.com` to your email)

### Step 3: Update Configuration
Edit these nodes to match your setup:

- **Send message and wait for response1**: Update `toRecipients` field with your email address
- **Create a post**: Verify the LinkedIn person ID is set to your profile

## Running the Workflow

### Automatic Execution
The workflow is set to trigger automatically every **24 hours** via the Schedule Trigger node. Once activated, it will:
1. Fetch latest articles from RSS feeds
2. Filter AI/ML-related content
3. Generate a LinkedIn post using AI
4. Send it to your email for approval
5. Post to LinkedIn upon approval (or revise if rejected)

### Manual Execution
1. Open the workflow in n8n editor
2. Click **Execute Workflow** (top right)
3. Follow the same approval process via email

### Approval Process
1. You'll receive an email with the generated post title and content
2. Respond to the form with:
   - **Approval**: "Approve" or "Reject"
   - **Reason for rejection** (if applicable)
3. If approved, post goes live on LinkedIn
4. If rejected, the workflow revises the post based on your feedback

## Workflow Structure

```
Schedule Trigger (24-hour interval)
    ↓
[5 RSS Feed Readers]
    ↓
Merge (combine all feeds)
    ↓
Sort (by date, newest first)
    ↓
Filter (AI/ML/Data Science keywords)
    ↓
Limit (top 5 articles)
    ↓
Aggregate (prepare data for LLM)
    ↓
Groq LLM Chain (generate post)
    ↓
JavaScript Code (parse JSON response)
    ↓
Outlook Email (send for approval)
    ↓
Switch (approval → post or revise)
    ├→ Create a post (LinkedIn)
    └→ Revision LLM Chain → Resubmit
```

## Customization

### Change RSS Feed Sources
Edit the **RSS Read** nodes to add/remove feed URLs:
- Click any RSS Read node
- Update the URL field
- Add new feeds by duplicating nodes and connecting to Merge

### Modify Filter Keywords
Edit the **Filter** node regex pattern to include/exclude topics:
```regex
/(ai|machine learning|deep learning|...)∕i
```

### Adjust Post Frequency
In **Schedule Trigger** node:
- Change `hoursInterval` value (e.g., `12`, `48`, `168` for weekly)

### Customize AI Prompt
Edit the **Basic LLM Chain** node's prompt to change:
- Writing style and tone
- Post length and format
- Emoji usage
- Hashtag preferences

## Troubleshooting

| Issue | Solution |
|-------|----------|
| RSS feeds not updating | Check feed URLs are valid and publicly accessible |
| LLM not generating posts | Verify Groq API key is valid and has remaining credits |
| LinkedIn post fails | Ensure OAuth token is fresh; re-authorize the LinkedIn connection |
| Email not received | Check spam folder; verify email address in Outlook node |
| JSON parsing error | Review Groq response format; may need to adjust JavaScript code node |

## Environment Variables (Optional)

For n8n Cloud deployments, you can set:
```
GROQ_API_KEY=your_key_here
EMAIL_RECIPIENT=your_email@example.com
```

## License

MIT

## Support

For issues with:
- **n8n**: Visit [n8n community](https://community.n8n.io)
- **Groq API**: See [Groq API docs](https://console.groq.com/docs)
- **This workflow**: Check the GitHub issues

## Author

LinkedIn Automation Workflow
Repository: https://github.com/ThanuSree59/Linkedin-Automation
