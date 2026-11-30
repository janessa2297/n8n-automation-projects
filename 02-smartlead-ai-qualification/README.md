# SmartLead AI — Lead Qualification & CRM Automation

An AI-powered lead qualification and CRM automation workflow built with n8n, OpenAI, Google Sheets, and Gmail.

## Project Overview

SmartLead AI automates the process of collecting, validating, scoring, classifying, and managing business inquiries.

The system evaluates potential customers based on their estimated budget, project timeline, and buying intent. Leads are automatically classified as Hot, Warm, or Cold and routed to the appropriate business process.

## Business Problem

Businesses often spend valuable time manually reviewing inquiries, identifying qualified prospects, updating CRM records, and notifying sales teams.

SmartLead AI addresses these challenges by automating lead qualification and prioritization, allowing sales teams to focus on high-value opportunities.

## Key Features

- Automated lead capture through n8n Forms
- Lead data normalization and validation
- AI-powered lead scoring and classification
- Structured AI output using a JSON schema
- Email-based duplicate detection
- Automated CRM record creation
- Conditional lead routing
- HTML email notifications for high-priority leads
- Automated CRM status updates
- Follow-up and nurture queue management

## Tech Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and orchestration |
| OpenAI GPT-5 mini | AI-powered lead qualification |
| Structured Output Parser | Structured AI responses |
| Google Sheets | CRM database |
| Gmail | Automated email notifications |
| n8n Forms | Lead capture |

## Workflow Architecture

![SmartLead AI Workflow](screenshots/01-smartlead-workflow.png)

```mermaid
flowchart TD
    A[Business Inquiry Form] --> B[Normalize Lead Data]
    B --> C{Validate Lead Data}
    C -->|Invalid| D[Stop]
    C -->|Valid| E[AI Lead Qualification]
    E --> F[Check Duplicate Lead]
    F --> G{Is Duplicate Lead?}
    G -->|Yes| H[Stop Duplicate Submission]
    G -->|No| I[Save Qualified Lead to CRM]
    I --> J{Route Qualified Lead}
    J -->|Hot| K[Send Gmail Alert]
    K --> L[Update Notification Status]
    J -->|Warm| M[Queue for Follow-up]
    J -->|Cold| N[Queue for Nurture]
```

## AI Lead Scoring System

Each lead receives a score from 0 to 100 based on three qualification criteria.

| Criteria | Maximum Points |
|---|---:|
| Estimated Budget | 40 |
| Project Timeline | 30 |
| Buying Intent | 30 |
| **Total** | **100** |

### Budget Scoring

| Estimated Budget | Points |
|---|---:|
| Below $500 | 5 |
| $500 - $1,000 | 10 |
| $1,001 - $3,000 | 20 |
| $3,001 - $5,000 | 35 |
| Above $5,000 | 40 |
| Not Sure Yet | 0 |

### Timeline Scoring

| Project Timeline | Points |
|---|---:|
| Immediately (ASAP) | 30 |
| Within 1 Week | 25 |
| Within 1 Month | 20 |
| Within 3 Months | 10 |
| Just Exploring | 0 |

### Buying Intent Scoring

| Buying Intent | Points |
|---|---:|
| Clear requirements, approved budget, and ready to start | 30 |
| Clear interest with some uncertainty | 20 |
| General or vague interest | 10 |
| No clear buying intent | 0 |

## Lead Classification and Routing

| Classification | Score | Automated Action |
|---|---:|---|
| Hot | 75–100 | Send email alert and update notification status |
| Warm | 40–74 | Mark as Follow-up Required |
| Cold | 0–39 | Add to Nurture Queue |

## Structured AI Output

The AI model returns structured qualification results containing:

- Lead score
- Lead classification
- Qualification reasoning
- Recommended action

Example output:

```json
{
  "lead_score": 90,
  "lead_classification": "Hot",
  "reasoning": "Budget: 35 points; Timeline: 25 points; Buying intent: 30 points.",
  "recommended_action": "Contact the lead within 24 hours."
}
```

## CRM Integration

Google Sheets serves as a lightweight CRM database that stores customer information, qualification results, recommended actions, lead statuses, notification statuses, and timestamps.

The workflow checks existing email addresses before creating new CRM records to prevent duplicate submissions during sequential processing.

![CRM Results](screenshots/02-crm-results.png)

## Automated Hot Lead Notification

When a lead is classified as Hot, the workflow sends a formatted HTML email containing customer information, project requirements, AI qualification results, and recommended next steps.

After a successful Gmail send operation, the CRM notification status is updated to Sent.

![Hot Lead Email Alert](screenshots/03-hot-lead-alert.png)

## Data Validation

The workflow validates required customer information and email formatting before AI processing.

The n8n Form also provides built-in email validation to prevent incorrectly formatted email submissions.

![Invalid Email Validation](screenshots/04-invalid-email-validation.png)

## QA Testing and Validation

The workflow was tested using fictional customer records to verify lead qualification, conditional routing, CRM updates, duplicate prevention, and form validation.

| Test ID | Test Scenario | Actual Result | Status |
|---|---|---|---|
| TC-01 | Hot Lead | Score 90; CRM record and email notification verified through node tests | Passed |
| TC-02 | Warm Lead | Score 60; Follow-up Required after configuration fix and retest | Passed |
| TC-03 | Cold Lead | Score 5; Nurture Queue and Not Required notification status | Passed |
| TC-04 | Duplicate Lead | Existing email detected; no additional CRM record created | Passed |
| TC-05 | Invalid Email | Submission blocked by form-level email validation | Passed |

### Sample CRM Results

| Customer | Score | Classification |
|---|---:|---|
| Michael Anderson | 90 | Hot |
| Sarah Mitchell | 60 | Warm |
| Daniel Brooks | 5 | Cold |

All customer records used for testing are fictional.

## Setup Instructions

1. Download the workflow JSON from the workflows directory.
2. Import the JSON into an n8n instance.
3. Configure OpenAI, Google Sheets, and Gmail credentials.
4. Create a Google Sheets CRM database with the required column headers.
5. Update the Google Sheets document and sheet references.
6. Configure the Gmail notification recipient.
7. Verify the AI model and structured output parser settings.
8. Execute the workflow and submit a test inquiry.
9. Verify the AI output, CRM records, and notification behavior.

## Project Structure

```text
02-smartlead-ai-qualification/
├── README.md
├── workflows/
│   └── 01-smartlead-ai-qualification.json
└── screenshots/
    ├── 01-smartlead-workflow.png
    ├── 02-crm-results.png
    ├── 03-hot-lead-alert.png
    └── 04-invalid-email-validation.png
```

## Business Value

- Reduces repetitive manual lead qualification
- Helps sales teams prioritize high-value prospects
- Centralizes customer information
- Reduces duplicate CRM entries
- Supports consistent lead management
- Enables timely notifications for qualified prospects

## Current Limitations and Future Improvements

- Move duplicate detection before AI qualification to reduce unnecessary API usage.
- Implement automated follow-up emails for Warm Leads.
- Implement scheduled nurture campaigns for Cold Leads.
- Add error handling, retry mechanisms, and execution monitoring.
- Add deterministic validation of AI scores and classifications.
- Test the validation node's False branch independently.
- Perform a complete Hot Lead end-to-end regression test.
- Implement database-level uniqueness constraints for concurrent submissions.
- Integrate with dedicated CRM platforms such as GoHighLevel or HubSpot.

## Skills Demonstrated

- AI workflow automation
- Prompt engineering
- Structured AI output
- Conditional logic and workflow routing
- CRM integration
- Data validation and normalization
- Duplicate detection
- Automated HTML email notifications
- Workflow debugging
- Functional and scenario-based QA testing
- Technical documentation

## Project Status

Completed portfolio prototype with core functionality tested in an n8n development environment.

This project demonstrates a practical AI-powered lead qualification and CRM automation solution using low-code tools. It is intended for portfolio and educational purposes rather than production deployment.
