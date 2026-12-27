# Cedar Haven Hotel & Suites — AI Reception Assistant

An n8n automation prototype by **Solomon Builds AI**. It uses Telegram, Google Gemini and Google Sheets to handle guest messages and booking enquiries.

## Workflow export

`workflow/cedar-haven-hotel-reception-assistant.json` is the sanitised n8n workflow export. Import it into your own n8n instance, then reconnect your own Telegram and Google Sheets credentials and select your own spreadsheets.

## Before activating

1. Import the JSON file into n8n.
2. Reconnect the Telegram credential on the Telegram Trigger and Send a text message nodes.
3. Reconnect Google Sheets credentials on the Google Sheets nodes.
4. Replace `YOUR_HOTEL_KNOWLEDGE_BASE_SHEET_ID` with the ID of your hotel knowledge-base spreadsheet.
5. Replace `YOUR_GUEST_BOOKINGS_SHEET_ID` with the ID of your bookings spreadsheet.
6. Confirm the worksheet names and column headings match the workflow mappings.
7. Confirm the Google Gemini credential and model are available in your n8n version.
8. Test normal enquiries, incomplete booking details, a valid booking update and an invalid booking reference before activation.

## Important safeguards

- The assistant should answer only from verified hotel information and must not invent room availability or confirm a reservation.
- Booking enquiries should remain pending until hotel staff confirm availability.
- Test with sample data before connecting real guest information.
- Urgent and emergency issues require human response; an automated message is not a substitute for emergency services or hotel staff.
- This is a portfolio prototype, not a confirmed live deployment or endorsement by Cedar Haven Hotel & Suites.

## Demonstration

[Watch the Cedar Haven AI Reception Assistant demo](https://youtube.com/shorts/VTcKdXm61Sc)

## Technology

- n8n — workflow orchestration
- Telegram — guest messaging
- Google Gemini — AI response generation
- Google Sheets — hotel knowledge base and booking enquiry records

Built by **Solomon Builds AI**.
