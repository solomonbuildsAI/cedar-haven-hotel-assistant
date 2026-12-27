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

Technologies Used

* n8n: Workflow automation.
* Telegram: Guest communication interface.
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
    ├── 02-telegram-conversation.png
    ├── 03-google-sheets-record.png
    └── 04-ai-response-example.png

Installation and Setup

1. Download the workflow JSON file from the workflow folder.
2. Open your n8n instance.
3. Import the downloaded workflow.
4. Connect your own Telegram credentials.
5. Connect your Google Sheets credentials.
6. Configure your hotel knowledge-base spreadsheet.
7. Configure your guest enquiry spreadsheet.
8. Connect your Google Gemini credentials.
9. Test the workflow with sample guest enquiries before activation.

Important Safety and Reliability Measures

* The assistant should only provide information supported by the hotel’s verified knowledge base.
* It must not invent room availability or confirm reservations without staff approval.
* Booking enquiries remain pending until hotel staff verify availability.
* Invalid or incomplete booking information should be handled carefully.
* Urgent and emergency situations require human staff intervention.

Screenshots

Project screenshots are available in the screenshots folder.

They demonstrate the workflow structure, Telegram interaction, AI-generated responses, and Google Sheets records.

Project Demonstration

YouTube Demo:
https://youtube.com/shorts/VTcKdXm61Sc

Project Status

Portfolio project and working automation prototype. It demonstrates practical AI integration and hotel operations automation using n8n.

This project is not a confirmed live deployment or an official endorsement by Cedar Haven Hotel & Suites.

Author

Solomon Builds AI

AI Automation Developer | n8n | AI Agents | Workflow Automation

GitHub: https://github.com/solomonbuildsAI
