A good `README.md` makes your GitHub repository look professional and ensures that if you (or a teammate) ever need to redeploy this workflow, you know exactly how to set it up.

You can create a new file in your repo named **README.md** and paste the following content:

---

# 📊 n8n Workflow: Customer Health & Churn Risk Engine

This repository contains an automated n8n workflow designed to monitor customer activity, calculate a dynamic **Health Score**, and trigger retention plays in HubSpot and Slack.

## 🚀 Overview

The workflow runs daily at **7:00 AM UTC**. It fetches active subscriptions, analyzes product usage data (logins, itineraries, client shares), and checks for open support tickets to determine a risk tier for every customer.

### The Scoring Logic

The health score starts at **100** and decreases based on the following weights:

* **Login Recency (25%):** Penalties for 7, 14, or 30+ days of inactivity.
* **Product Usage (25%):** Penalties if fewer than 3 itineraries were created in 30 days.
* **Client Engagement (20%):** Penalties for low client-sharing activity.
* **Support Burden (15%):** Deductions for open and high-priority tickets.
* **Retention Recency (15%):** Deductions if no itineraries were created in the last 21 days.

---

## 🛠 Setup & Requirements

### Environment Variables

This workflow uses environment variables to keep sensitive IDs out of the code. Ensure the following are set in your n8n instance:

| Variable | Description |
| --- | --- |
| `AT_RISK_SEQUENCE_ID` | HubSpot Sequence ID for "At-Risk" advisors. |
| `CRITICAL_RETENTION_SEQUENCE_ID` | HubSpot Sequence ID for "Critical" churn risks. |
| `HUBSPOT_PORTAL_ID` | Your HubSpot Portal/Hub ID for direct linking. |
| `RETENTION_PIPELINE_ID` | The ID of your HubSpot Retention pipeline. |
| `RETENTION_STAGE_IDENTIFIED` | The ID of the "Risk Identified" stage in your pipeline. |
| `GOOGLE_SHEETS_ID` | The Spreadsheet ID for logging interventions. |

### Required Credentials

You will need to configure the following credentials in n8n:

* **HTTP Header Auth:** For Travefy Internal API.
* **HTTP Header Auth:** For HubSpot API (Private App Token).
* **Slack OAuth2:** For sending alerts to the CS team.
* **Google Sheets OAuth2:** For intervention logging.

---

## 🔄 Workflow Logic Flow

1. **Fetch:** Pulls all active subscriptions.
2. **Analyze:** Queries product activity and HubSpot tickets for each user.
3. **Calculate:** Runs a JavaScript node to generate the `health_score` and `risk_tier`.
4. **Route:** * 🟢 **Healthy:** No action taken.
* 🟡 **At-Risk:** Creates a HubSpot Task and enrolls in an email sequence.
* 🔴 **Critical:** Sends a Slack alert, creates a Retention Deal, and triggers urgent tasks.


5. **Re-evaluate:** After 5 days, the workflow checks if "At-Risk" users have re-engaged before clearing their status or escalating.

---

## 📥 How to Import

1. Copy the content of `customer-health-score.json`.
2. Open a new workflow in n8n.
3. Paste (**Ctrl+V**) directly onto the canvas.
4. Configure the credentials and environment variables listed above.

---

**Would you like me to add a section explaining how to customize the "Health Score" math if your business goals change?**
