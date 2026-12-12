# Hi, I'm Inna 👋

[🌐 Portfolio Website](https://inna-siliaieva.github.io/business-operations-automation/) | [LinkedIn](https://www.linkedin.com/in/inna-siliaieva/) | [✉️ Email](mailto:inna.digital.services@gmail.com)

## Automation & Data Specialist

I build practical automation solutions for business processes, data workflows, API integrations, reporting, and AI-powered tasks.

My focus is on creating clear, reliable, and reusable workflows that reduce manual work and improve everyday business operations.

### Core Skills

- n8n workflow automation
- REST API integrations
- Webhooks and API endpoints
- AI Agents and LLM-powered workflows
- Tool-based AI Agents
- Structured AI outputs
- Data transformation and validation
- Conditional routing and business logic
- Pagination and batch processing
- Retry logic and error handling
- Reusable sub-workflows
- n8n Data Tables
- Excel and Google Sheets automation
- Python
- SQL
- Automated reporting
- Business process automation

---

## n8n Automation

Completed the **n8n Foundations learning path** and built practical workflows covering both traditional business automation and AI-powered processes.

### n8n Experience

- REST API integrations
- Webhook-driven workflows
- Multiple API data sources
- Data merging and transformation
- Data validation
- Pagination
- Batch processing
- Conditional routing
- Error handling and retry logic
- Data Tables
- Sub-workflows
- Structured JSON processing
- AI-powered classification
- AI Agents
- Tool selection by AI Agents
- Conversation memory
- LLM integrations
- Prompt engineering
- Automated reporting

---

# Featured Projects

### 1. Invoice Approval & Payment Tracking Automation
End-to-end n8n solution for invoice validation, duplicate detection, approval routing, Google Sheets tracking, and automated Telegram payment reminders.

- Invoice intake and validation
- Duplicate invoice detection
- Auto-approval and manual approval/rejection
- Payment due monitoring
- Due Soon, Due Today, and Overdue Telegram alerts

[View Project](https://github.com/inna-siliaieva/invoice-approval-payment-tracking-automation)

---

### 2.  AI Business Document Management

Automated n8n workflow for intelligent business document processing.

- Receives PDF documents from Gmail
- Extracts document text
- Classifies documents with Google Gemini
- Extracts structured metadata
- Generates standardized file names
- Routes files to the correct Google Drive folders
- Registers documents in Google Sheets
- Sends unclassified documents to `Needs Review`

[View Project](https://github.com/inna-siliaieva/business-document-management-automation)

---

### 3. Construction Cost & Budget Control System

Automated n8n workflow for construction budget monitoring, cost analysis, risk classification, and management reporting.

- Retrieves project budgets and cost transactions from Google Sheets
- Aggregates actual and committed costs by project and category
- Calculates forecast cost, variance, and budget usage
- Classifies budget status as `NORMAL`, `WARNING`, `CRITICAL`, or `OVERRUN`
- Updates budget control records without creating duplicates
- Sends severity-based Telegram alerts
- Generates a consolidated daily management summary

[View Project](https://github.com/inna-siliaieva/construction-cost-budget-control)

---

### 4. Lead Intake & CRM Automation

Automated lead intake and CRM workflow built with **n8n and HubSpot**.

- Checks whether a contact already exists in HubSpot
- Creates or updates the contact automatically
- Prevents duplicate CRM records
- Creates a new deal from submitted lead data
- Dynamically maps service interest and estimated budget
- Automatically associates the deal with the correct contact

**Tech:** n8n, HubSpot CRM, Forms, Conditional Logic, Dynamic Expressions

🔗 [View Project](https://github.com/inna-siliaieva/lead-intake-crm-automation)

---

### 5. n8n Sales Data Pipeline

End-to-end sales data processing and reporting workflow built with n8n.

The workflow:

- retrieves sales data via API
- transforms and validates records
- calculates order totals
- filters delivered orders
- creates regional summaries
- generates a CSV report
- sends processed data through API endpoints


➡️ [View the project](https://github.com/inna-siliaieva/n8n-sales-data-pipeline)

---

### 6. n8n Automated Reporting Workflow

Automated data processing and reporting workflow built with n8n.

The workflow:

- retrieves order and customer data
- merges multiple data sources
- calculates order totals
- sorts and filters records
- creates regional summaries
- generates CSV reports
- prepares automated reporting messages
- sends reports to external services
- uploads generated files through API endpoints

➡️ [View the project](https://github.com/inna-siliaieva/n8n-automated-reporting-workflow)

---

### 7. n8n API Integration Pipeline

API integration workflow designed to combine data from multiple sources and process it through business rules.

The workflow:

- retrieves paginated order data from an API
- retrieves customer data from a second API
- merges orders with customer information
- aggregates enriched order data
- filters records based on order status
- routes enterprise customers through priority processing
- routes other customers by region
- processes priority orders in controlled batches
- uses automatic retry logic for temporary API failures
- continues through a fallback branch if an external API fails
- completes the pipeline with a confirmation request

**Key concepts:** REST APIs, pagination, data merging, conditional routing, batch processing, retry logic, and error handling.


➡️ [View the project](https://github.com/inna-siliaieva/n8n-api-integration-pipeline)

---

### 8. Webhook-Driven Order Processing System

Modular n8n workflow for secure order intake, validation, storage, duplicate prevention, and reusable order processing.

The workflow:

- receives orders through a webhook
- validates required order fields
- prevents duplicate records
- stores orders in an n8n Data Table
- processes orders through a reusable sub-workflow
- calls an external API for order processing
- updates order status and processing timestamps
- returns structured success or validation responses

**Key concepts:** n8n, webhooks, sub-workflows, Data Tables, API integration, validation, duplicate prevention, workflow orchestration.

➡️ [View the project](https://github.com/inna-siliaieva/n8n-webhook-order-processing)

---

### 9. Construction Daily Report Automation
Automates daily construction site reporting with n8n, Google Sheets, and Telegram.

- Collects structured site reports through an n8n form
- Stores reports automatically in Google Sheets
- Detects delays, problems, and safety incidents
- Sends standard confirmations or issue alerts via Telegram

[View project](https://github.com/inna-siliaieva/n8n-construction-daily-report-automation)

---

### 10. AI-Powered Customer Feedback Pipeline

AI-powered n8n workflow for customer feedback classification and personalized response generation.

The workflow:

- retrieves customer feedback from an API
- classifies feedback by sentiment, topic, urgency, and key issue
- converts AI output into structured JSON
- uses a Structured Output Parser for reliable results
- applies retry logic for AI processing
- uses different AI models for classification and response generation
- generates a context-aware customer reply
- sends the processed result to an external API endpoint

**Key concepts:** n8n, AI workflow automation, LLM chains, structured outputs, prompt engineering, API integration, JSON parsing, retry logic.

➡️ [View the project](https://github.com/inna-siliaieva/AI-Customer-Feedback-Pipeline)

---

### 11. AI Customer Service Agent with Tools

AI-powered n8n customer service agent that dynamically selects the appropriate tool based on the user's request.

The workflow:

- receives customer requests through an n8n chat interface
- uses an AI Agent to analyze user intent
- dynamically selects between multiple HTTP tools
- retrieves order status information
- retrieves customer account and subscription details
- retrieves product features and pricing
- extracts request parameters directly from natural-language input
- uses Simple Memory to preserve conversation context
- avoids repeated requests for information already provided by the user
- integrates Groq as the AI model

Key concepts: n8n, AI Agents, tool selection, HTTP Request Tools, REST API integration, dynamic parameters, conversation memory, prompt engineering, Groq.

➡️ [View the project](https://github.com/inna-siliaieva/AI-Customer-Service-Agent-n8n)

---

### 12. AI Document & Invoice Processing Automation

AI-powered n8n workflow for automated PDF invoice processing using Google Gemini.

The workflow:

- receives PDF invoices through an n8n form
- extracts invoice text and structured data using Google Gemini
- validates required fields and invoice amounts
- checks invoice numbers to prevent duplicate processing
- stores validated invoices automatically in an n8n Data Table
- returns separate statuses for saved, duplicate, and invalid invoices

Key concepts: n8n, Google Gemini, AI document processing, PDF extraction, structured output, data validation, duplicate detection, business automation.

🔗 [View the project](https://github.com/inna-siliaieva/n8n-ai-invoice-processing-automation)

---

### 13. AI Executive & Task Management Agent

AI-powered business assistant built with n8n and Groq API for employee lookup, task monitoring, and task status management through natural-language interaction.

**The system:**
- retrieves employee information by ID or name
- searches and filters company tasks by employee, status, priority, and due date
- identifies overdue tasks based on specified deadlines
- updates task statuses, including reopening completed tasks
- handles nonexistent task IDs with clear error responses
- supports multilingual business requests
- integrates an AI agent with three dedicated n8n workflows and structured Data Tables

**Key concepts:** n8n, AI Agents, Groq API, GPT OSS 20B, workflow orchestration, task management, employee lookup, data filtering, error handling, business process automation.

🔗 [View the project](https://github.com/inna-siliaieva/ai-executive-task-management-agent)

---

### 14. Excel Sales Data Analysis & Reporting

Excel portfolio project focused on practical data processing, analysis, reporting, and visualization.

The project includes:

- cleaning and organizing sales data
- working with Excel Tables
- using `IF` and `SUMIF` formulas
- calculating sales commissions
- regional sales analysis
- monthly performance analysis
- payment-method analysis
- conditional formatting
- summary reporting
- charts and data visualization

**Key skills:** Excel, data cleaning, formulas, reporting, sales analysis, data visualization.


➡️ [View the project](https://github.com/inna-siliaieva/excel-sales-data-analysis)

---

## Automation Areas

I focus on practical business automation solutions that reduce manual work, improve process reliability, and simplify everyday operations.

- Office Process Automation
- Document Workflows
- Reporting Automation
- API Integrations
- Business Notifications
- Approval Workflows
- Data Processing
- AI-Assisted Business Processes

---

# Tools & Technologies

`n8n` `Excel` `Google Sheets` `Python` `SQL` `REST APIs` `Webhooks` `JSON` `CSV` `AI Agents` `LLMs` `Data Automation` `Business Process Automation`

---

# What I Build

I am particularly interested in practical automation for small and medium-sized businesses, including:

- office process automation
- document processing
- automated reporting
- data collection and transformation
- Excel and Google Sheets workflows
- API integrations
- customer service automation
- AI-assisted business processes
- internal business tools

---

# Contact

- 🌐 [Business Website](https://inna-siliaieva.github.io/business-operations-automation/)
- 💼 [LinkedIn](https://www.linkedin.com/in/inna-siliaieva)
- 💻 [GitHub](https://github.com/inna-siliaieva)
- ✉️ Email: inna.digital.services@gmail.com

