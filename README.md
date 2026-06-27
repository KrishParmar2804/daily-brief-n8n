# daily-brief-n8n

An automated daily briefing system built with n8n that delivers a morning email containing AI-summarized news headlines alongside live gold and silver spot prices.

---

## What It Does

Every morning at 8:00 AM (or on-demand via a phone button), the workflow:

1. Pulls the latest headlines from an RSS feed
2. Aggregates and summarizes them into clean bullet points using **Groq (Llama 3.3 70B)**
3. Fetches live gold (XAU) and silver (XAG) spot prices in USD from **MetalpriceAPI**
4. Combines everything and sends a formatted email via **Gmail**

---

## Workflow Overview

```
[Schedule / Webhook Trigger]
        |
        ├──> [RSS Feed] → [Aggregate] → [Summarization Chain + Groq] ──┐
        |                                                                 ├──> [Merge] → [Gmail]
        └──> [HTTP Request - MetalpriceAPI] → [Code - Format Prices] ──┘
```

---

## Stack

| Tool | Purpose |
|---|---|
| n8n | Workflow automation |
| Groq (Llama 3.3 70B) | AI summarization |
| MetalpriceAPI | Gold & silver spot prices |
| Gmail | Email delivery |
| RSS.app | RSS feed aggregation |
| Python + HTTP Shortcuts | Phone trigger button |

---

## Triggers

**Scheduled** — runs automatically at 8:00 AM daily.

**On-demand** — a webhook endpoint accepts a POST request with Basic Auth, triggered via a home screen button on Android using the HTTP Shortcuts app, or via a Python script.

```python
import requests

def trigger():
    url = "https://your-n8n-instance/webhook/your-webhook-id"
    response = requests.post(url, auth=("user", "password"))
    print(response.status_code)

trigger()
```

---

## Setup

### Prerequisites
- n8n instance (cloud or self-hosted)
- Groq API key — [console.groq.com](https://console.groq.com) (free)
- MetalpriceAPI key — [metalpriceapi.com](https://metalpriceapi.com) (free, 100 req/month)
- Gmail OAuth2 credentials configured in n8n
- An RSS feed URL

### Steps

1. Clone this repo and import `daily-brief-n8n.json` into your n8n instance via **Settings → Import Workflow**
2. Set up the following credentials in n8n:
   - Groq API key
   - Gmail OAuth2
   - Basic Auth (for webhook security)
3. Replace the placeholder values in the workflow:
   - RSS feed URL
   - MetalpriceAPI key
   - Email recipients
4. Activate the workflow

---

## Sample Output

```
Good Morning!
GOLD PRICE : $4016.15 /oz
SILVER PRICE : $57.49 /oz

• Global markets reacted to the Federal Reserve's latest policy statement...
• Tech sector saw renewed interest following earnings reports from...
• Oil prices stabilized after weeks of volatility driven by...
```

---

## Notes

- Metal prices are delayed by 24 hours on the free MetalpriceAPI tier
- Groq's free tier has rate limits but is sufficient for daily use
- This is a personal side project, not a production system

---

## Author

**Krish Parmar** — [github.com/KrishParmar2804](https://github.com/KrishParmar2804)
