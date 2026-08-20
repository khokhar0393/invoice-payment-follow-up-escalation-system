# 🧾 Invoice Payment Follow-Up & Escalation System

An n8n-powered invoice payment automation that monitors unpaid invoices, validates invoice records, determines payment status based on due dates, sends automated payment reminders, prevents duplicate reminders, escalates seriously overdue invoices, and handles invalid invoice records.

---

## 📸 Workflow Screenshots

### 1. Workflow Overview

![Workflow Overview](./screenshots/workflow-overview.png)

### 2. Invoice Tracking Sheet

![Invoice Tracking Sheet](./screenshots/invoice-tracking-sheet.png)

### 3. Due Soon Reminder

![Due Soon Reminder](./screenshots/due-soon-email.png)

### 4. Due Today Reminder

![Due Today Reminder](./screenshots/due-today-email.png)

### 5. Overdue Payment Reminder

![Overdue Payment Reminder](./screenshots/overdue-email.png)

### 6. Seriously Overdue Escalation

![Seriously Overdue Escalation](./screenshots/escalation-email.png)

### 7. Invalid Invoice Records

![Invalid Invoice Records](./screenshots/invalid-record-log.png)

### 8. Invalid Invoice Alert

![Invalid Invoice Alert](./screenshots/invalid-record-alert.png)

### 9. Duplicate Reminder Protection

![Duplicate Reminder Protection](./screenshots/duplicate-reminder-protection.png)

---

## ✨ Features

- ⏰ Runs automatically on a daily schedule
- 📊 Retrieves invoice records from Google Sheets
- ✅ Validates required invoice information
- 📧 Validates customer email addresses
- 📧 Validates account manager email addresses
- 📅 Validates invoice due dates
- 💳 Validates payment status
- 🧾 Determines the current invoice state
- 📧 Sends Due Soon payment reminders
- 📧 Sends Due Today payment reminders
- 📧 Sends Overdue payment reminders
- 🚨 Escalates seriously overdue invoices to the responsible account manager
- 🔄 Prevents duplicate reminders on the same day
- 🔢 Tracks reminder count
- 📅 Tracks the last reminder date
- 🚩 Tracks invoice escalation status
- 📝 Logs invalid invoice records separately
- ⚠️ Sends internal alerts for invalid invoice records
- 🛑 Prevents invalid records from entering normal invoice processing
- 📊 Updates invoice records after processing

---

## 🔄 Workflow Steps

### 1. Daily Invoice Processing

The workflow starts with a scheduled trigger that runs the invoice processing system automatically.

The workflow retrieves the latest invoice records from Google Sheets.

### 2. Retrieve Invoice Records

Invoice records are stored in Google Sheets and include information such as:

- Invoice ID
- Customer Name
- Customer Email
- Invoice Amount
- Invoice Date
- Due Date
- Payment Status
- Last Reminder Date
- Reminder Count
- Account Manager
- Account Manager Email
- Notes

### 3. Prepare Invoice Data

The invoice information is organized into a consistent structure before validation and processing.

The workflow also prepares the information required for invoice-state calculation and reminder handling.

### 4. Validate Invoice Records

Before an invoice enters normal processing, the workflow validates important information.

The validation checks include:

- Invoice ID
- Customer Email
- Due Date
- Payment Status
- Account Manager Email

Email addresses are checked for valid formatting, while Due Date is checked for valid date formatting.

Payment Status is validated against the supported invoice statuses.

### 5. Handle Invalid Invoice Records

If an invoice fails validation:

- The record is excluded from normal invoice processing
- An internal invalid-invoice alert is sent
- The invalid record is logged in the Invalid sheet
- The error reason is recorded
- The error date is recorded

Examples of detected errors include:

- `Invalid Due Date`
- `Invalid Customer Email`
- `Invalid Account Manager`
- `Invalid Payment Status`
- Missing required information

### 6. Determine Invoice State

Valid invoices are evaluated based on their payment status and due date.

The workflow determines whether an invoice is:

| Condition | Invoice State |
|---|---|
| Paid | Paid |
| Approaching due date | Due Soon |
| Due today | Due Today |
| Past due date | Overdue |
| Beyond escalation period | Seriously Overdue |

### 7. Route Invoice by State

After determining the invoice state, the workflow routes the invoice to the appropriate processing branch.

#### Paid Invoice

- No payment reminder is sent
- Invoice state is updated to `Paid`
- Reminder history is maintained appropriately
- Escalation status is reset

#### Due Soon

- Checks for an existing reminder sent on the same day
- Sends a friendly payment reminder when required
- Updates the last reminder date
- Increases the reminder count

#### Due Today

- Checks for duplicate reminders
- Sends a payment-due-today reminder
- Updates reminder tracking information

#### Overdue

- Checks reminder history
- Sends an overdue payment notification when required
- Updates reminder tracking information

#### Seriously Overdue

- Checks escalation eligibility
- Sends an escalation email to the responsible account manager
- Updates the invoice escalation status
- Prevents repeated escalation processing

---

## 🔁 Duplicate Reminder Protection

The workflow prevents the same invoice from receiving the same reminder repeatedly on the same day.

Before sending a reminder, the workflow checks:

- Invoice state
- Last reminder date
- Current date

If the reminder has already been sent for that invoice on the current day, the workflow blocks the duplicate reminder.

Example:

```text
Invoice ID: INV-1003
Invoice State: Due Today
Last Reminder Date: 2026-08-21
Current Date: 2026-08-21

Result:
Duplicate Reminder Blocked
Reason: Reminder already sent today

---
```

## 🚨 Escalation Logic

Invoices that remain unpaid beyond the defined escalation period are treated as seriously overdue.

The workflow then:

1. Identifies the invoice as seriously overdue
2. Checks whether it has already been escalated
3. Sends an escalation email to the responsible Account Manager
4. Updates the `Escalated` status
5. Preserves the existing reminder history

This prevents repeated escalation notifications while maintaining invoice activity history.

---

## 📊 Google Sheets Structure

### Invoice Sheet

The main invoice tracking sheet contains fields such as:

| Field | Description |
|---|---|
| Invoice ID | Unique invoice identifier |
| Customer Name | Customer or company name |
| Customer Email | Customer email address |
| Invoice Amount | Outstanding invoice amount |
| Invoice Date | Date the invoice was issued |
| Due Date | Invoice payment due date |
| Payment Status | Paid / Unpaid |
| Last Reminder Date | Date of the latest reminder |
| Reminder Count | Number of reminders sent |
| Account Manager | Responsible account manager |
| Account Manager Email | Account manager's email |
| Notes | Additional invoice information |
| Invoice State | Current invoice state |
| Escalated | Escalation status |

### Invalid Invoice Sheet

Invalid records are stored separately with information such as:

| Field | Description |
|---|---|
| Invoice ID | Invalid invoice identifier |
| Customer Name | Customer name |
| Customer Email | Customer email |
| Invoice Amount | Invoice amount |
| Invoice Date | Invoice issue date |
| Due Date | Provided due date |
| Payment Status | Provided payment status |
| Last Reminder Date | Previous reminder date |
| Reminder Count | Previous reminder count |
| Account Manager | Account manager |
| Account Manager Email | Account manager email |
| Notes | Invoice notes |
| Error Reason | Validation failure reason |
| Error Date | Date the error was detected |

---

## 🧪 Testing Scenarios

### Paid Invoice

**Payment Status:** `Paid`

**Expected Result:**

- Invoice classified as `Paid`
- No reminder email sent
- Invoice state updated
- Escalation status maintained correctly

### Due Soon Invoice

**Payment Status:** `Unpaid`

**Invoice State:** `Due Soon`

**Expected Result:**

- Friendly reminder email sent
- Reminder count updated
- Last reminder date updated

### Due Today Invoice

**Payment Status:** `Unpaid`

**Invoice State:** `Due Today`

**Expected Result:**

- Due-today reminder sent
- Reminder tracking updated
- Duplicate protection applied

### Overdue Invoice

**Payment Status:** `Unpaid`

**Invoice State:** `Overdue`

**Expected Result:**

- Overdue reminder sent
- Reminder count updated
- Last reminder date updated

### Seriously Overdue Invoice

**Payment Status:** `Unpaid`

**Invoice State:** `Seriously Overdue`

**Expected Result:**

- Account manager escalation email sent
- Escalation status updated
- Existing reminder history preserved
- Repeated escalation prevented

### Duplicate Reminder

**Invoice:** `INV-1003`

**Invoice State:** `Due Today`

**Expected Result:**

- Existing reminder detected
- Duplicate reminder blocked
- No second reminder email sent

### Invalid Due Date

**Example:** `abc`

**Expected Result:**

- Invalid invoice detected
- `Invalid Due Date` recorded
- Internal alert sent
- Record excluded from normal processing

### Invalid Account Manager Email

**Example:** `manager`

**Expected Result:**

- Invalid account manager email detected
- `Invalid Account Manager` recorded
- Internal alert sent
- Record excluded from normal processing

### Invalid Payment Status

**Example:** `Pending Review`

**Expected Result:**

- Invalid payment status detected
- `Invalid Payment Status` recorded
- Internal alert sent
- Record excluded from normal processing

---

## 🛠 Technologies Used

- **n8n** — Workflow automation
- **Google Sheets** — Invoice data storage and tracking
- **Gmail** — Customer reminders and internal notifications
- **Schedule Trigger** — Daily invoice processing
- **Conditional Logic** — Invoice validation and routing
- **Date Logic** — Due-date and overdue calculation
- **Data Validation** — Email, date, and payment-status validation

---

## 📁 Project Structure

```text
invoice-payment-follow-up-escalation-system/
│
├── README.md
│
└── screenshots/
    ├── workflow-overview.png
    ├── invoice-tracking-sheet.png
    ├── due-soon-email.png
    ├── due-today-email.png
    ├── overdue-email.png
    ├── escalation-email.png
    ├── invalid-record-log.png
    ├── invalid-record-alert.png
    └── duplicate-reminder-protection.png

    ---

   ```

 ## 🚀 Getting Started

### Prerequisites

- An n8n instance
- Google Sheets access
- Gmail account connected to n8n
- A Google Sheet containing invoice records

### Setup

1. Import the workflow into your n8n instance.
2. Connect your Google Sheets credentials.
3. Connect your Gmail credentials.
4. Configure the invoice tracking Google Sheet.
5. Configure the Invalid Invoice sheet.
6. Verify the invoice data structure.
7. Activate the workflow.
8. Test different invoice states and validation scenarios.
9. Verify reminder emails, escalation emails, and invalid-record alerts.
10. Verify duplicate reminder protection.

---

## 💡 Use Cases

This automation can be used by:

- B2B service companies
- Agencies
- Consulting businesses
- SaaS companies
- Freelance businesses
- Accounting and finance teams
- Subscription businesses
- Small and medium-sized businesses

It helps finance teams reduce manual invoice follow-ups, prevent missed reminders, maintain payment activity history, and escalate seriously overdue invoices automatically.

---

## 📌 Project Status

**Completed and Tested ✅**

The workflow successfully handles:

- Daily invoice processing
- Invoice record validation
- Due-date validation
- Payment status validation
- Customer email validation
- Account manager email validation
- Due Soon reminders
- Due Today reminders
- Overdue reminders
- Seriously overdue escalation
- Duplicate reminder protection
- Reminder history tracking
- Escalation tracking
- Invalid invoice logging
- Invalid invoice alerts
- Google Sheets updates

---

## 👨‍💻 Author

**Babar Abbas Khokhar**
