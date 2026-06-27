# Setup Guide

## Prerequisites

- Docker
- Docker Compose
- n8n
- SMTP credentials

## Local development

1. Clone the repository
2. Start n8n with Docker
3. Import the workflow file
4. Configure SMTP credentials
5. Run the workflow manually

## Docker

```bash
docker compose up -d
```

## n8n

Open your n8n instance and import the workflow from workflow/invoice-workflow.json.

## Running the workflow

- Click Execute Workflow
- Confirm the invoice data is populated
- Review the generated invoice attachment
- Check the inbox for delivery

## Troubleshooting

- If the workflow does not start, confirm the Manual Trigger node is active.
- If the email fails, verify SMTP credentials and encryption settings.
