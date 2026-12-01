# Review Radar

Two n8n workflows that turn customer reviews into a short brief for a founder, every Monday morning.

I built this as a side project while applying for the Founder's Office role at Outbox Labs, using reviews of ReachInbox and three competitors (Instantly, Smartlead and Lemlist).

**Video walkthrough (90 sec):** [Watch on Google Drive](https://drive.google.com/file/d/1GY9oDACBIB8l1-u5tdG4WZTGYABtd0XY/view?usp=sharing)

![The weekly brief email](screenshots/weekly-brief-email.png)


## Why

Reviews are one of the most honest signals a SaaS company gets, but they're spread across sites and nobody has time to read all of them. I wanted something that reads them for you and only tells you what matters: what people like, what's annoying them, and where competitors are losing customers.

## How it works

```mermaid
flowchart LR
    S[(Google Sheet<br/>one row per review)]
    subgraph T[Workflow 1: Tagger]
        T1[Pick untagged rows] --> T2[Gemini labels the review] --> T3[Write labels back]
    end
    subgraph B[Workflow 2: Weekly Brief, Mondays 9 AM]
        B1[Code counts everything] --> B2[Gemini writes the summary] --> B3[Email the founder]
    end
    S --> T1
    T3 --> S
    S --> B1
```

**Tagger** (`workflows/review-radar-1-tagger.json`): goes through every review that hasn't been labelled yet and asks Gemini for the theme, sentiment, any feature request, and how likely the customer is to leave. It writes the answers back into the same row and waits 5 seconds between reviews to stay inside the free Gemini limit.

![Tagger workflow in n8n](screenshots/tagger-workflow.png)


**Weekly Brief** (`workflows/review-radar-2-weekly-brief.json`): runs every Monday at 9 AM. It counts praise and complaints per product, splits recent reviews from older ones, hands the numbers to Gemini to write up, and emails the result.

![Weekly Brief workflow in n8n](screenshots/weekly-brief-workflow.png)


## A few decisions worth explaining

- **The AI never counts.** Language models are unreliable at adding up a hundred rows, so a Code node does all the maths and Gemini only writes the sentences. Every number in the email can be checked against the sheet.
- **The prompt has honesty rules.** Don't invent numbers, keep old complaints separate from recent ones, and say "in this sample" whenever a count is quoted. I added these after my first draft claimed a 47% negative rate for ReachInbox, which was a side effect of how I sampled the reviews, not the real picture.
- **It picks up where it stopped.** If the daily free limit runs out halfway through, the next run only processes rows that are still untagged.
- **No data, no email.** If nothing is tagged, the Brief stops instead of sending an empty report.

## What it found

From 105 reviews (ReachInbox 38, Instantly 27, Smartlead 19, Lemlist 21):

1. ReachInbox's recent reviews are strong: only 3 negative ones in the last six months of the sample. Most of the serious complaints are from mid-2025.
2. Instantly had 18 negative reviews in the same period, mostly about unexpected charges, auto-renewals and cancelling. Smartlead shows a similar pattern.
3. ReachInbox users keep asking for deeper reporting (domain health, campaign detail), an easier warm-up setup, and a clear sent/delivered tick in the inbox.

I deliberately picked extra negative reviews to have enough complaints to analyse, so these are counts from the sample, not real ratings.

## Run it yourself

You'll need Docker, a Google account and a free Gemini API key.

1. Start n8n:
   ```bash
   docker volume create n8n_data
   docker run -it --rm --name n8n -p 5678:5678 \
     -e GENERIC_TIMEZONE="Asia/Kolkata" -e TZ="Asia/Kolkata" \
     -e N8N_RUNNERS_ENABLED=true \
     -v n8n_data:/home/node/.n8n \
     docker.n8n.io/n8nio/n8n
   ```
2. Import both files from `workflows/` (Workflow menu → Import from File).
3. Create three credentials in n8n:
   - **Header Auth** with name `x-goog-api-key` and your Gemini key as the value
   - **Google Sheets OAuth2** and **Gmail OAuth2** (self-hosted n8n needs a Google Cloud OAuth client with the Sheets, Drive and Gmail APIs enabled)
4. Upload `data/reviews-sample.csv` to Google Sheets, name the tab `Reviews`, clear the Theme and Sentiment columns, and add four headers at the end: `Summary`, `Feature request`, `Churn risk`, `Tagged`.
5. Paste your sheet URL into the Google Sheets nodes, your email into the Gmail node, and run the Tagger, then the Weekly Brief.

The Gemini model names in the HTTP nodes (`gemini-3.5-flash-lite` for tagging, `gemini-3.6-flash` for the brief) were the ones available on my free tier in November 2026. If they've changed, check the model list in Google AI Studio.

## Limits

- The reviews were gathered manually from public Trustpilot and G2 pages, since those sites don't allow scraping. The `Review text` column holds short paraphrased summaries, not the original reviews.
- 105 reviews is enough to show the idea working, not to make market claims.
- Running n8n on a laptop means the Monday schedule only fires if the laptop is on. A real setup would run on a small server.

## What I'd do next

Point it at sources a company actually owns (support tickets, cancellation reasons, survey answers), deliver the brief to Slack, and flag weeks where complaints about a competitor suddenly spike.

---

Built by **Harsh Kashyap**, MCA graduate, Bengaluru · ipkashyap36@gmail.com
