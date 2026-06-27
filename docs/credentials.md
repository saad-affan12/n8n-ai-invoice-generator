# Credentials Guide

## SMTP

Use an SMTP server that supports authenticated delivery. Common options include Gmail, Outlook, SendGrid, and a self-hosted relay.

## Google App Password

If using Gmail or Google Workspace, create an app password and use it instead of your primary account password.

## OAuth

OAuth is supported by some providers. If your provider offers OAuth, prefer it over plain password-based authentication when possible.

## Environment variables

Set secrets in your environment or in your n8n credential store.

```env
SMTP_HOST=smtp.example.com
SMTP_PORT=587
SMTP_USER=you@example.com
SMTP_PASSWORD=super-secret
```

## Security

- Never commit credentials to source control
- Use secrets management where possible
- Rotate passwords regularly
