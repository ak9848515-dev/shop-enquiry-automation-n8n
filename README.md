# Shop Enquiry Automation with n8n

An independent workflow automation project demonstrating how a new Google Sheets enquiry can be sent to a REST API and routed to a Telegram notification.

## Business Problem

Shop enquiries collected in spreadsheets can require manual checking, copying and forwarding. This workflow demonstrates how to automate part of that process.

## Workflow Architecture

**Google Sheets Trigger → HTTP Request → IF Condition → Telegram Notification**

![n8n workflow execution](screenshots/n8n_workproof.PNG)

## How It Works

1. **Google Sheets Trigger:** Checks for newly added rows. The demonstration configuration polls every minute.
2. **HTTP Request:** Sends enquiry information to a REST API using an HTTP POST request.
3. **IF Condition:** Checks whether the API response has `status = accepted`.
4. **Telegram Notification:** The accepted branch routes the enquiry to a Telegram message node.

## Technologies Used

- n8n workflow automation
- Google Sheets
- REST API and HTTP POST
- JSON data mapping
- Conditional routing with IF
- Telegram Bot API

## Project Evidence

The screenshot shows a workflow execution in which two items passed through the HTTP Request and IF nodes and reached the accepted branch.

This is execution evidence for the displayed workflow path. It is not a claim of a production customer deployment or measured business results.

## Repository Contents

- `screenshots/` — workflow execution screenshot
- `workflow/` — sanitised n8n workflow export

## Setup Notes

The exported workflow is a demonstration template. Before running it in your own n8n instance:

1. Import the JSON workflow.
2. Configure your own Google Sheets credentials and spreadsheet.
3. Configure your own REST API endpoint.
4. Configure your own Telegram credentials and chat ID.
5. Test with non-sensitive sample enquiry data.

Do not commit API keys, access tokens, credentials, customer information or private spreadsheet identifiers.

## Current Scope and Limitations

- Independent demonstration project; not a production customer deployment.
- The workflow export is inactive.
- The API endpoint in the public export is a placeholder.
- The false branch of the IF node does not yet have a dedicated failure-handling path.
- Production-grade retries, duplicate prevention, structured logging and failure alerts are future improvements.

## Planned Improvements

- Add an error-handling branch and failure notifications.
- Add retry logic for temporary API failures.
- Prevent duplicate enquiry submissions.
- Improve execution logging and monitoring.
- Test invalid input and rejected API responses.

## Author

**B. R. Ashok Kumar**

AI Automation | n8n | Python | REST API Integrations

- GitHub: https://github.com/ak9848515-dev
- LinkedIn: https://www.linkedin.com/in/ashok-kumar-76694a133
