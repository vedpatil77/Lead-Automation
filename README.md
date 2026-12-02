# AI Lead Automation (n8n)

Turns every new form submission into a personalised email reply, an AI lead score, and a logged row in Google Sheets, with no manual work.

![n8n](https://img.shields.io/badge/built%20with-n8n-EA4B71?logo=n8n&logoColor=white)
![Gemini](https://img.shields.io/badge/AI-Gemini%203.5%20Flash-4285F4?logo=googlegemini&logoColor=white)
![Google Sheets](https://img.shields.io/badge/data-Google%20Sheets-34A853?logo=googlesheets&logoColor=white)
![Gmail](https://img.shields.io/badge/email-Gmail-EA4335?logo=gmail&logoColor=white)

**[Live dashboard (demo data)](https://YOUR-USERNAME.github.io/lead-automation/)**

## What it does

A visitor fills in the Google Form. Within a minute:

1. **New Lead** detects the new row in the linked Google Sheet.
2. **Write reply** asks Gemini for a warm, personalised email under 100 words.
3. **Send Email** sends it to the lead through Gmail.
4. **Score Lead** classifies the lead as HOT, WARM or COLD.
5. **Log to Sheet** writes the reply, status, send time and score back to the same row.

```mermaid
flowchart LR
  A[Google Form] --> B[Google Sheet]
  B -->|new row| C[New Lead trigger]
  C --> D[Write reply - Gemini]
  D --> E[Send Email - Gmail]
  E --> F[Score Lead - Gemini]
  F --> G[Log to Sheet]
```

## Lead scoring

| Score | Meaning |
|-------|---------|
| HOT | Mentions a budget, urgency or deadline, or asks for a quote or call |
| WARM | Interested but still exploring, or asking general questions |
| COLD | Vague, just browsing, or looks like spam |

## Setup

1. Import `workflow/lead-automation.json` in n8n (Workflows → Import from file).
2. Connect credentials: Google Sheets, Gmail, and Google Gemini.
3. Replace `YOUR_GOOGLE_SHEET_ID` in the trigger and the Log to Sheet node with your sheet.
4. Make sure the sheet has these columns: `Timestamp`, `Full Name`, `Email Address`, `Phone Number`, `Service Interested In`, `Message`, `AI Response`, `Status`, `Sent At`, `Lead Score`.
5. Replace `[Your Company Name]` in the Write reply prompt, then publish the workflow.

## Repository layout

```
workflow/lead-automation.json   n8n workflow export (no credentials)
docs/index.html                 dashboard page (GitHub Pages)
```

## Notes

- The export contains no credentials or sheet IDs. Never commit them.
- The dashboard uses sample data. Connect it to your sheet's published CSV to show live numbers.

## Author

Ved, B.Tech AI, Parul University.
