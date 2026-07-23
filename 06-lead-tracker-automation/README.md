# Day 6 - Lead Tracker Automation

An n8n workflow that automates lead collection by receiving lead information through a **Webhook**, validating the data, storing it in **Google Sheets**, and returning a structured JSON response. This workflow demonstrates how to build a lightweight CRM-like lead tracking system using n8n.

---

## Overview

This workflow acts as a simple lead management system.

When a lead submits their details, the workflow:

- Receives the data via an HTTP POST webhook
- Validates required fields
- Formats the lead information
- Adds the lead to a Google Sheets spreadsheet
- Returns a success response with the stored lead details

This project demonstrates webhook automation, data validation, Google Sheets integration, and API response handling.

---

## Features

- Accepts lead information through an HTTP POST Webhook
- Validates required fields (Name and Email)
- Automatically assigns default values
- Records submission date and time (IST)
- Stores lead information in Google Sheets
- Returns a structured JSON confirmation response
- Easy integration with websites, forms, and applications

---

## Workflow Architecture

```text
                HTTP POST
                     │
                     ▼
             ┌─────────────────┐
             │    Webhook      │
             └────────┬────────┘
                      │
                      ▼
          ┌────────────────────────┐
          │ JavaScript Code Node   │
          │------------------------│
          │ Validate Input         │
          │ Format Lead Data       │
          │ Add Timestamp          │
          └──────────┬─────────────┘
                     │
                     ▼
        ┌──────────────────────────┐
        │ Google Sheets            │
        │ Append New Lead Row      │
        └──────────┬───────────────┘
                   │
                   ▼
      ┌────────────────────────────┐
      │ Respond to Webhook         │
      │ Return Success Response    │
      └────────────────────────────┘
```

---

## Nodes Used

### 1. Webhook

Receives incoming lead information via an HTTP **POST** request.

**Webhook Path**

```text
/lead-tracker
```

---

### 2. Code (JavaScript)

Validates and formats the incoming lead data.

### Validation Rules

- Name is required
- Email is required

If either field is missing, the workflow throws an error.

### Data Formatting

The workflow generates the following fields:

| Field | Description |
|--------|-------------|
| Name | Lead name |
| Email | Lead email |
| Company | Company name (optional) |
| Priority | Defaults to **LOW** if not provided |
| Date | Current timestamp in Indian Standard Time (IST) |

---

### 3. Google Sheets

Appends a new row to the configured Google Sheet.

Stored Columns:

| Column |
|---------|
| Name |
| Email |
| Company |
| Priority |
| Date |

Each webhook request creates a new row in the spreadsheet, making it a simple lead database.

---

### 4. Respond to Webhook

Returns a success response containing the stored lead information.

Example:

```json
{
  "success": true,
  "message": "Lead stored successfully.",
  "lead": {
    "name": "John Doe",
    "email": "john@example.com",
    "company": "ABC Technologies",
    "priority": "HIGH"
  }
}
```

---

## Sample API Request

```http
POST /lead-tracker
Content-Type: application/json
```

```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "company": "ABC Technologies",
  "priority": "HIGH"
}
```

---

## Sample Response

```json
{
  "success": true,
  "message": "Lead stored successfully.",
  "lead": {
    "name": "John Doe",
    "email": "john@example.com",
    "company": "ABC Technologies",
    "priority": "HIGH"
  }
}
```

---

## Example Google Sheets Output

| Name | Email | Company | Priority | Date |
|------|-------|----------|----------|------|
| John Doe | john@example.com | ABC Technologies | HIGH | 12 Jul 2026, 10:30 AM |

---

## Concepts Learned

- Webhook-based automation
- REST API request handling
- Input validation with JavaScript
- Data transformation
- Google Sheets integration
- Automatic timestamp generation
- Building a lightweight CRM workflow
- Returning structured JSON responses

---

## How to Use

1. Import the workflow into n8n.
2. Configure your Google Sheets OAuth credentials.
3. Select your spreadsheet and worksheet.
4. Activate the workflow.
5. Copy the Production Webhook URL.
6. Send a POST request containing lead information.
7. Verify that a new row has been added to Google Sheets.
8. Review the JSON response returned by the workflow.

---

## Real-World Use Cases

- Website contact forms
- Sales lead tracking
- Marketing campaign registrations
- Event registrations
- Newsletter signups
- Client inquiry management
- Freelance project inquiries
- Internal CRM systems

---

## Possible Enhancements

- Validate email format using regular expressions
- Prevent duplicate lead entries
- Send confirmation emails to leads
- Notify sales teams via Slack or Microsoft Teams
- Integrate with Salesforce or HubSpot
- Assign leads based on priority
- Store data in MySQL or PostgreSQL
- Generate analytics dashboards from Google Sheets
- Use AI to summarize or categorize leads

---

## License

This project is open source and available under the MIT License.

---

## Author

Built as part of an **n8n Learning Journey** to explore webhook automation, JavaScript validation, Google Sheets integration, and real-world lead management workflows.