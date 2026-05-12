# Reddit Pain Point Monitor

An automated workflow that pulls top posts from r/startups daily, analyzes them with Groq AI, and delivers a structured pain point digest to your inbox. Zero manual effort after setup.

## How it works

**Flow:** Reddit RSS → Text Aggregator → Groq AI → Gmail

1. Make.com fetches the top 10 posts from r/startups via Reddit RSS feed
2. Text Aggregator combines all post titles into a single string
3. Groq AI (LLaMA 3.1) analyzes the titles and groups pain points into 3-4 themes
4. Gmail sends a clean digest to your inbox

Runs automatically every day at a scheduled time.

## Sample output

```
1. Public Perception and Funding: Founders are seeking advice on navigating 
   the IPO process and managing investor expectations.

2. Operational Challenges: Startups are struggling with tracking finances, 
   managing co-founder relationships, and finding reliable APIs.

3. Personal and Professional Development: Founders are balancing startup work 
   with employment and navigating publication and recognition.

4. Technical Uncertainties: Founders are expressing concerns about market trends 
   and lack of expertise in specific areas.
```

## Stack

- Make.com (workflow automation)
- Reddit RSS feed (no API key needed)
- Groq API with LLaMA 3.1 (AI analysis)
- Gmail (digest delivery)

## View the workflow

[View Make.com scenario blueprint](https://eu1.make.com/public/shared-scenario/MOyrce4BZq2/integration-rss-http-gmail)

## Groq prompt used

```
You are a startup market researcher. Below are titles of top posts from r/startups 
today. Extract and group the underlying pain points into 3-4 clear themes. For each 
theme, write one sentence explaining the pattern you see. Be concise.

Posts:
[aggregated Reddit post titles]
```

## Setup

1. Create a free account at make.com
2. Import the scenario using the blueprint link above
3. Add your Groq API key in the HTTP module header
4. Connect your Gmail account
5. Set the schedule and turn it on
