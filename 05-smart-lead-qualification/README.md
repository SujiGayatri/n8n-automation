# Day 5 - Smart Lead Qualification

An intelligent n8n workflow that automates **lead scoring and qualification** using predefined business rules. The workflow receives lead information through a **Webhook**, calculates a lead score using JavaScript, categorizes the lead into **High**, **Medium**, or **Low** priority, and returns an appropriate response for follow-up actions.

---

## Overview

This workflow simulates a CRM lead qualification system used by sales teams.

When a new lead submits their information, the workflow:

- Receives lead details via an HTTP POST webhook
- Calculates a lead score based on business rules
- Assigns a priority level
- Determines the next action for the sales or marketing team
- Returns a JSON response indicating the lead status

This project demonstrates real-world automation using webhooks, JavaScript, decision logic, and workflow branching.

---

## Features

- Accepts lead information through an HTTP Webhook
- Calculates a lead score using custom JavaScript
- Automatically classifies leads into High, Medium, or Low priority
- Uses Switch nodes for workflow branching
- Returns structured JSON API responses
- Demonstrates rule-based decision automation

---

## Workflow Architecture

```text
                HTTP POST
                     │
                     ▼
             ┌────────────────┐
             │    Webhook     │
             └───────┬────────┘
                     │
                     ▼
          ┌──────────────────────┐
          │ JavaScript Code Node │
          │----------------------│
          │ Calculate Lead Score │
          │ Assign Priority      │
          └──────────┬───────────┘
                     │
                     ▼
              ┌─────────────┐
              │   Switch    │
              └───┬────┬────┘
                  │    │
          HIGH    │    │    LOW
                  │ MEDIUM
                  │
      ┌───────────┼─────────────┐
      ▼           ▼             ▼
┌──────────┐ ┌──────────┐ ┌──────────┐
│High Lead │ │Medium    │ │Low Lead  │
│Set Node  │ │Set Node  │ │Set Node  │
└────┬─────┘ └────┬─────┘ └────┬─────┘
     ▼            ▼            ▼
 Success      Success      Success
 Response     Response     Response
```

---

## Nodes Used

### 1. Webhook

Receives incoming lead information via an HTTP **POST** request.

**Webhook Path**

```text
/lead-qualification
```

---

### 2. Code (JavaScript)

Calculates the lead score based on predefined business rules.

### Scoring Rules

| Rule | Points |
|------|-------:|
| Service is **AI Automation** | +30 |
| Budget is greater than **₹40,000** | +40 |
| Company name is provided | +20 |
| Valid email address | +10 |

Maximum Score: **100**

---

### Priority Classification

| Score | Priority |
|-------:|----------|
| 80–100 | HIGH |
| 50–79 | MEDIUM |
| Below 50 | LOW |

---

### 3. Switch Node

Routes the workflow according to the calculated priority.

Possible branches:

- HIGH
- MEDIUM
- LOW

---

### 4. High Priority (Set Node)

Assigned Action:

| Field | Value |
|--------|-------|
| Team | Sales |
| Action | Immediate follow-up required |

---

### 5. Medium Priority (Set Node)

Assigned Action:

| Field | Value |
|--------|-------|
| Team | Sales |
| Action | Follow up within 24 hours |

---

### 6. Low Priority (Set Node)

Assigned Action:

| Field | Value |
|--------|-------|
| Team | Marketing |
| Action | Added to Newsletter |

---

### 7. Respond to Webhook

Returns a JSON response based on the assigned priority.

---

## Sample API Request

```http
POST /lead-qualification
Content-Type: application/json
```

```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "company": "ABC Technologies",
  "service": "AI Automation",
  "budget": 60000
}
```

---

## Example Results

### High Priority

```json
{
  "status": "HIGH",
  "message": "Immediate Follow-up Required"
}
```

---

### Medium Priority

```json
{
  "status": "MEDIUM",
  "message": "Follow up within 24 hours"
}
```

---

### Low Priority

```json
{
  "status": "LOW",
  "message": "Added to newsletter"
}
```

---

## Lead Scoring Logic

Example calculation:

| Condition | Score |
|-----------|------:|
| AI Automation | +30 |
| Budget > ₹40,000 | +40 |
| Company Provided | +20 |
| Valid Email | +10 |
| **Total** | **100** |

Priority:

```text
HIGH
```

---

## Concepts Learned

- Webhook automation
- Building REST-style APIs with n8n
- JavaScript-based business logic
- Lead scoring algorithms
- Conditional routing using Switch nodes
- JSON response handling
- Workflow branching

---

## How to Use

1. Import the workflow into n8n.
2. Activate the workflow.
3. Copy the Production Webhook URL.
4. Send a POST request with lead details.
5. The workflow calculates the lead score.
6. The lead is categorized as HIGH, MEDIUM, or LOW priority.
7. A JSON response is returned.

---

## Real-World Use Cases

- CRM lead qualification
- Sales automation
- Marketing automation
- Client onboarding
- Website inquiry processing
- AI agency lead filtering
- SaaS demo request qualification

---

## Possible Enhancements

- Store qualified leads in Google Sheets
- Save leads to MySQL or PostgreSQL
- Push High Priority leads to Salesforce or HubSpot
- Send Slack notifications for HOT leads
- Trigger email sequences automatically
- Integrate with WhatsApp or Telegram
- Use AI to analyze lead intent
- Add duplicate lead detection
- Include industry-specific scoring rules

---

## License

This project is open source and available under the MIT License.

---

## Author

Built as part of an **n8n Learning Journey** to explore lead scoring, webhook automation, JavaScript business logic, and workflow branching for real-world sales and marketing automation.