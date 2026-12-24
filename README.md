# Lead Routing MVP

Webhook-based lead intake and routing MVP built with n8n.
Validates leads and routes valid submissions into Hot, Warm, or Cold tiers.

The exported workflow is currently named `My workflow` in n8n; rename it to
`Lead Routing MVP` after import if you want the workflow name to match this project.

## Architecture / Flow

```text
Webhook (POST /lead-intake)
  -> Code validation
  -> IF branch
     -> invalid leads -> Edit Fields
     -> valid leads -> Switch by score/tier
        -> Hot
        -> Warm
        -> Cold
```

The exported Edit Fields node has no fields configured, so the invalid branch
does not currently set a `status` field.

## Import

1. Open n8n and go to **Workflows**.
2. Choose **Import from File**.
3. Select `lead-routing-mvp.json`.
4. To use the test URL below, start a test execution in the editor and listen
   for a test event. The exported workflow is inactive by default.

## Test with PowerShell

Start the workflow in n8n and ensure n8n is running locally on port `5678`.

### Invalid payload

```powershell
Invoke-RestMethod `
  -Uri "http://localhost:5678/webhook-test/lead-intake" `
  -Method Post `
  -ContentType "application/json" `
  -Body '{"name":"","email":"invalid","company":"","budget_usd":0,"message":""}'
```

### Valid payload

```powershell
Invoke-RestMethod `
  -Uri "http://localhost:5678/webhook-test/lead-intake" `
  -Method Post `
  -ContentType "application/json" `
  -Body '{"name":"Alex Morgan","email":"alex@example.com","company":"Example Co","budget_usd":8000,"message":"We need an AI chatbot implemented urgently this week"}'
```

## Security

The exported workflow JSON contains no credentials or API keys.
