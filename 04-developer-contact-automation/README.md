# Day 4 - Developer Contact Automation

An n8n workflow that automates the handling of developer contact form submissions. It receives contact requests through a **Webhook**, validates the required fields, sends an email notification via **Gmail**, and returns a structured JSON response to the client.

---

## Overview

This workflow simulates the backend of a portfolio or business contact form.

When a user submits their **Name**, **Email**, and **Message**, the workflow:

- Receives the data through an HTTP POST webhook
- Validates all required fields
- Sends an email notification to the developer
- Returns a success or error response in JSON format

This project demonstrates real-world automation using webhooks, conditional logic, email integration, and API responses.

---

## Features

- Accepts HTTP POST requests via Webhook
- Validates required contact fields
- Sends email notifications using Gmail
- Returns structured JSON responses
- Demonstrates backend automation with n8n
- Easy to integrate with websites and portfolio contact forms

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
             ┌──────────────┐
             │  IF Node     │
             │ Validate     │
             │ Name         │
             │ Email        │
             │ Message      │
             └──────┬───────┘
              TRUE  │  FALSE
                    │
         ┌──────────▼──────────┐
         │     Set Node        │
         │ Extract Contact     │
         │ Information         │
         └──────────┬──────────┘
                    │
                    ▼
          ┌────────────────────┐
          │ Gmail Node         │
          │ Send Email Alert   │
          └──────────┬─────────┘
                     │
                     ▼
          ┌────────────────────┐
          │ Success Response   │
          └────────────────────┘

FALSE
  │
  ▼
┌────────────────────┐
│ Error Response     │
│ Missing Fields     │
└────────────────────┘
```

---

## Nodes Used

### 1. Webhook

Receives contact form submissions via an HTTP **POST** request.

**Webhook Path**

```text
/developer-contact
```

Expected request body:

```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "message": "I would like to connect with you."
}
```

---

### 2. IF Node

Validates that all required fields are present:

- Name
- Email
- Message

If all fields exist, the workflow proceeds.

Otherwise, it returns an error response.

---

### 3. Set Node

Extracts and formats the incoming data into a cleaner structure.

| Field | Source |
|--------|--------|
| Name | body.name |
| Email | body.email |
| Message | body.message |

---

### 4. Gmail Node

Sends an email notification containing the submitted contact details.

**Email Subject**

```text
New Developer Contact from {Name}
```

**Email Body**

```text
Name: John Doe

Email: john@example.com

Message:
I would like to connect with you.
```

---

### 5. Respond to Webhook (Success)

Returns:

```json
{
  "success": true,
  "message": "Contact request received successfully."
}
```

---

### 6. Respond to Webhook (Failure)

Returns:

```json
{
  "success": false,
  "message": "Missing required fields."
}
```

---

## Sample API Request

```http
POST /developer-contact
Content-Type: application/json
```

```json
{
  "name": "Alice",
  "email": "alice@example.com",
  "message": "I'd like to discuss a project."
}
```

---

## Successful Response

```json
{
  "success": true,
  "message": "Contact request received successfully."
}
```

---

## Error Response

```json
{
  "success": false,
  "message": "Missing required fields."
}
```

---

## Concepts Learned

- Webhook-based automation
- Handling HTTP POST requests
- Input validation using IF nodes
- Data transformation with Set nodes
- Sending emails with Gmail integration
- Returning custom API responses
- Building simple backend services in n8n

---

## How to Use

1. Import the workflow into n8n.
2. Configure your Gmail OAuth credentials.
3. Activate the workflow.
4. Copy the Webhook URL.
5. Send a POST request with the required JSON payload.
6. Receive an email notification and JSON response.

---

## Integration Ideas

This workflow can be connected to:

- Personal portfolio websites
- Contact Us pages
- Landing pages
- React applications
- Next.js applications
- HTML/CSS contact forms
- Mobile applications
- Internal feedback systems

---

## Possible Enhancements

- Validate email format using regular expressions
- Store submissions in Google Sheets
- Save contact requests to a database
- Send an automatic thank-you email to the sender
- Notify via Slack or Microsoft Teams
- Add CAPTCHA verification
- Detect spam messages
- Integrate with CRM platforms like HubSpot or Salesforce
- Create support tickets automatically

---

## License

This project is open source and available under the MIT License.

---

## Author

Built as part of an **n8n Learning Journey** to explore webhook automation, API development, input validation, and Gmail integration for real-world contact form workflows.