# Shopify COD Confirmation Automation

A simple **n8n workflow** that automates **Cash on Delivery (COD)** order confirmation for Shopify stores using **Shopify**, **WhatsApp Cloud API**, and **Google Sheets**.

## Features

- Shopify Order Trigger
- COD Order Detection
- Phone Number Validation
- WhatsApp Confirmation Message
- Customer Reply (YES / NO)
- Automatic Order Confirmation or Cancellation
- Update Shopify Order Tags
- Save Order Status to Google Sheets
- Send Final Customer Notification

## Workflow

```
Shopify Order
      │
      ▼
Check COD
      │
      ▼
Validate Phone
      │
      ▼
Send WhatsApp Message
      │
      ▼
Wait for Reply
      │
 ┌────┴────┐
 │         │
YES        NO
 │         │
 ▼         ▼
Confirm   Cancel
 │         │
 └────┬────┘
      ▼
Update Shopify
      │
      ▼
Save to Google Sheets
```

## Shopify Setup

1. Create a **Custom App** in Shopify.
2. Enable **Admin API** permissions.
3. Install the app.
4. Copy the **Admin API Access Token**.
5. Configure Shopify OAuth2 credentials in n8n.
6. Set the webhook event to **orders/create**.

## WhatsApp Setup

- Create a Meta Developer App.
- Get your **Phone Number ID**.
- Get your **Access Token**.
- Configure the webhook for incoming replies.

## Google Sheets Setup

Create a sheet with these columns:

- Date
- Customer Name
- Phone
- Product
- Order Number
- Total
- Status

## Technologies

- n8n
- Shopify Admin API
- WhatsApp Cloud API
- Google Sheets API
- JavaScript

## Installation

- Clone or download this repository.
- Import the JSON workflow into n8n.
- Configure Shopify, WhatsApp, and Google Sheets credentials.
- Replace all placeholder API credentials.
- Activate the workflow.
- Start receiving automated COD confirmations.

## Author

**Muhammad Waseem**

Computer Systems Engineer  
AI Automation | Machine Learning | Python | Shopify Automation | n8n
