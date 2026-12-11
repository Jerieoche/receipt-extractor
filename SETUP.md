# Receipt Extractor – Setup Guide

This guide explains how to import, configure and run the Receipt Extractor workflow in n8n.

## 1. Requirements

Before setting up the workflow, ensure you have:

- An n8n instance (cloud or self-hosted).
- A Telegram bot created through BotFather.
- An OpenAI API account with access to GPT-4.1.
- A Google account with access to Google Sheets and Google Drive.

## 2. Import the Workflow

1. Open your n8n instance.
2. Navigate to Workflows.
3. Select Import from File.
4. Upload `receipt-extractor-workflow.json`.
5. Open the imported workflow.

## 3. Configure Credentials

Connect the following services to their respective nodes:

### Telegram

- Create a bot using Telegram's BotFather.
- Obtain your bot token.
- Create Telegram API credentials in n8n.
- Assign the credentials to the Telegram Trigger and Telegram nodes.

### OpenAI

- Generate an API key from your OpenAI account.
- Create OpenAI API credentials in n8n.
- Assign the credentials to the Analyze Image node.

### Google Sheets

- Connect your Google account using Google Sheets OAuth2 credentials.
- Create or select the spreadsheet that will store transaction records.
- Configure the spreadsheet document and worksheet references.

### Google Drive

- Connect your Google account using Google Drive OAuth2 credentials.
- Select the folder where receipt images should be stored.
- Configure the destination folder in the Upload File node.

## 4. Configure Google Sheets

Create a spreadsheet with the following column headers:

| Column |
|---|
| Date |
| Vendor |
| Trx ID |
| Total |
| Category |
| Receipt Link |
| Logged At |

The workflow uses the `Trx ID` column to search for existing transaction references before adding new records.

## 5. Configure Google Drive

Create a folder for storing uploaded receipt images.

Select this folder in the Upload File node.

The workflow uses the uploaded image reference when creating the corresponding Google Sheets record.

## 6. Test the Workflow

1. Save your workflow.
2. Configure the Telegram Trigger.
3. Activate the workflow.
4. Open your Telegram bot.
5. Send a clear receipt image.
6. Check the execution in n8n.
7. Confirm that the extracted information appears in Google Sheets.
8. Confirm that the original receipt image is stored in Google Drive.
9. Check that Telegram sends a confirmation message.

## 7. Expected Result

When everything is configured correctly:

- Receipt images are received through Telegram.
- Transaction information is extracted using OpenAI.
- Existing transaction references are checked.
- New receipt images are stored in Google Drive.
- Transaction details are recorded in Google Sheets.
- Users receive processing notifications through Telegram.

## 8. Troubleshooting

**Telegram is not receiving messages**

Check the bot token, Telegram credentials and trigger configuration.

**OpenAI cannot analyze the image**

Check your API credentials, model access and image input configuration.

**Google Sheets is not recording transactions**

Verify the Google Sheets credentials, document ID, worksheet and column headers.

**Google Drive upload fails**

Check the Google Drive credentials and destination folder permissions.

**Duplicate detection is not working**

Verify that the `Trx ID` column exists and that the transaction reference is correctly extracted and mapped.

---

The workflow requires valid credentials and resource references before it can run successfully.
