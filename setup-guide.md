# Invoice Reminder Workflow — Setup Guide

**Product:** Invoice Reminder — Automatic Payment Chaser  
**Built with:** n8n  
**Time to set up:** ~20 minutes

---

## What this workflow does

Every morning at 9am, this workflow checks your invoice spreadsheet and automatically sends payment reminder emails to clients with unpaid invoices:

- **Due soon** — friendly heads-up when payment is due within 3 days
- **1st reminder** — polite follow-up when an invoice becomes overdue
- **2nd reminder** — firmer follow-up after 8+ days overdue
- **Final notice** — urgent message after 15+ days overdue

It tracks when each reminder was sent and won't chase the same client more than once every 3 days. The spreadsheet updates automatically after each email is sent.

---

## What you need before you start

- An n8n account (self-hosted or n8n Cloud)
- A Gmail account connected to n8n
- A Google account for Google Sheets

---

## Step 1 — Set up your invoice spreadsheet

Create a new Google Sheet with these exact column headers in row 1:

| Invoice No | Client Name | Client Email | Amount | Due Date | Status | Last Reminder Sent | Reminder Count |
|------------|-------------|--------------|--------|----------|--------|--------------------|----------------|

**Column rules:**
- **Invoice No** — your invoice reference (e.g. INV-001)
- **Client Name** — the client's first name or full name as you want it to appear in emails
- **Client Email** — the email address reminders will be sent to
- **Amount** — the amount owed (numbers only, e.g. 250 — not £250)
- **Due Date** — format as YYYY-MM-DD (e.g. 2024-07-15)
- **Status** — set to `Unpaid` for invoices to be chased; set to `Paid` to stop reminders
- **Last Reminder Sent** — leave blank (the workflow fills this in automatically)
- **Reminder Count** — leave blank (the workflow fills this in automatically)

---

## Step 2 — Import the workflow into n8n

1. Log in to your n8n instance
2. Click **"+ New workflow"** in the top right
3. Click the **three dots menu** (⋯) in the top right corner
4. Select **"Import from file"**
5. Choose the `.json` file you downloaded from Gumroad
6. The workflow will load automatically

---

## Step 3 — Edit the CONFIG node

The CONFIG node is the only place you need to enter your business details.

1. Click the **"⚙️ CONFIG — Edit This"** node
2. Update the two fields:
   - **business_name** — your name or business name (this appears at the bottom of every email)
   - **business_email** — your email address (for reference — emails are sent from your Gmail account)
3. Click anywhere outside the node to save

---

## Step 4 — Connect your Google Sheets account

1. Click the **"Get Invoice Sheet"** node
2. In the right panel, click **"Credential for Google Sheets"**
3. Click **"Create new credential"**
4. Follow the prompts to sign in with your Google account and grant n8n access
5. Click **Save**
6. Now connect the spreadsheet:
   - In the **"Document"** field, click the dropdown and select your invoice spreadsheet
   - In the **"Sheet"** field, select **Sheet1** (or whatever your sheet tab is named)
7. Repeat steps 1–6 for the **"Update Invoice Row"** node — you can select the same credential

---

## Step 5 — Connect your Gmail account

1. Click the **"Send Due Soon Email"** node
2. In the right panel, click **"Credential for Gmail"**
3. Click **"Create new credential"**
4. Follow the prompts to sign in with your Google account and grant n8n access
5. Click **Save**
6. Repeat for the remaining three email nodes — select the same Gmail credential each time:
   - **Send 1st Overdue Reminder**
   - **Send 2nd Overdue Reminder**
   - **Send Final Notice**

---

## Step 6 — Test the workflow

Before activating, do a test run with a real invoice row.

1. In your spreadsheet, add a test row with:
   - A past due date (so it's already overdue)
   - Your own email address in the Client Email column
   - Status set to `Unpaid`
2. In n8n, click **"Execute workflow"** (the play button at the bottom)
3. You should receive a reminder email within a few seconds
4. Check your spreadsheet — **Last Reminder Sent** and **Reminder Count** should be filled in automatically
5. Delete the test row from the spreadsheet when done, or change Status to `Paid`

---

## Step 7 — Activate the workflow

Once testing looks good:

1. Click the toggle at the top of the workflow (it will say **"Inactive"**)
2. Switch it to **"Active"**
3. The workflow will now run automatically every morning at 9am

---

## Adjusting the reminder timing

If you want to change when reminders are sent, open the **"Filter & Classify Invoices"** node and edit the two values at the top of the code:

```javascript
const CONFIG = {
  due_soon_days: 3,           // send "due soon" email this many days before due date
  min_days_between_reminders: 3  // don't chase the same client more than once in this many days
};
```

The overdue stages are fixed at:
- **1st reminder:** 0–7 days overdue
- **2nd reminder:** 8–14 days overdue
- **Final notice:** 15+ days overdue

---

## Troubleshooting

**No emails sending?**
- Check the Gmail credential is connected on all four email nodes (green dot in top right corner of each)
- Make sure the workflow is set to Active, not Inactive
- Check your spreadsheet: Status must be exactly `Unpaid` (capital U, no extra spaces)

**Spreadsheet not updating after emails send?**
- Check that the Google Sheets credential is connected on the **Update Invoice Row** node
- Make sure your spreadsheet column headers match exactly (Invoice No, Last Reminder Sent, Reminder Count)

**Emails going to spam?**
- Ask your first few clients to mark your email as "not spam"
- Consider using a custom domain email via Gmail for better deliverability

**Want to stop reminders for a specific invoice?**
- Change the Status column to `Paid` — the workflow will skip it from then on

---

## Need help?

Reply to your Gumroad receipt email and I'll get back to you.

---

## Want this built custom for your business?

This template covers the most common setup — but every business is different.

If you want a workflow built specifically around your tools, your process, and your clients, reply to this email and let's talk.

I offer a one-off setup fee starting from £300 depending on complexity, plus an optional monthly retainer from £50/month for ongoing maintenance, tweaks, and support.
