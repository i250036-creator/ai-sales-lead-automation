# Lead capture and qualification with n8n and HubSpot

A sales team needs a contact record, a reason to follow up and a record of what was sent. This example takes a form submission, asks GPT-4o to qualify the lead and passes the result to HubSpot, Gmail, Slack and Google Sheets.

[Open the n8n workflow](./project4_lead_automation.json) · [See the post-call workflow](https://github.com/i250036-creator/ai-voice-receptionist)

<img width="1894" height="892" alt="Lead capture, qualification and CRM workflow in the n8n editor" src="https://github.com/user-attachments/assets/fde093ed-7562-4f83-9c7b-e50cae1640b0" />

## What happens to one enquiry?

| Step | Behaviour |
| --- | --- |
| Capture | The `lead-capture` webhook accepts a POST with a name and email. The validation branch checks for non-empty values. |
| Qualify | GPT-4o proposes a Hot, Warm or Cold rating, a 1–10 score, a reason, a next action and an email opener. The formatter parses the model output and adds the original form fields. |
| Record | HubSpot attempts to **create** a contact. Decide how to handle existing addresses before enabling repeat submissions. |
| Notify | Gmail sends a welcome message and Slack alerts the sales team. |
| Log | Sheets appends a row to the `Leads` tab. The final node returns the qualification, score and recommended action. |

These integrations run in sequence. An earlier write can succeed even when a later step fails. A recommendation is a suggestion for the sales team. This export does not book a meeting or automatically enrol the contact in a campaign.

## Try it with test accounts

1. Download [project4_lead_automation.json](./project4_lead_automation.json) and import it into n8n. Keep it inactive during setup.
2. Configure OpenAI, HubSpot, Gmail, Slack and Google Sheets credentials inside n8n. Use a test CRM, an inbox you control and a private Slack channel.
3. Replace the sample email copy and signature, set your Slack channel and spreadsheet ID, and match the HubSpot properties and allowed lead statuses to your account.
4. Create a `Leads` tab with these columns in row one.

```text
Name,Email,Company,Budget,Qualification,Score,Reason,Action,Source,Date
```

5. Start listening on the test webhook. POST the following JSON to the test URL from the Webhook node. Replace the reserved example address with your own test inbox for a delivery check.

```json
{
  "name": "Alex Reed",
  "email": "alex@example.com",
  "company": "Example Studio",
  "budget": "$2500",
  "message": "Can you connect our enquiry form to HubSpot this month?",
  "source": "Website"
}
```

## Checks before handover

- **Missing email or name** — confirm the error branch returns HTTP 400 with `MISSING_FIELDS` and no CRM write.
- **Complete enquiry** — compare the contact, email recipient, Slack alert, sheet row and HTTP 200 response with the output of `Format Output`. The model score can vary.
- **Field mapping** — downstream nodes use the current item's fields. If a connector replaces them with its own response, map the required fields directly from `Format Output` before going live.
- **Retries** — repeat the same test address in a sandbox and check for duplicate contacts or messages. Add an explicit duplicate policy and recovery path before enabling retries.

This is a configurable portfolio workflow. Live delivery depends on your credentials, node versions and field mappings.

---

**[Abdullah Feroz](https://github.com/i250036-creator)** · [Portfolio](https://abdullah-feroz.netlify.app/) · [LinkedIn](https://www.linkedin.com/in/abdullah-feroz-465126379/) · [Upwork](https://www.upwork.com/freelancers/~010e9b5a2a2f1e47c8)
