# AI News Summarizer (Daily AI Newsletter Automation)

An n8n automation workflow that fetches the latest AI news from RSS feeds, analyzes and summarizes the content using a generative AI model, creates a structured daily newsletter, and automatically emails the report to you.

---

## Overview

This workflow automates the end-to-end process of collecting, summarizing, and delivering daily AI news.

It is designed to:

- Automatically fetch AI news from RSS feeds  
- Eliminate manual browsing of multiple news sources  
- Provide a concise daily AI newsletter  
- Aggregate news from multiple sources  
- Use generative AI for intelligent summarization  
- Deliver results directly to your email inbox  

---

## Prerequisites

- n8n account  
- Google account  
- Google AI Studio access (for Gemini API key)  
- Gmail account  
- Basic understanding of n8n workflows  

---

## High-Level Workflow Flow

1. Workflow triggers automatically once per day  
2. Latest articles are fetched from RSS feeds  
3. All fetched data is merged and aggregated  
4. A generative AI model analyzes the data  
5. A formatted newsletter is created  
6. The newsletter is emailed to the user  

---

## Step 1 – Google AI Studio Setup

### Get Gemini API Key

1. Go to Google AI Studio  
2. Create or select a project  
3. Generate an API key  
4. Copy and save the API key securely  

This key will be used inside n8n for the Google Gemini Chat Model.

---

## Step 2 – Gmail Account Setup

1. Ensure your Gmail account is active  
2. Enable access for third-party apps if required  
3. Keep your Google login credentials ready  

---

## Step 3 – Schedule Trigger Node

1. Add **Schedule Trigger** node  
2. Set trigger mode to **Every Day**  
3. Choose preferred execution time  
4. Save node  

This node automatically starts the workflow daily.

---

## Step 4 – RSS Feed Read Nodes

Add one **RSS Feed Read** node per news source.

Example RSS feed URLs:

```
https://www.normaltech.ai/feed
https://aibusiness.com/rss.xml
```

Each node fetches recent AI-related articles from its source.

---

## Step 5 – Merge Node

1. Add **Merge** node  
2. Connect all RSS Feed nodes  
3. Operation: Append  

Combines articles from all sources into one stream.

---

## Step 6 – Aggregate Node

1. Add **Aggregate** node  
2. Bundle all incoming items into a single JSON object  

Purpose: Prepare structured input for the AI model.

---

## Step 7 – Google Gemini Chat Model

Add **Google Gemini Chat Model** node.

- Paste your Gemini API Key  
- Select a suitable Gemini model  

---

## Step 8 – AI Summarization (LLM Chain)

Add **Basic LLM Chain** node.

- Model: Google Gemini Chat Model  
- Input: Aggregated RSS content  
- Output: Markdown formatted newsletter  

### Prompt Placeholder

```
Summarize key stories, group related news, remove duplicates,
and generate a clean Markdown newsletter with headings,
bullet points, and short summaries.
```

---

## Step 9 – Gmail Email Sender Node

1. Add **Gmail** node  
2. Authenticate using Google account  
3. Action: Send Email  

### Suggested Fields

- **To:** Your email address  
- **Subject:** Daily AI News Summary  
- **Message:** Output from LLM Chain  

---

## Step 10 – Workflow Testing

### Manual Test

- Click **Execute Workflow**  
- Confirm RSS data is fetched  
- Verify AI generates Markdown newsletter  
- Check email delivery  

---

## Scheduling Automation

- Workflow must be set to **Active**  
- Runs automatically every day  
- No manual triggering required  

---

## Common Issues

- Invalid Gemini API key  
- Gmail authentication errors  
- Empty RSS responses  
- Prompt needs refinement  
- Large input causing slow execution  

---

## Important Notes

- Workflow must use **Schedule Trigger**  
- Must fetch data from RSS feeds  
- Must use a generative AI model  
- Final output must be emailed  

---

## Outcome

Once configured and activated, this workflow automatically delivers a 
**AI-generated daily newsletter** containing the latest AI news directly to your inbox.
