# FlowVault Free Starter Pack — 3 Plug-and-Play n8n AI Workflows

Get three production-style **n8n + OpenAI** automations running in minutes. Import the `.json` files, connect your own credentials, and go. No coding required.

🌐 **Live storefront:** https://vonisthegoat.github.io/flowvault-n8n-workflows/

**Direct downloads:** [01 AI Lead Qualifier](workflows/01-ai-lead-qualifier-crm.json) · [04 Email Support Triage](workflows/04-ai-email-support-triage.json) · [10 Blog to X/LinkedIn](workflows/10-blog-to-x-linkedin-repurposer.json)

## Included workflows

| File | What it does |
|------|--------------|
| `01-ai-lead-qualifier-crm.json` | Website/form leads → AI scores them 0–100 → logged to a Google Sheets CRM → hot leads ping Slack, others get a friendly email. |
| `04-ai-email-support-triage.json` | New Gmail support emails → AI tags category, urgency & sentiment → logged to Sheets → **draft reply** created in Gmail → urgent ones alert Slack. |
| `10-blog-to-x-linkedin-repurposer.json` | Blog URL or text → AI writes 3 X posts, an X thread and a LinkedIn post → saved to Google Sheets as drafts for review. |

## How to use (free)

1. **Get n8n** — n8n Cloud or free self-hosted (Docker: `docker run -it --rm -p 5678:5678 docker.n8n.io/n8nio/n8n`).
2. **Import** — create a new workflow → **⋯ → Import from File…** → choose a `.json` file (or copy the file contents and paste onto the canvas).
3. **Follow the sticky note** — each workflow has a yellow **Setup Instructions** note on the canvas listing credentials, sheet tabs and webhook setup.
4. **Add credentials** — OpenAI API key, plus Google (Gmail/Sheets) and Slack where used. Templates contain no secrets.
5. **Test** — use the webhook *Test URL* with sample data, or click **Execute workflow** for trigger-based flows.
6. **Activate** — toggle **Active** when you're happy.

### Quick webhook test (workflow 01)
```bash
curl -X POST "YOUR_TEST_URL" -H "Content-Type: application/json" \
  -d '{"name":"Sam Lee","email":"sam@example.com","company":"Lee Co","message":"Need automation for 20 reps, budget approved"}'
```

### Tips
- Use `gpt-4o-mini` to keep AI costs low.
- Support replies are saved as **drafts** so a human approves before sending.
- Change the tone or scoring criteria in the OpenAI node's System message.

## Want all 15 workflows?

The **FlowVault Pro Vault** includes 15 workflows across 5 categories, a master setup playbook and a prompt library:

- AI Lead Capture & CRM (3)
- AI Customer Support (3)
- Finance & Admin Automation (3) — invoice PDF → Sheets, Stripe failed-payment recovery, weekly KPI digest
- Content & Social Engine (3)
- E-commerce & Ops (3) — Shopify VIP alerts, abandoned-cart win-back, competitor price monitor

👉 **Get the Pro Vault ($49):** https://getflowvault.gumroad.com/l/flowvault-pro

## Done-For-You install

Want these running in your business without touching n8n? We install and customize up to 3 workflows in your n8n within 48 hours — **$299**.

👉 **Get the Done-For-You Install ($299):** https://getflowvault.gumroad.com/l/dfy-install  

💳 **Instant Crypto Checkout (Solana USDC/SOL & Bitcoin BTC):** use the instant checkout buttons on the [FlowVault storefront](https://vonisthegoat.github.io/flowvault-n8n-workflows/) — Solana (`AqvY47ossjGr3XugMT29oPb2sPSZ3ocHJYTiZhX4JbEB`) or Bitcoin (`bc1qyrudv78x73yfxxdjya2clvll0th2jzxvnr60kj`) — or pay by Card on Gumroad once enabled.
🌐 **Storefront:** https://vonisthegoat.github.io/flowvault-n8n-workflows/

---
License: free to use and modify for your own business or clients. Please don't resell or redistribute the files.
