# 🤖 AI Lead Summary Automation

An AI-powered n8n workflow that receives multiple sales leads through a **Webhook**, generates an intelligent sales summary using an **LLM (via OpenRouter API)**, emails the summary to the sales team using **Gmail**, and returns the AI-generated report as a JSON response.

This workflow combines **Webhook APIs**, **JavaScript**, **Large Language Models (LLMs)**, and **Email Automation** to build an AI-assisted sales reporting system.

---

# Overview

Sales teams often receive dozens or hundreds of leads daily.

Instead of manually reviewing them, this workflow automatically:

- Receives a batch of leads
- Builds a prompt for an AI model
- Uses an LLM to analyze the leads
- Generates a human-readable sales summary
- Emails the summary to the sales team
- Returns the same summary via API

This demonstrates how AI can be integrated into automation workflows to assist business decision-making.

---

# Features

- REST API using Webhooks
- Accepts multiple leads in one request
- Automatically formats lead data
- Generates AI prompts dynamically
- Uses OpenRouter API to access an LLM
- Produces intelligent lead summaries
- Sends summary reports via Gmail
- Returns structured JSON responses
- Demonstrates AI-powered workflow automation

---

# Workflow Architecture

```text
                    HTTP POST
                         │
                         ▼
                ┌────────────────┐
                │    Webhook     │
                └────────┬───────┘
                         │
                         ▼
          ┌──────────────────────────────┐
          │ JavaScript Code              │
          │------------------------------│
          │ • Validate Leads             │
          │ • Format Lead List           │
          │ • Generate AI Prompt         │
          └──────────────┬───────────────┘
                         │
                         ▼
          ┌──────────────────────────────┐
          │ HTTP Request                 │
          │ OpenRouter Chat API          │
          │ (LLM)                        │
          └──────────────┬───────────────┘
                         │
                         ▼
          ┌──────────────────────────────┐
          │ JavaScript Code              │
          │ Format AI Summary            │
          └──────────────┬───────────────┘
                         │
                         ▼
          ┌──────────────────────────────┐
          │ Gmail                        │
          │ Send Daily Summary           │
          └──────────────┬───────────────┘
                         │
                         ▼
          ┌──────────────────────────────┐
          │ Respond to Webhook           │
          └──────────────────────────────┘
```

---

# Nodes Used

## 1. Webhook

Receives lead information through an HTTP **POST** request.

**Webhook Path**

```text
/lead-summary
```

---

## 2. JavaScript Code

Processes incoming lead data.

The node:

- Validates that leads exist
- Converts the lead array into a readable list
- Builds an AI prompt

Example formatted lead:

```text
1. Alice (alice@example.com) - Priority: HIGH
```

The generated prompt asks the AI to provide:

- Total leads
- Count of HIGH, MEDIUM and LOW priority leads
- Leads requiring immediate follow-up
- Sales recommendations

---

## 3. HTTP Request

Sends the generated prompt to the **OpenRouter Chat Completion API**.

### AI Model

```text
openrouter/free
```

The LLM analyzes the submitted leads and generates a structured summary.

---

## 4. JavaScript Code

Formats the AI response for better readability.

Formatting includes:

- Proper spacing
- Bullet points
- Numbered sections
- Clean output for email and API responses

---

## 5. Gmail

Emails the AI-generated report.

**Subject**

```text
Daily Lead Summary
```

The email body contains the complete AI-generated sales report.

---

## 6. Respond to Webhook

Returns the AI summary as JSON.

Example:

```json
{
  "success": true,
  "summary": "AI-generated lead summary..."
}
```

---

# Sample API Request

```http
POST /lead-summary
Content-Type: application/json
```

```json
{
  "leads": [
    {
      "name": "Alice",
      "email": "alice@example.com",
      "priority": "HIGH"
    },
    {
      "name": "Bob",
      "email": "bob@example.com",
      "priority": "LOW"
    },
    {
      "name": "Charlie",
      "email": "charlie@example.com",
      "priority": "MEDIUM"
    }
  ]
}
```

---

# Sample Response

```json
{
  "success": true,
  "summary": "1. Total Leads: 3

2. HIGH Priority: 1

3. MEDIUM Priority: 1

4. LOW Priority: 1

5. Immediate Follow-up:
• Alice

6. Recommendation:
Focus on HIGH priority leads first and schedule follow-ups for MEDIUM priority leads within 24 hours."
}
```

---

# Sample Email

**Subject**

```text
Daily Lead Summary
```

**Body**

```text
Total Leads: 3

HIGH Priority:
• Alice

MEDIUM Priority:
• Charlie

LOW Priority:
• Bob

Recommendation:
Prioritize Alice immediately and contact Charlie within one business day.
```

---

# AI Prompt Generated

The workflow automatically creates prompts like:

```text
You are a sales assistant.

Analyze these leads:

1. Alice (alice@example.com) - Priority: HIGH

2. Bob (bob@example.com) - Priority: LOW

Generate:

1. Total number of leads
2. Count of HIGH, MEDIUM and LOW priority leads
3. Which leads need immediate follow-up
4. Short sales recommendation
```

---

# Concepts Learned

- Webhook automation
- REST API development
- JavaScript data transformation
- Prompt engineering
- AI workflow automation
- Calling LLM APIs
- HTTP Request integration
- Email automation
- AI-assisted business reporting

---

# How to Use

1. Import the workflow into n8n.
2. Configure your **OpenRouter API key** in the HTTP Request node.
3. Configure Gmail OAuth credentials.
4. Activate the workflow.
5. Copy the Production Webhook URL.
6. Send a POST request containing an array of leads.
7. The workflow generates an AI-powered summary.
8. The summary is emailed and returned in the API response.

---

# Real-World Use Cases

- Daily sales reports
- CRM lead summaries
- AI-powered sales assistants
- Marketing campaign analysis
- Customer support reporting
- Recruitment pipeline summaries
- Executive dashboards
- Automated business intelligence

---

# Possible Enhancements

- Support OpenAI GPT, Claude, Gemini, or Mistral models
- Generate PDF summary reports
- Store summaries in Google Docs or Notion
- Send reports to Slack or Microsoft Teams
- Schedule daily automatic summaries
- Generate charts and visual analytics
- Save reports in a database
- Add sentiment analysis for lead messages
- Prioritize leads using AI instead of rule-based logic

---

# Security Notes

**Do not hardcode API keys in workflow exports.**

Instead:

- Store API keys in **n8n Credentials**
- Use Environment Variables
- Rotate keys periodically
- Restrict API access where possible

---

# License

This project is open source and available under the MIT License.

---

# Author

Built as part of an **n8n Learning Journey** to explore **AI-powered workflow automation**, **prompt engineering**, **LLM integration**, and **business process automation** using n8n.