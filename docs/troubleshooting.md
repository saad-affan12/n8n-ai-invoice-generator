# Troubleshooting

## Workflow import fails

- Confirm the file is valid JSON
- Re-export the workflow from n8n if the file was edited manually
- Check for unsupported node versions

## SMTP delivery fails

- Verify the host, port, user, and password
- Try a different port such as 587 or 465
- Confirm your provider allows SMTP relay

## Missing attachment

- Confirm the attachment field points to the generated invoice item
- Review the email node output
