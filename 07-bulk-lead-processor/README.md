# Day 7 - Bulk Lead Processor

An n8n workflow that automates **bulk lead processing** by receiving multiple lead records through a **Webhook**, splitting them into individual items, storing each lead in **Google Sheets**, and returning a success response after processing.

This workflow demonstrates batch processing, looping, and data storage—common requirements in CRM systems, marketing automation, and lead management platforms.

---

## Overview

Instead of processing one lead at a time, this workflow accepts an array of leads in a single API request.

The workflow:

- Receives multiple leads via an HTTP POST Webhook
- Converts the array into individual workflow items
- Processes each lead using **Loop Over Items**
- Stores every lead as a separate row in Google Sheets
- Returns a success response once processing is complete

This project demonstrates scalable workflow design using n8n's looping capabilities.

---

## Features

- Accepts multiple leads in a single API request
- Splits an array into individual workflow items
- Processes each lead independently
- Stores every lead in Google Sheets
- Supports scalable batch processing
- Returns a JSON success response
- Demonstrates looping and iteration in n8n

---

## Workflow Architecture

```text
                  HTTP POST
                       │
                       ▼
              ┌────────────────┐
              │    Webhook     │
              └────────┬───────┘
                       │
                       ▼
        ┌─────────────────────────┐
        │ JavaScript Code Node    │
        │-------------------------│
        │ Extract leads array     │
        │ Convert to n8n items    │
        └──────────┬──────────────┘
                   │
                   ▼
        ┌─────────────────────────┐
        │ Loop Over Items         │
        │ (Split In Batches)      │
        └──────────┬──────────────┘
                   │
                   ▼
        ┌─────────────────────────┐
        │ Google Sheets           │
        │ Append Lead Row         │
        └──────────┬──────────────┘
                   │
                   ▼
        ┌─────────────────────────┐
        │ Respond to Webhook      │
        └─────────────────────────┘
```

---

## Nodes Used

### 1. Webhook

Receives an HTTP **POST** request containing multiple leads.

**Webhook Path**

```text
/bulk-leads
```

---

### 2. Code (JavaScript)

Extracts the `leads` array from the incoming request body and converts each lead into an individual n8n item.

```javascript
const leads = $input.first().json.body.leads;

return leads.map((lead) => {
  return {
    json: lead
  };
});
```

This enables the workflow to process each lead independently.

---

### 3. Loop Over Items (Split In Batches)

Iterates through every lead one at a time.

For each lead:

- Reads the current lead
- Passes it to the Google Sheets node
- Continues until all leads have been processed

This node makes the workflow scalable for handling large datasets.

---

### 4. Google Sheets

Appends each processed lead as a new row in the configured spreadsheet.

Typical columns include:

| Column |
|---------|
| Name |
| Email |
| Company |
| Phone |
| Priority |
| Source |

The node automatically maps incoming fields to spreadsheet columns.

---

### 5. Respond to Webhook

Returns a JSON response after the workflow completes.

```json
{
  "success": true,
  "message": "Bulk leads processed successfully."
}
```

---

## Sample API Request

```http
POST /bulk-leads
Content-Type: application/json
```

```json
{
  "leads": [
    {
      "name": "Alice",
      "email": "alice@example.com",
      "company": "ABC Technologies",
      "priority": "HIGH"
    },
    {
      "name": "Bob",
      "email": "bob@example.com",
      "company": "XYZ Solutions",
      "priority": "MEDIUM"
    },
    {
      "name": "Charlie",
      "email": "charlie@example.com",
      "company": "Tech Corp",
      "priority": "LOW"
    }
  ]
}
```

---

## Sample Response

```json
{
  "success": true,
  "message": "Bulk leads processed successfully."
}
```

---

## Example Google Sheets Output

| Name | Email | Company | Priority |
|------|-------|----------|----------|
| Alice | alice@example.com | ABC Technologies | HIGH |
| Bob | bob@example.com | XYZ Solutions | MEDIUM |
| Charlie | charlie@example.com | Tech Corp | LOW |

Each lead is stored as a separate row in the spreadsheet.

---

## Concepts Learned

- Webhook-based API automation
- Processing arrays in n8n
- JavaScript data transformation
- Batch processing with **Loop Over Items**
- Google Sheets integration
- Iterative workflows
- Handling multiple records in a single request

---

## How to Use

1. Import the workflow into n8n.
2. Configure your Google Sheets OAuth credentials.
3. Connect the workflow to your spreadsheet.
4. Activate the workflow.
5. Copy the Production Webhook URL.
6. Send a POST request containing an array of leads.
7. Verify that each lead has been added as a separate row in Google Sheets.
8. Review the JSON success response.

---

## Real-World Use Cases

- CRM lead imports
- Bulk website registrations
- Marketing campaign lead uploads
- Event attendee management
- Customer onboarding
- Importing CSV data via APIs
- Sales pipeline automation
- Newsletter subscriber imports

---

## Possible Enhancements

- Validate each lead before saving
- Skip duplicate email addresses
- Calculate lead scores automatically
- Send email notifications for high-priority leads
- Log failed records separately
- Store leads in MySQL or PostgreSQL
- Integrate with Salesforce or HubSpot
- Generate processing reports
- Add retry logic for failed inserts
- Process uploads from CSV or Excel files

---

## License

This project is open source and available under the MIT License.

---

## Author

Built as part of an **n8n Learning Journey** to explore batch processing, looping, webhook automation, and Google Sheets integration for scalable lead management workflows.