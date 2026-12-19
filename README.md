# AI-Powered Email-to-Incident Automation

An AI-powered ITSM automation project that analyzes incoming employee emails and automatically creates ServiceNow Incident records using n8n, NVIDIA Nemotron and Flow Designer.

## Project Overview

Employees often report IT issues through emails, but manually converting those emails into ServiceNow Incidents takes time.

This project automates that process using an LLM to understand email content, extract incident details and generate structured JSON for ServiceNow.

## Technology Stack

- **n8n:** Workflow automation
- **NVIDIA Nemotron:** AI-based email analysis
- **OpenRouter:** LLM integration
- **ServiceNow:** ITSM platform
- **Flow Designer:** Incident creation
- **REST API:** Integration between n8n and ServiceNow

## Architecture

Gmail Trigger → Basic LLM Chain → Structured Output Parser → HTTP Request → ServiceNow REST API Trigger → Flow Designer → Incident Creation

## Workflow

1. Receive incoming emails through Gmail Trigger.
2. Analyze email content using NVIDIA Nemotron.
3. Identify whether the email describes an IT incident.
4. Extract relevant incident information.
5. Generate structured JSON output.
6. Send the JSON payload to ServiceNow through REST API.
7. Create an Incident record using Flow Designer.

## Incident Information Extracted

- Short Description
- Description
- Impact
- Urgency

Caller identification and additional incident enrichment can be implemented in future versions.

## Key Features

- AI-powered email understanding.
- Classification of IT-related and non-IT emails.
- Structured JSON generation.
- Automated ServiceNow Incident creation.
- REST API integration.
- Support for informal and semi-formal issue descriptions.

## Project Status

**Version 1 – Working Prototype**

Successfully tested email-to-ServiceNow Incident creation using n8n and ServiceNow Flow Designer.

## Future Enhancements

- Human-in-the-loop caller identification.
- Improved impact and urgency assessment.
- Duplicate Incident detection.
- Production mailbox integration.
- Advanced AI-based incident classification.

## Disclaimer

This project was developed using a personal ServiceNow Developer Instance for learning and portfolio demonstration purposes.
