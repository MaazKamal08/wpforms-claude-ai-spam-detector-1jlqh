# wpforms-claude-ai-spam-detector-1jlqh

## Overview

This n8n workflow acts as an intelligent filter for WPForms submissions. It receives lead data via a webhook, extracts key information, and then sends it to Anthropic's Claude AI for classification (legitimate or spam) with a confidence score and reason. Based on Claude's analysis, legitimate leads trigger an email notification and a success response, while spam leads are logged to a Google Sheet and also receive a success response. The workflow includes robust error handling for the AI response parsing.

## Features

- Automated lead reception from WPForms.
- Intelligent lead classification (legitimate/spam) using Anthropic's Claude AI.
- Configurable legitimacy threshold (score >= 70).
- Dynamic extraction of form fields with fallbacks.
- HTML-formatted email notifications for legitimate leads.
- Logging of spam leads to a Google Sheet for review.
- Robust parsing of AI responses, including markdown stripping and regex fallback.
- Immediate webhook response for both legitimate and spam classifications.

## Services Used

- WPForms (via webhook)
- Anthropic (Claude AI)
- Gmail
- Google Sheets

## Trigger

A POST request to the n8n webhook endpoint `/wpforms-lead` from a WPForms submission.

## Prerequisites

- An active n8n instance.
- A WPForms installation on a WordPress site configured to send webhook POST requests.
- An Anthropic API key with access to Claude models.
- A Google account with access to Google Sheets.
- A Gmail account for sending notifications.

## Credentials

- Anthropic API Key (text credential for x-api-key header).
- Gmail OAuth2 (named CRED_GMAIL).
- Google Sheets OAuth2 (named CRED_GSHEETS).

## Configuration

1. **Setup Webhook**: In n8n, activate the "WPForms Webhook" node to get its URL. Configure your WPForms webhook settings to send POST requests to this URL for new submissions.
2. **Anthropic API Key**: Replace `YOUR_ANTHROPIC_API_KEY` in the "Claude AI — Lead Classifier" node's `x-api-key` header with your actual Anthropic API key.
3. **Gmail Credential**: Create or update the "Gmail" OAuth2 credential (`CRED_GMAIL`) in n8n.
4. **Notification Email**: In the "Email: Notify Legitimate Lead" node, replace `YOUR_EMAIL@example.com` with the email address where you want to receive legitimate lead notifications.
5. **Google Sheets Credential**: Create or update the "Google Sheets" OAuth2 credential (`CRED_GSHEETS`) in n8n.
6. **Google Sheet Setup**: Create a new Google Sheet for logging spam. Note its ID and configure a sheet named "Spam Log" with columns: "Timestamp", "Name", "Email", "Company", "Message", "AI Score", "AI Result", "Reason". Update `YOUR_GOOGLE_SHEET_ID` in the "Log Spam to Sheet" node with your sheet's ID.
7. **AI Model (Optional)**: If desired, update the `model` parameter in the "Claude AI — Lead Classifier" node's JSON body to use a different Claude model.
8. **Legitimacy Threshold (Optional)**: Adjust the `score >= 70` condition in the "Parse Claude Response" node's `isLegitimate` calculation if a different confidence threshold is preferred.

## Usage

1. Ensure all prerequisites are met and configuration steps are completed.
2. Activate the n8n workflow.
3. Submit a form on your WordPress site that is configured to send webhooks to this workflow.
4. **For legitimate leads**: You will receive an email notification from the "Email: Notify Legitimate Lead" node. The original webhook caller will receive a `200` response with `{"status": "received", "classified": "legitimate"}`.
5. **For spam leads**: The lead details will be appended to your designated Google Sheet via the "Log Spam to Sheet" node. The original webhook caller will receive a `200` response with `{"status": "received", "classified": "spam"}`.
6. Monitor the "Spam Log" Google Sheet for any misclassified legitimate leads or for reviewing spam patterns.

## Troubleshooting

- **Webhook Not Triggering**: Ensure the webhook URL in WPForms is correct and the n8n workflow is active. Check WPForms logs for errors.
- **Missing Form Fields**: If the "Extract Form Fields" node fails or returns "Unknown"/"Not provided", check the structure of the incoming webhook body from WPForms and adjust the JSTL expressions in the node accordingly.
- **Claude API Errors**: If the "Claude AI — Lead Classifier" node fails, check your Anthropic API key, ensure it has sufficient credits, and verify network connectivity. The `onError: continueErrorOutput` ensures the workflow still processes, but the "Parse Claude Response" node will mark it as `_aiError: true`.
- **Claude Response Parsing Issues**: If the AI classification seems off or fields are empty, inspect the raw output from the "Claude AI — Lead Classifier" node. The "Parse Claude Response" node attempts to handle various formats, but complex or unexpected AI responses might require adjusting its JavaScript.
- **Email Not Sending**: Check your Gmail credential (`CRED_GMAIL`) in n8n, ensure it has the necessary permissions, and verify the recipient email address.
- **Google Sheet Not Updating**: Check your Google Sheets credential (`CRED_GSHEETS`), ensure the sheet ID and name are correct, and that the service account (if used) or authenticated user has write access to the sheet.

## Security Notes

- **API Key Exposure**: The Anthropic API key is directly in the workflow JSON. For production, consider using n8n environment variables or secrets management to avoid hardcoding sensitive information.
- **Webhook Security**: WPForms webhooks might not inherently be secured. Consider adding IP whitelisting or custom headers/secrets in WPForms and validating them in the n8n webhook node for enhanced security.
- **Data Handling**: Be mindful of PII (Personally Identifiable Information) sent to third-party services like Anthropic. Ensure compliance with data privacy regulations (e.g., GDPR, CCPA).
- **Credential Management**: Ensure n8n credentials are securely stored and rotated regularly.
- **Input Validation**: While the workflow extracts fields, it doesn't perform deep validation on the *content* of the fields before sending to AI, which could potentially lead to unexpected AI behavior or costs with extremely large inputs.
