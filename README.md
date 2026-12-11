# Shop Enquiry Automation using n8n

## Overview

An independent workflow automation demonstration connecting Google Sheets, a REST API and Telegram notifications.

## Workflow Architecture

Google Sheets Trigger → HTTP Request → IF Condition → Telegram Notification

## Technologies Used

- n8n
- Google Sheets
- REST API
- HTTP Request
- JSON
- Telegram Bot API

## How It Works

1. Detects newly added enquiry rows in Google Sheets.
2. Sends enquiry details to a REST API using HTTP POST.
3. Checks the API response using an IF condition.
4. Sends a Telegram notification when the response is accepted.

## Execution Evidence

The workflow screenshot demonstrates two items reaching the accepted branch.

## Project Status

Independent demonstration project. Not a production customer deployment.

## Future Improvements

- Error handling
- Retry mechanism
- Duplicate enquiry prevention
- Execution logging
- Production endpoint configuration
