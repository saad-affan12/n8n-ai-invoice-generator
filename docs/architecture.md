# Architecture

## System overview

The workflow begins with a manual trigger and uses a short chain of nodes to generate and deliver an invoice.

## Node breakdown

- Manual Trigger: starts the workflow
- Invoice Data: holds invoice metadata and line items
- Generate Invoice HTML: creates the invoice markup
- Send Invoice Email: delivers the invoice through SMTP

## Data flow

1. The workflow receives invoice input data.
2. The data is transformed into an HTML invoice.
3. The invoice is attached to the outbound email.
4. The SMTP node sends the message to the customer.

## Validation

Before deployment, verify that:

- the invoice data is valid
- the email subject is correct
- the attachment is present
- the SMTP credentials work
