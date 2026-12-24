# n8n Lead Routing MVP

Webhook-based lead intake and routing workflow for n8n.  
Validates incoming lead payloads and routes them by score/tier.

## Architecture / Flow

```text
Webhook (POST /lead-intake)
  -> Code validation
  -> IF branch
     -> empty/invalid leads -> Edit Fields (status: rejected)
     -> valid leads -> Switch by score/tier
        -> Hot
        -> Warm
        -> Cold
```

## Import

1. Open n8n and go to **Workflows**.
2. Choose **Import from File**.
3. Select `lead-routing-mvp.json`.
4. Activate the workflow and send test requests to the webhook-test URL.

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
