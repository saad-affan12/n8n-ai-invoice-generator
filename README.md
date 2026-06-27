# n8n AI Invoice Generator

<div align="center">
  <img src="assets/banner.png" alt="n8n AI Invoice Generator banner" width="100%" />
</div>

<div align="center">
  <img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License" />
  <img src="https://img.shields.io/badge/n8n-Workflow-00A0D8.svg" alt="n8n" />
  <img src="https://img.shields.io/badge/SMTP-Enabled-2F80ED.svg" alt="SMTP" />
  <img src="https://img.shields.io/badge/Claude%20Code-Integrated-8B5CF6.svg" alt="Claude Code" />
  <img src="https://img.shields.io/badge/Docker-Ready-2496ED.svg" alt="Docker" />
</div>

<p align="center">
  <strong>Generate, validate, and deliver polished invoices automatically.</strong><br />
  Built with n8n, SMTP, and a production-minded workflow that feels at home in modern automation stacks.
</p>

## Overview

This repository contains an AI-assisted invoice automation workflow that turns structured invoice data into a professional HTML invoice, attaches it to an email, and sends it through SMTP. It is designed for local development with Docker and for production-style deployment workflows with validation checkpoints.

### What it does

- Generates a polished HTML invoice in real time
- Uses dynamic invoice metadata for every run
- Sends the invoice as an email attachment through SMTP
- Supports local execution through Docker and n8n
- Includes a clear pathway for staging and production deployment

## ✨ Features

- Professional invoice HTML generation
- Dynamic billing fields and line items
- SMTP delivery with binary attachment support
- Local-first development with Docker
- Production-friendly workflow structure
- Validation and deployment guidance
- Clear documentation and contributor flow

## 🧠 How It Works

```mermaid
flowchart LR
    A[Manual Trigger] --> B[Invoice Data]
    B --> C[Generate Invoice HTML]
    C --> D[Send Invoice Email]
    D --> E[Customer Inbox]
```

## 🏗️ Architecture

```mermaid
flowchart TD
    U[User or Scheduler] --> N[n8n Workflow]
    N --> D[Invoice Data Node]
    D --> H[HTML Generator]
    H --> A[Binary Attachment]
    A --> S[SMTP Delivery]
    S --> C[Customer Inbox]
```

## 📦 Repository Structure

```text
n8n-ai-invoice-generator/
├── README.md
├── LICENSE
├── .gitignore
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── CHANGELOG.md
├── SECURITY.md
├── package.json
├── workflow/
│   └── invoice-workflow.json
├── screenshots/
├── docs/
├── assets/
└── .github/
```

## 🚀 Quick Start

### 1. Clone the repository

```bash
git clone https://github.com/your-username/n8n-ai-invoice-generator.git
cd n8n-ai-invoice-generator
```

### 2. Start n8n with Docker

```bash
docker compose up -d
```

### 3. Import the workflow

- Open your n8n instance
- Import workflow/invoice-workflow.json
- Configure SMTP credentials in the email node
- Run the workflow manually

## 📸 Screenshots

<div align="center">
  <img src="screenshots/workflow.png" alt="Workflow overview" width="48%" />
  <img src="screenshots/invoice-preview.png" alt="Invoice preview" width="48%" />
</div>

## 🛠️ Installation

See docs/setup.md for the complete setup guide.

## 🔐 SMTP Configuration

Configure your SMTP connection with:

- Host
- Port
- Username
- Password or app password
- Encryption mode

For Gmail and Google Workspace users, use an App Password.

## 📘 Documentation

- [docs/setup.md](docs/setup.md)
- [docs/credentials.md](docs/credentials.md)
- [docs/architecture.md](docs/architecture.md)
- [docs/troubleshooting.md](docs/troubleshooting.md)
- [docs/workflow-explanation.md](docs/workflow-explanation.md)
- [docs/faq.md](docs/faq.md)
- [docs/deployment.md](docs/deployment.md)

## 🧪 Roadmap

- Add invoice template themes
- Add PDF export support
- Add webhook-driven invoice generation
- Add Stripe and payment reminder integration
- Add analytics and delivery tracking

## ⭐ Star This Repository

If this project helps your team automate invoicing, please consider starring it and sharing it with others.

## 🤝 Support

- Open an issue for bugs or questions
- Read the docs before filing a support request
- Review SECURITY.md for responsible disclosure

## License

This project is licensed under the MIT License. See LICENSE.

## Author

Built and maintained by the n8n AI Invoice Generator community.
