Cedar Haven Hotel & Suites — AI Reception Assistant

An AI-powered hotel reception assistant built with n8n, Telegram, Google Gemini, and Google Sheets by Solomon Builds AI.

This project demonstrates how AI automation can help hotels handle guest enquiries, respond to questions, collect booking enquiries, and organise guest information.

Project Overview

The Cedar Haven AI Reception Assistant automates communication between hotel guests and the reception team through Telegram.

It uses Google Gemini to understand guest messages and generate responses based on verified hotel information stored in Google Sheets.

Key Features

* Automated guest communication through Telegram.
* AI-powered responses using Google Gemini.
* Hotel information retrieval from Google Sheets.
* Booking enquiry collection and record keeping.
* Booking reference handling and enquiry follow-up.
* Clear handling of incomplete or invalid booking information.
* Human staff confirmation before reservations are considered confirmed.
* Separate error-monitoring workflow with Telegram notifications.

Technologies Used

* n8n: Workflow automation and orchestration.
* Telegram: Guest communication and error notifications.
* Google Gemini: AI response generation.
* Google Sheets: Hotel knowledge base and guest enquiry records.

Repository Structure

cedar-haven-hotel-assistant/
│
├── README.md
│
├── workflow/
│   └── cedar-haven-hotel-reception-assistant.json
│
└── screenshots/
    ├── 01-workflow-overview.png
    ├── 02-telegram-trigger.png
    ├── 03-guest-message-processing.png
    ├── 04-gemini-ai-response.png
    ├── 05-hotel-knowledge-base.png
    ├── 06-telegram-conversation.png
    ├── 07-booking-enquiry-record.png
    ├── 08-workflow-successful-execution.png
    └── 09-error-monitoring.png

Error Monitoring and Notifications

Cedar Haven includes a separate n8n error-monitoring workflow designed to detect automation failures and notify the administrator through Telegram.

The error-monitoring workflow contains:

* Error Trigger: Detects errors from configured n8n workflows.
* Telegram Notification: Sends a text notification when an error is detected.

This provides an additional monitoring layer, helping the administrator identify workflow failures and take corrective action.

The error-monitoring workflow must be configured as the appropriate Error Workflow in n8n for the workflows it is intended to monitor. Telegram credentials and notification settings must also be connected and tested.

Installation and Setup

Main Reception Assistant

1. Download the workflow JSON file from the workflow folder.
2. Open your n8n instance.
3. Import the downloaded workflow.
4. Connect your own Telegram credentials.
5. Connect your Google Sheets credentials.
6. Configure your hotel knowledge-base spreadsheet.
7. Configure your guest enquiry spreadsheet.
8. Connect your Google Gemini credentials.
9. Confirm spreadsheet IDs, worksheet names, and column mappings.
10. Test the workflow with sample guest enquiries before activation.

Error Monitoring Workflow

1. Import or recreate the separate Cedar Haven Error Monitoring workflow.
2. Connect your Telegram credentials.
3. Configure the Error Trigger workflow in n8n.
4. Assign it to the workflows it should monitor.
5. Test error detection and confirm that Telegram notifications are received.

Important Safety and Reliability Measures

* The assistant should only provide information supported by the hotel’s verified knowledge base.
* It must not invent room availability or confirm reservations without staff approval.
* Booking enquiries remain pending until hotel staff verify availability.
* Invalid or incomplete booking information should be handled carefully.
* Urgent and emergency situations require human staff intervention.
* Error notifications help administrators identify automation failures but do not replace human monitoring.
* Credentials, API keys, and private tokens must never be committed to the repository.

Screenshots

Project screenshots are available in the screenshots folder.

They demonstrate:

1. Overall n8n workflow structure.
2. Telegram trigger execution.
3. Guest message processing.
4. Gemini AI response generation.
5. Hotel knowledge-base records.
6. Telegram guest conversation.
7. Booking enquiry records.
8. Successful workflow execution.
9. Separate error-monitoring workflow.

Project Demonstration

Watch the Cedar Haven AI Reception Assistant Demo

Project Status

Portfolio project and working automation prototype. It demonstrates practical AI integration, guest communication automation, booking enquiry management, and error-monitoring concepts using n8n.

This project is not a confirmed live deployment or an official endorsement by Cedar Haven Hotel & Suites.

Author

Solomon Builds AI

AI Automation Developer | n8n | AI Agents | Workflow Automation

GitHub: https://github.com/solomonbuildsAI
