# Receipt Extractor – AI-Powered Receipt Processing System

An AI-powered receipt processing workflow built with n8n, Telegram, OpenAI GPT-4.1, Google Sheets, and Google Drive.

## Overview

Receipt Extractor automates the process of capturing and recording transaction details from receipt images. Users simply send a receipt photo to a Telegram bot, and the system uses AI to extract important information and log it into Google Sheets.

## Key Features

- **AI Receipt Extraction:** Uses OpenAI GPT-4.1 to identify transaction details from receipt images.
- **Transaction Data Extraction:** Extracts vendor, date, total amount, category, and transaction reference.
- **Automatic Record Keeping:** Saves extracted transaction details to Google Sheets.
- **Duplicate Detection:** Checks existing transaction references to prevent duplicate entries.
- **Receipt Storage:** Uploads receipt images to Google Drive.
- **Error Handling:** Notifies users when a receipt cannot be read clearly.
- **Telegram Notifications:** Sends confirmation messages when receipts are successfully processed.

## Tech Stack

- n8n
- Telegram Bot API
- OpenAI GPT-4.1
- Google Sheets
- Google Drive

## Workflow Process

1. User sends a receipt image through Telegram.
2. The Telegram bot receives the image.
3. n8n retrieves the image.
4. OpenAI analyzes the receipt and extracts transaction details.
5. The system checks the transaction reference against existing Google Sheets records.
6. If the transaction is new, the receipt image is uploaded to Google Drive.
7. Extracted information is saved to Google Sheets.
8. Telegram sends a confirmation to the user.

If the receipt is unreadable or already exists, the user receives an appropriate notification.

## Workflow Overview

![Receipt Extractor Workflow](receipt-extractor-workflow.png)

## Workflow File

The exported n8n workflow JSON is included in this repository.

## Setup

1. Import the workflow JSON into n8n.
2. Configure your Telegram Bot credentials.
3. Connect your OpenAI API credentials.
4. Connect your Google Sheets and Google Drive accounts.
5. Update the Google Sheets document and Drive folder references.
6. Activate the workflow.

## Note

This project is designed to simplify receipt processing and transaction record management through AI-powered automation.
