# Day 1 - Data Flow Practice

A beginner-friendly n8n workflow demonstrating how data flows between nodes using **Manual Trigger**, **Set**, and **Code (JavaScript)** nodes. The workflow simulates a simple order processing system by calculating the subtotal, tax, and final total for a customer's purchase.

---

## Overview

This workflow is designed to help understand the basics of data handling in n8n. It starts with manually triggering the workflow, creates sample order data, performs calculations using JavaScript, and outputs a structured order summary.

---

## Features

- Manual execution for testing workflows
- Creates sample customer order data
- Calculates:
  - Subtotal
  - GST/Tax (18%)
  - Final Total
- Generates a human-readable order message
- Demonstrates passing data between nodes

---

## 🛠 Workflow Architecture

```text
┌───────────────────┐
│  Manual Trigger   │
└─────────┬─────────┘
          │
          ▼
┌───────────────────┐
│   Edit Fields     │
│  (Set Node)       │
│-------------------│
│ Customer          │
│ Product           │
│ Price             │
│ Quantity          │
└─────────┬─────────┘
          │
          ▼
┌───────────────────┐
│ JavaScript Code   │
│-------------------│
│ Calculate         │
│ • Subtotal        │
│ • Tax (18%)       │
│ • Total           │
│ • Order Message   │
└───────────────────┘
```

---

## Nodes Used

### 1. Manual Trigger
Starts the workflow manually by clicking **Execute Workflow**.

### 2. Edit Fields (Set Node)
Creates sample order information.

| Field | Value |
|--------|-------|
| Customer | Gayatri |
| Product | Laptop |
| Price | 75000 |
| Quantity | 2 |

---

### 3. Code (JavaScript)

Performs the following calculations:

```javascript
Subtotal = Price × Quantity

Tax = Subtotal × 18%

Total = Subtotal + Tax
```

It also generates an order summary message.

Example:

```
Gayatri ordered 2 Laptop
```

---

## Sample Output

```json
{
  "customer": "Gayatri",
  "product": "Laptop",
  "subtotal": 150000,
  "tax": 27000,
  "total": 177000,
  "message": "Gayatri ordered 2 Laptop"
}
```

---

## Concepts Learned

- Data flow between nodes
- Using the Set node to create structured data
- Accessing input data in JavaScript
- Performing calculations inside a Code node
- Returning custom JSON output
- Basic workflow debugging

---

## How to Use

1. Import the workflow JSON into n8n.
2. Open the workflow.
3. Click **Execute Workflow**.
4. View the output from the **Code** node.

---

## Workflow Purpose

This workflow is intended for learning and practicing:

- n8n fundamentals
- Data transformation
- JavaScript within n8n
- Building simple automation logic

---

## Possible Enhancements

- Accept input through a Webhook
- Read orders from Google Sheets
- Store results in a database
- Send invoice emails automatically
- Generate PDF receipts
- Add discount calculations
- Handle multiple products dynamically

---

## License

This project is open source and available under the MIT License.

---

## Author

Built as part of an **n8n Learning Journey** to understand workflow automation, data transformation, and JavaScript integration.