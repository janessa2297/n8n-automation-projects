# SmartInbox AI — Email Management & Customer Support Automation

## Project Overview

SmartInbox AI is an AI-powered email management and customer support automation built with n8n. It automatically analyzes incoming emails, identifies customer intent, determines urgency and sentiment, generates suggested replies, and routes messages based on their support requirements.

The workflow also maintains a centralized support ticket database using Google Sheets and implements a human-in-the-loop approach through Gmail drafts.

## Business Objectives

- Reduce manual email triage and classification.
- Identify urgent customer concerns.
- Improve customer support response efficiency.
- Generate AI-assisted email reply drafts.
- Maintain centralized support ticket records.
- Minimize unnecessary responses to informational emails.

## Tools & Technologies

| Tool | Purpose |
|---|---|
| n8n | Workflow automation |
| Gmail | Email monitoring, notifications, drafts, and labeling |
| OpenAI GPT-5 Mini | AI-powered email analysis |
| Structured Output Parser | Structured AI responses |
| Google Sheets | Support ticket database |

## Workflow Architecture

![SmartInbox AI Workflow](screenshots/01-smartinbox-workflow.png)

The workflow follows these main stages:

1. Monitor incoming emails using Gmail Trigger.
2. Retrieve the complete email content.
3. Normalize email data and generate a ticket ID.
4. Analyze the email using OpenAI.
5. Save the support ticket to Google Sheets.
6. Route the email based on escalation and reply requirements.
7. Perform the appropriate Gmail action.
8. Update the support ticket status.

## Core Features

### AI Email Analysis

The AI model generates structured information including:

- Email category
- Customer sentiment
- Urgency level
- Issue summary
- Reply requirement
- Escalation requirement
- Recommended action
- Suggested email reply

### Intelligent Email Routing

| Route | Automated Action |
|---|---|
| Urgent | Send an internal escalation alert and create a reply draft when required |
| Reply Required | Generate and save a Gmail reply draft |
| No Reply Required | Apply a Gmail label without generating a reply |

### Human-in-the-Loop

Customer replies are saved as Gmail drafts rather than automatically sent. This allows support agents to review, edit, and approve AI-generated responses before sending them.

### Support Ticket Management

Google Sheets serves as a centralized support ticket database containing email information, AI analysis, recommended actions, reply drafts, processing timestamps, and ticket statuses.

## QA Testing Results

Three controlled test scenarios were validated during development.

| Test Scenario | Urgency | Escalation Status | Draft Status | Result |
|---|---|---|---|---|
| Urgent Customer Complaint | High | Sent | Created | Passed |
| Pricing Inquiry | Low | Not Required | Created | Passed |
| Informational Update | Low | Not Required | Not Required | Passed |

Testing included individual node executions and controlled workflow executions using pinned test data.

## Project Screenshots

### Urgent Escalation Alert

![Escalation Alert](screenshots/06-escalation-alert.png)

### AI-Generated Reply Draft

![AI Reply Draft](screenshots/07-ai-reply-draft.png)

### Support Ticket Database

![Support Ticket Database](screenshots/05-support-ticket-database.png)

### No Reply Required Label

![Gmail Label](screenshots/08-gmail-label.png)

## Workflow File

[Download the n8n Workflow JSON](workflows/03-smartinbox-ai.json)

The exported workflow has been sanitized for public portfolio sharing.

## Setup Instructions

1. Import the workflow JSON into n8n.
2. Configure Gmail, OpenAI, and Google Sheets credentials.
3. Create and configure the support ticket spreadsheet.
4. Configure the Gmail label for emails that do not require a reply.
5. Set the internal escalation recipient.
6. Review the Gmail Trigger search filter.
7. Test the workflow before activating it.

## Current Limitations & Future Improvements

- Duplicate alert and draft prevention.
- Dedicated error handling and retry mechanisms.
- Production email filtering and automated email loop prevention.
- Multi-email and concurrency testing.
- Customer support SLA tracking.
- Integration with dedicated helpdesk platforms.

The workflow currently uses a restricted Gmail search filter for controlled demonstration purposes.

## Skills Demonstrated

- AI workflow automation
- Prompt engineering
- Structured AI output parsing
- Conditional workflow routing
- Gmail integration
- Google Sheets integration
- Data normalization and mapping
- Human-in-the-loop automation
- Functional testing and debugging
- Workflow documentation

## Project Status

Completed — Portfolio Demonstration

All three intended routing scenarios were functionally tested. Additional safeguards and deployment testing are required before production use.

