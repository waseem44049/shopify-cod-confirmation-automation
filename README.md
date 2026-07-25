# Shopify COD Confirmation Automation

An automated n8n workflow that confirms Shopify Cash on Delivery (COD) orders using WhatsApp Cloud API. The workflow validates customer phone numbers, waits for customer confirmation, updates Shopify order status, and stores confirmed/cancelled orders in Google Sheets.

## Features

- Shopify Order Trigger
- Detects Cash on Delivery (COD) orders
- Phone number validation
- Fake order detection
- WhatsApp confirmation message
- Waits for customer reply (YES / NO)
- Automatically tags orders in Shopify
- Saves order status to Google Sheets
- Sends confirmation or cancellation message
- Reminder message for unanswered orders

## Workflow

1. Shopify Order Created
2. Check COD Payment
3. Validate Phone Number
4. Send WhatsApp Confirmation
5. Wait for Customer Reply
6. Confirm or Cancel Order
7. Update Shopify Order Tag
8. Save Result to Google Sheets
9. Send Final WhatsApp Message

## Technologies

- n8n
- Shopify API
- WhatsApp Cloud API
- Google Sheets API
- JavaScript

## Requirements

- n8n
- Shopify Store
- Shopify API Credentials
- Meta WhatsApp Cloud API
- Google Sheets API Credentials

## Import

1. Download the JSON workflow.
2. Open n8n.
3. Import the workflow.
4. Configure your credentials.
5. Activate the workflow.

## Author

Muhammad Waseem

Computer Systems Engineer  
AI Automation | Machine Learning | Python Developer
