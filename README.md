# Automated Odoo Sales Quotation Generator (n8n + Gemini AI)

An end-to-end AI-powered workflow automation built with **n8n**, **Google Gemini AI**, and **Odoo ERP** that converts incoming Request for Quotation (RFQ) emails into structured Odoo Contacts and Sales Quotations automatically.

## Architecture & Workflow
`Gmail (IMAP Trigger)` ➔ `Gemini AI (JSON Extraction)` ➔ `If Filter (RFQ Check)` ➔ `Odoo Contact Creation (res.partner)` ➔ `Data Mapping (Edit Fields)` ➔ `Odoo Sales Quotation (sale.order)`

![n8n Odoo RFQ Workflow](workflow-architecture.png)

## Automated Odoo Quotation Output
![Odoo Sales Quotation Output](odoo-quotation-output.png)

## Key Features
- **Automated Email Monitoring:** Listens for incoming unread RFQ emails via IMAP.
- **AI-Powered Data Extraction:** Uses Google Gemini AI to parse unstructured project emails into clean JSON containing `customer_name`, `project_name`, and line-item `items` (product name, technical specs, and quantities).
- **Dynamic CRM Contact Creation:** Automatically creates customer records (`res.partner`) in Odoo and links the generated `partner_id`.
- **Structured Quotation Line Mapping:** Maps extracted items, technical specifications, and exact quantities directly into Odoo `sale.order` `order_line` tuples.

## Tech Stack
- **Workflow Orchestration:** n8n
- **AI / LLM Parsing:** Google Gemini API
- **ERP Integration:** Odoo 18/19 (JSON-RPC / API Key)
- **Email Protocol:** Gmail IMAP