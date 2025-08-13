# n8n Automation Workflows

This repository contains sample **n8n automation workflows** demonstrating integrations and process automation relevant to product management, documentation maintenance, and team productivity.

## Workflows

### 1. Jira → Slack Weekly Digest (`jira-slack-digest.json`)
**Purpose:**  
Automates the generation and delivery of a weekly summary of Jira issues updated in the past 7 days. Sends a formatted digest to a Slack channel to keep teams informed.

**Features:**
- Cron trigger every Monday at 09:00 AM
- Fetches issue key, summary, status, assignee, and labels
- Formats output into a Slack-friendly digest
- Posts automatically to a chosen Slack channel

**Use Case:**  
Ideal for product managers and engineers who need a quick, weekly overview of ongoing work without manually checking Jira.

---

### 2. Confluence Cleanup Report (`confluence-cleanup-report.json`)
**Purpose:**  
Generates a weekly report of Confluence pages that have not been updated for more than 180 days. Sends this report to a Slack channel for documentation owners to review.

**Features:**
- Cron trigger every Monday at 10:00 AM
- Queries all pages in a given Confluence space
- Filters pages older than 180 days
- Sends a formatted list of outdated pages to Slack

**Use Case:**  
Helps maintain clean, up-to-date documentation by identifying stale pages.

---

## How to Use

1. **Download the JSON files:**
   - `jira-slack-digest.json`
   - `confluence-cleanup-report.json`

2. **Import into n8n:**
   - In your n8n instance, go to **Workflows → Import from File**
   - Upload the chosen JSON file
   - Configure the credentials for Jira, Slack, and/or Confluence

3. **Adjust Settings:**
   - Update JQL queries, Slack channels, and Confluence space IDs as needed
   - Modify schedule times in the Cron node

---

## Technologies & Tools Used
- **n8n** (Workflow Automation)
- **Jira REST API**
- **Confluence REST API**
- **Slack API**
- **JavaScript Function Nodes**
- **Cron Triggers**

---

## Author
**Rana Muneeb Hassan**  
- LinkedIn: [linkedin.com/in/ranamuneebhassan](https://linkedin.com/in/ranamuneebhassan)  
- Email: ranamuneebhassan@gmail.com

---

These workflows are provided as examples and can be adapted to fit different project management and documentation systems.
