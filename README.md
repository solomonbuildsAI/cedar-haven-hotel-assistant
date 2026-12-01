Smart Hotel Operations 2.0

AI-Powered Hotel Operations Management System

Smart Hotel Operations 2.0 is an AI-powered hotel operations automation project built with n8n. It demonstrates how hotels can streamline guest requests, automate issue classification, coordinate staff responses, manage operational records and receive real-time notifications.

The demonstration hotel is Cedar Haven Hotel & Suites, Awka, Anambra State, Nigeria.

Project Objectives

* Automate the collection of guest requests.
* Use AI to classify requests and assess urgency.
* Direct requests to the appropriate hotel department.
* Notify relevant staff through Telegram.
* Maintain organised operational records in Google Sheets.
* Highlight urgent incidents requiring immediate attention.

Technology Stack

* n8n: Workflow automation and orchestration.
* Google Gemini: AI-powered request analysis and classification.
* Google Sheets: Guest request records and staff information.
* Telegram Bot API: Staff and management notifications.
* Docker: Local self-hosted n8n environment.

How the System Works

1. Guest Request Submission: A guest submits a request through the hotel request form.
2. AI Analysis: Gemini analyses the request, identifies its category, assesses urgency and recommends an appropriate action.
3. Request Processing: A JavaScript Code node structures the AI response.
4. Department Routing: An n8n Switch node directs the request according to its classification.
5. Staff Lookup: Google Sheets provides the relevant staff information.
6. Staff Notification: Telegram sends an alert containing the request details and recommended action.
7. Operations Notification: A general Telegram notification provides management with a record of the new request.
8. Record Keeping: Guest requests are stored in Google Sheets with an Open status.

Request Categories

* Booking Enquiry
* General Request
* Maintenance Issue
* Urgent Incident

Urgency Levels

* Low
* Normal
* High
* Critical

Key Features

* Automated guest request collection.
* AI-powered request classification.
* Urgency assessment and recommended actions.
* Department-based request routing.
* Staff-specific Telegram notifications.
* General hotel operations notifications.
* Centralised guest request records.
* Staff directory with department and shift information.

Project Status

Core workflow: Built and published.

The main automation components have been configured, and the Telegram notification system has successfully processed demonstration requests.

Remaining Deployment Requirements

* Collect Telegram chat IDs from actual hotel staff.
* Complete staff notification configuration for the hotel’s full team.
* Verify all department routing and urgent incident scenarios.
* Replace demonstration information with the hotel’s actual operational details.
* Establish appropriate staff procedures for handling and closing requests.

Important Operational Note

This project is a working demonstration and should not be treated as a fully deployed hotel management platform yet.

AI recommendations do not replace human judgement, especially in emergencies. Hotel staff must respond directly to safety, security and maintenance incidents.

Project Purpose

Smart Hotel Operations 2.0 demonstrates how practical AI automation can improve hotel operations by connecting guest communication, intelligent request processing, staff coordination, notifications and record management in one workflow.

Built as a practical AI automation portfolio project.