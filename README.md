# Lead Routing MVP

An n8n workflow named **Lead Routing MVP** that receives `POST /webhook/lead-intake` requests.

## Flow

```text
Webhook
  -> Code in JavaScript (validation and normalization)
  -> If
     -> valid: Code in JavaScript1 (scoring and Hot/Warm/Cold classification)
       -> Switch (tier expressions)
          -> Hot -> Code in JavaScript2 -> Gmail Create a draft
          -> Warm -> Code in JavaScript3 (MVP stub)
          -> Cold -> Code in JavaScript4 (MVP stub)
     -> invalid: Edit Fields (MVP stub)
```

The Switch uses single-line tier expressions for `Hot`, `Warm`, and `Cold`. Warm and Cold have no external actions. The invalid-lead branch uses Edit Fields and has no external action. The Gmail draft uses `$json.lead.*` fields for the recipient, subject, and message.

## Import and Gmail setup

1. In n8n, choose **Import from File** and select `lead-routing-mvp.json`.
2. Open **Create a draft**, select or add a Gmail OAuth2 credential, complete Google's OAuth2 authorization, and save the workflow.
3. Activate or run the workflow in n8n as needed.

## PowerShell test

With n8n listening on port `5678`, start a test execution and run:

```powershell
Invoke-RestMethod -Uri "http://localhost:5678/webhook-test/lead-intake" -Method Post -ContentType "application/json" -Body '{"name":"Alex Morgan","email":"alex@example.com","company":"Example Co","budget_usd":8000,"message":"We need an AI chatbot implemented urgently this week"}'
```
