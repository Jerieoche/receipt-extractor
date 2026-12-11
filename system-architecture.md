# Receipt Extractor – System Architecture

## 1. Introduction

Receipt Extractor is an AI-powered receipt processing and record management system built with n8n.

The system allows users to submit receipt images through a Telegram bot. It retrieves the images, analyzes their contents using OpenAI GPT-4.1, extracts relevant transaction information, checks for existing records, and stores successfully processed receipts in Google Drive while recording their details in Google Sheets.

The goal is to reduce manual receipt entry and make transaction record keeping faster and more organized.

## 2. System Architecture Overview

The system consists of five main components:

- **Telegram:** Acts as the user-facing interface for submitting receipt images and receiving processing updates.
- **n8n:** Orchestrates the entire automation workflow, manages data movement, and controls processing decisions.
- **OpenAI GPT-4.1:** Analyzes receipt images and extracts structured transaction information.
- **Google Sheets:** Serves as the transaction database for storing extracted receipt information and checking existing transaction references.
- **Google Drive:** Stores the original receipt images for future reference.

## 3. Architecture Flow

The processing sequence is:

1. Receipt submission through Telegram.
2. Image retrieval from Telegram.
3. AI-powered receipt analysis.
4. Extraction and parsing of transaction information.
5. Confidence validation.
6. Duplicate transaction lookup.
7. Receipt image upload to Google Drive.
8. Transaction record creation in Google Sheets.
9. Telegram confirmation to the user.

## 4. Workflow Components

### 4.1 Telegram Trigger

The workflow begins when a user sends a receipt image to the Telegram bot.

The Telegram Trigger listens for incoming messages and retrieves the photo information required for subsequent processing.

### 4.2 Get a File

The Telegram node retrieves the actual image file using the file ID from the incoming message.

This makes the image available for AI analysis.

### 4.3 Analyze Image

The OpenAI node uses GPT-4.1 to examine the receipt image and extract structured information.

The AI is instructed to identify:

- Vendor
- Transaction date
- Total amount
- Currency
- Expense category
- Transaction reference
- Extraction confidence

The extraction instructions also account for Nigerian receipt formats, including date interpretation and naira currency values.

### 4.4 Confidence Validation

An IF node evaluates the AI response.

When the extraction confidence is low, the workflow sends a Telegram message asking the user to submit a clearer receipt image.

When the confidence is not low, processing continues.

### 4.5 Data Parsing

A JavaScript Code node cleans the AI-generated JSON response and converts it into structured data that subsequent nodes can use.

### 4.6 Duplicate Transaction Check

The workflow searches Google Sheets using the extracted transaction reference.

An IF node then determines whether an existing transaction record has been returned.

The workflow has two possible paths:

- Existing transaction: The user receives a duplicate receipt notification.
- New transaction: The workflow continues to receipt storage and record creation.

### 4.7 Receipt Image Preparation

A JavaScript Code node prepares the extracted transaction data alongside the original binary receipt image.

This allows the image to be uploaded to Google Drive.

### 4.8 Google Drive Upload

The Google Drive node uploads the original receipt image to a designated folder.

The uploaded image's thumbnail link is subsequently used as the receipt reference in Google Sheets.

### 4.9 Google Sheets Record Creation

After the image is uploaded, the workflow appends a new transaction record to Google Sheets.

The columns populated include:

| Field | Description |
|---|---|
| Date | Transaction date |
| Vendor | Business or recipient name |
| Trx ID | Transaction reference |
| Category | Expense category |
| Total | Transaction amount |
| Receipt Link | Google Drive image reference |
| Logged At | Date and time the record was created |

### 4.10 Telegram Confirmation

Once the transaction record is created, Telegram sends a confirmation message to the user.

The message includes the vendor, date, total, category and transaction reference.

## 5. Error Handling

The workflow includes two main error-handling paths:

**Unreadable Receipts**

When the AI returns low confidence, the user receives instructions to retake the receipt photo with better lighting and clearer visibility.

**AI Processing Errors**

If the image analysis node encounters an execution error, the workflow sends an error notification asking the user to retry or submit the receipt as a document.

## 6. Data Flow

The system follows this data flow:

**Input:** Receipt image submitted through Telegram.

**Processing:** Image retrieval, AI extraction, JSON parsing, confidence validation and duplicate lookup.

**Storage:** Original image in Google Drive and extracted transaction information in Google Sheets.

**Output:** Processing status and transaction confirmation delivered through Telegram.

## 7. Technology Stack

| Technology | Responsibility |
|---|---|
| n8n | Workflow orchestration |
| Telegram Bot API | User interaction |
| OpenAI GPT-4.1 | Receipt image analysis |
| Google Sheets | Transaction records |
| Google Drive | Receipt image storage |
| JavaScript | Data parsing and preparation |

## 8. Future Improvements

Potential improvements include:

- Support for PDF receipts and document uploads.
- More robust duplicate detection and validation.
- Improved handling of missing or partially extracted information.
- Better transaction categorization.
- A financial dashboard for monitoring recorded expenses.
- Support for multiple users and separate transaction records.

## 9. Conclusion

Receipt Extractor demonstrates how AI-powered image processing and workflow automation can simplify repetitive financial record management.

By connecting Telegram, OpenAI, Google Sheets and Google Drive through n8n, the system reduces manual data entry while keeping receipt images and extracted transaction information organized.
