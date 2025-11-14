# RSS to Notion Automation Workflow

Automatically aggregate RSS feeds into Notion with AI-powered content cleaning. This workflow fetches articles from your RSS sources, deduplicates them, extracts clean content, and stores everything in a structured Notion database—completely hands-free.

Built with n8n, Jina AI, ChatGPT, and Notion.

## 📖 Learn More

- **Blog Article**: [n8n - RSS to Notion](https://adriennevermorel.com/articles/n8n-rss-to-notion/)
- **Conference Talk**: [Presentation PDF](https://storage.cloud.google.com/adriennevermorel-public-bucket/mc_20251114.pdf)

## ✨ What This Does

- Fetches articles from multiple RSS feeds daily (or on-demand)
- Deduplicates against existing articles in your Notion database
- Extracts clean content from article URLs using Jina AI
- Cleans markdown with ChatGPT (removes ads, navigation, footers, etc.)
- Converts markdown to Notion blocks with proper formatting
- Stores everything in Notion with metadata (title, author, date, source)

**Result:** A curated, clean reading list in Notion with zero manual effort.

## 🏗️ Architecture

```
Trigger (Manual/Scheduled)
    ↓
Fetch RSS Sources from Notion → Parse XML → Split Items
    ↓
Deduplicate (Merge with existing articles)
    ↓
Create Notion Pages with metadata
    ↓
Extract content (Jina AI) → Clean with LLM (ChatGPT)
    ↓
Convert markdown to Notion blocks → Append to page
```

## 📋 Prerequisites

### Required Services

1. **n8n** (self-hosted or cloud)
   - [n8n Installation Guide](https://docs.n8n.io/hosting/)
   - [n8n Cloud](https://n8n.io/cloud/) (easiest option)

2. **Notion Account**
   - Free tier works fine
   - [Create account](https://www.notion.so/signup)

3. **OpenAI API Key**
   - [Get API key](https://platform.openai.com/api-keys)
   - You'll need credits (~$2/month for 600 articles)

4. **Jina AI Account**
   - [Sign up](https://jina.ai/)
   - Free tier: 1M tokens

### Optional
- A VPS if self-hosting n8n (I am personnally using Railway, and I highly recommend it)

## 🚀 Setup Instructions

### Step 1: Set Up Notion

#### 1.1 Create Notion Integration

1. Go to [Notion Integrations](https://www.notion.so/my-integrations)
2. Click **"+ New integration"**
3. Name it (e.g., "RSS Automation")
4. Select the workspace
5. Copy the **Internal Integration Token** (you'll need this for n8n)

📚 [Notion Integration Setup Guide](https://developers.notion.com/docs/create-a-notion-integration)

#### 1.2 Create Two Notion Databases

You need two databases:

**Database 1: RSS Sources** (your feed configuration)
**Database 2: Articles** (where articles are stored)

##### RSS Sources Database Schema

| Property Name | Type     | Description                                               |
| ------------- | -------- | --------------------------------------------------------- |
| Name          | Title    | Name of the RSS source (e.g., "Hacker News")              |
| rss_link      | URL      | The RSS feed URL                                          |
| type          | Select   | Options: "RSS", "Newsletter", "Podcast" (filter by "RSS") |
| active        | Checkbox | Enable/disable feeds (optional)                           |

##### Articles Database Schema

| Property Name | Type   | Description                                |
| ------------- | ------ | ------------------------------------------ |
| Title         | Title  | Article title (auto-populated from RSS)    |
| Author        | Text   | Article author                             |
| Published At  | Date   | Publication date                           |
| rss feed name | Text   | Which source it came from                  |
| content_url   | URL    | Link to original article                   |
| type          | Select | Options: "RSS", "Manual" (filter by "RSS") |

**Important:** The property names must match exactly (case-sensitive).

#### 1.3 Share Databases with Integration

1. Open each database in Notion
2. Click the **"•••"** menu (top right)
3. Click **"Connect to"**
4. Select your integration

### Step 2: Set Up n8n

#### 2.1 Import the Workflow

1. In n8n, go to **Workflows** → **Import from File**
2. Upload `rss-notion-workflow.json` from this repo
3. The workflow will appear with all nodes configured

📚 [n8n Import Workflow Guide](https://docs.n8n.io/workflows/export-import/)

#### 2.2 Configure Credentials

You'll need to set up three credentials in n8n:

**Notion API:**
1. Click on any Notion node
2. Click **"Create New Credential"**
3. Paste your Notion Integration Token
4. Test the connection

**OpenAI API:**
1. Click on the ChatGPT node
2. Click **"Create New Credential"**
3. Paste your OpenAI API key

**Jina AI**:
- Add the Jina AI token as credential

#### 2.3 Update Database URLs

You need to update the Notion database references:

1. **"Get many sources from veille" node:**
   - Open node settings
   - Update `databaseId` to your RSS Sources database URL
   - Format: `https://www.notion.so/workspace/database-id?v=view-id`

2. **"Create a database page" node:**
   - Update `databaseId` to your Articles database ID/URL

3. **"Get All Articles" node:**
   - Update `databaseId` to your Articles database ID/URL

**Tip:** You can get the database URL by opening the database in Notion and copying from the address bar.

### Step 3: Add Your RSS Feeds

1. Open your RSS Sources database in Notion
2. Add a new row for each feed:
   - **Name**: "Data Engineering Weekly"
   - **rss_link**: `https://example.com/feed.xml`
   - **type**: "RSS"

**Finding RSS feed URLs:**
- Most blogs have `/feed`, `/rss`, or `/feed.xml` at the end of their URL
- Look for RSS icons 🔶 on websites
- Use browser extensions like "RSS Feed Reader"

### Step 4: Test the Workflow

1. In n8n, click **"Execute Workflow"** (manual trigger)
2. Watch the nodes execute one by one
3. Check your Notion Articles database for new entries
4. Verify that content is being appended to pages

**Expected behavior:**
- Green checkmarks ✓ on all nodes
- New pages appear in Articles database
- Each page contains the cleaned article content

### Step 5: Enable Scheduling

1. The workflow includes a **Schedule Trigger** set to run at 5:00 AM daily
2. To activate it:
   - Make sure the workflow is **Active** (toggle in top right)
   - The schedule trigger will run automatically

**To change the schedule:**
1. Open the "Schedule Trigger" node
2. Modify `triggerAtHour` to your preferred time (0-23)

## ⚙️ Configuration Options

### Adjusting the Cleaning Prompt

Open the **"ChatGPT Prompt Preparation"** node and modify the system message to change what gets removed:

```javascript
system: 'You are a meticulous Markdown cleaner. Keep the main article 
text and structure but remove navigation menus, cookie notices, 
newsletter CTAs, footers, share buttons, related posts, and other 
site chrome. Preserve headings, paragraphs, code blocks, lists, 
tables, and links (strip tracking params)...'
```


## 💰 Cost Breakdown

Based on 20 articles/day (600/month):

| Service                     | Cost           |
| --------------------------- | -------------- |
| n8n (self-hosted on $6 VPS) | $6/month       |
| n8n Cloud (alternative)     | $20/month      |
| Jina AI Reader              | $0 (free tier) |
| OpenAI GPT-4o-mini          | ~$2/month      |
| Notion                      | $0 (personal)  |

**Total:** $8/month (self-hosted) or $22/month (n8n Cloud)

## 🐛 Troubleshooting

### "Database not found" error
- Make sure you've shared the database with your Notion integration
- Verify the database URL/ID is correct
- Check that property names match exactly (case-sensitive)

### RSS feed fails to fetch
- Verify the RSS feed URL is correct (test in browser)
- Check User-Agent header in "Fetch RSS Feed" node
- Some feeds require authentication or have rate limits

### Jina AI returns empty content
- The URL might be behind a paywall
- Try increasing the timeout in node settings
- Some sites block scraping—not much you can do

### Markdown not converting correctly
- Check the "Markdown to notion blocks" node for errors
- Very long articles might exceed Notion's limits
- Try reducing content length in ChatGPT prompt

### Duplicate articles appearing
- Verify the Merge node is configured correctly
- Check that `content_url` property exists in Articles database
- Make sure "Get All Articles" runs before the Merge

## 🔒 Privacy & Security

- Your Notion integration token has access only to databases you explicitly share
- OpenAI processes article content but doesn't store it permanently
- RSS feed URLs and article content pass through n8n only
- Consider running n8n self-hosted if handling sensitive content


## 📚 Additional Resources

### n8n Documentation
- [n8n Workflow Basics](https://docs.n8n.io/workflows/)
- [n8n Notion Integration](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.notion/)
- [n8n Code Node](https://docs.n8n.io/code/builtin/code/)

### Notion API
- [Notion API Documentation](https://developers.notion.com/)
- [Working with Databases](https://developers.notion.com/docs/working-with-databases)
- [Block Types Reference](https://developers.notion.com/reference/block)

### OpenAI API
- [Chat Completions Guide](https://platform.openai.com/docs/guides/chat-completions)
- [GPT-4o-mini Documentation](https://platform.openai.com/docs/models/gpt-4o-mini)

### Jina AI
- [Jina Reader API](https://jina.ai/reader/)

## 🤝 Contributing

Found a bug? Have an enhancement idea? Feel free to:
- Open an issue
- Submit a pull request
- Share your customizations

## 📄 License

MIT License - feel free to use and modify for personal or commercial use.

## 🙏 Acknowledgments

Built by Adrienne Vermorel as a solution to information overload. Inspired by the need for better knowledge management workflows in data engineering.

---

**Questions?** Open an issue or reach out on [LinkedIn](https://www.linkedin.com/in/adriennevermorel/).

**Like this project?** Star the repo ⭐ and share it with others who might find it useful!