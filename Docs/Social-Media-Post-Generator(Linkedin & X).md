# Social Media Post Generator (LinkedIn & X)

An n8n automation workflow that reads articles from Google Sheets, processes them using an AI model, generates platform-specific social media content, and automatically publishes posts to LinkedIn and X (Twitter).

---

## Overview

This workflow automates the end-to-end process of creating and publishing social media posts from long-form content.

It is designed to:
- Reduce manual effort in content creation
- Maintain consistency across platforms
- Adapt content to platform-specific formats
- Enable scheduled, repeatable execution

---

## Prerequisites

- n8n account  
- Google account  
- Google Cloud Console access  
- Google AI Studio access (for LLM API key)  
- LinkedIn account  
- X (Twitter) account  

---

## High-Level Workflow Flow

1. A new or updated row is detected in Google Sheets  
2. The article text is summarized using an AI model  
3. Platform-specific content is generated for LinkedIn  
4. Platform-specific content is generated for X (Twitter)  
5. The generated content is automatically posted  

---

## Step 1 – Google Cloud Project Setup

### Create a New Project

1. Log in to Google Cloud Console  
2. Open the **Select a project** dropdown  
3. Click **New Project**  
4. Enter a project name and select location  
5. Click **Create**  

Ensure the newly created project is selected before proceeding.

---

### Enable Required APIs

Navigate to:

**APIs & Services → Library**

Enable the following APIs:
- Google Sheets API  
- Google Drive API  

Additional APIs may be required depending on integrations:
- Gmail API  
- Cloud Resource Manager API  

---

## Step 2 – OAuth 2.0 Configuration

### OAuth Consent Screen

1. Go to **APIs & Services → OAuth consent screen**  
2. Click **Get started**  
3. Fill in basic details:
   - App name
   - User support email  
   - Audience: External  
4. Add developer contact email  
5. Accept Google’s User Data Policy  
6. Save the configuration  

---

### Authorized Domains

Under **Branding**, add the authorized domain:

```
ccbp.in
```

Save changes.

---

### Create OAuth Client Credentials

1. Navigate to **APIs & Services → Credentials**  
2. Click **Create Credentials → OAuth Client ID**  
3. Application type: Web application  
4. Add the following redirect URL:

```
https://workflow.ccbp.in/rest/oauth2-credential/callback
```

5. Click **Create**  
6. Save the Client ID and Client Secret  

---

## Step 3 – Google Sheets Trigger in n8n

1. Add **Google Sheets Trigger** node  
2. Create a new OAuth2 credential  
3. Paste the Client ID and Client Secret  
4. Sign in with Google  
5. Grant required permissions  
6. Save the credential  

---

## Step 4 – Publish OAuth App

To avoid authentication expiry:

1. Go back to **OAuth consent screen**  
2. Navigate to **Audience**  
3. Click **Publish App**  
4. Confirm publishing  

---

## Step 5 – Article Summarization (AI Node)

Add a **Basic LLM Chain** node.

- Purpose: Summarize the article text from Google Sheets  
- Model: Google Gemini Chat Model  
- Input: Article text from Sheets  

### Prompt Placeholder

Use your **custom prompt for summarizing articles** here.

---

## Step 6 – LinkedIn Post Generation (AI Node)

Add another **Basic LLM Chain** node.

- Purpose: Generate LinkedIn-specific content  
- Input: Output from the summarization node  
- Output: Professional LinkedIn post text  

### Prompt Placeholder

Use your **custom prompt for generating LinkedIn post content** here.

---

## Step 7 – X (Twitter) Post Generation (AI Node)

Add another **Basic LLM Chain** node.

- Purpose: Generate concise, platform-optimized content for X  
- Input: Output from the summarization node  
- Output: Short-form post text  

### Prompt Placeholder

Use your **custom prompt for generating X (Twitter) post content** here.

---

## Step 8 – LinkedIn Node Configuration

1. Create a LinkedIn Developer App  
2. Enable required products:
   - Share on LinkedIn  
   - Sign in with LinkedIn using OpenID Connect  

3. Add the OAuth redirect URL from n8n  
4. Copy Client ID and Client Secret into n8n credentials  
5. Node action: Create a post  
6. Text field: LinkedIn post output from AI node  

Save and reload the workflow after successful authentication.

---

## Step 9 – X (Twitter) Node Configuration

1. Create an app in the X Developer Portal  
2. Set app permissions to **Read and Write**  
3. Select app type (Web App / Bot / Automated App)  
4. Add OAuth callback URL from n8n  
5. Copy Client ID and Client Secret into n8n credentials  
6. Node action: Create a post  
7. Text field: X post output from AI node  

---

## Step 10 – Workflow Testing

### Trigger Testing
- Add a test article to Google Sheets  
- Execute the workflow manually  

### Content Validation
- Review AI-generated summaries  
- Verify platform-specific formatting  
- Check character limits  

### End-to-End Testing
- Confirm successful posting on LinkedIn and X  
- Ensure no authentication or permission errors  

---

## Scheduling Automation

The workflow can be automated using a **time-based schedule**.

Common scheduling options:
- Manual trigger (for testing)  
- Scheduled execution (daily, weekly, specific time)  

Notes:
- Workflow must be set to **Active**  
- Only new or updated rows are processed  

---

## Common Issues

- Content length errors due to platform limits  
- Authentication failures from expired credentials  
- API rate limiting due to frequent executions  
- Output quality issues requiring prompt refinement  

---

## Outcome

Once configured and activated, this workflow automatically converts articles into platform-optimized social media posts and publishes them with minimal manual intervention.

---

