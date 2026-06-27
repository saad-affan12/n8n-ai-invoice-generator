# Workflow Explanation

## Input

The workflow expects structured invoice data such as customer name, invoice number, line items, and totals.

## Output

The workflow produces:

- an HTML invoice
- an email body
- an attachment sent through SMTP

## Connections

The nodes connect in sequence from data preparation to delivery.

## Best practices

- Keep invoice data normalized
- Use a consistent date format
- Validate totals before sending
