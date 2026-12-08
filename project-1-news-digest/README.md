# Project 1 — Daily News Digest with AI Summary

## Problem
Checking multiple news sites every morning is time-consuming. I want a single email digest summarising the latest tech articles.

## How it works
An n8n workflow runs on a schedule, fetches the latest articles from TechCrunch's RSS feed, sends them to Mistral's smallest model for summarisation, and emails the digest to me.

## Workflow nodes (in order)
1. **Schedule Trigger** — runs the workflow at a set time each day
2. **HTTP Request** — fetches the RSS feed (XML) from TechCrunch
3. **XML** — converts raw XML into structured data n8n can work with
4. **Split Out** — breaks the single feed into individual article items
5. **Set** — keeps only title, description, and link from each article
6. **Aggregate** — combines the 20 items back into one array
7. **Basic LLM Chain + Mistral Small** — sends the articles to Mistral with a prompt to write a grouped, readable digest with links
8. **Send Email (SMTP/Gmail)** — emails the digest to me

## What I learned
- RSS feeds are public URLs that return structured article data — no API key needed
- n8n converts XML to JSON but the articles are nested inside the object — you have to split on the right path (`rss.channel.item`)
- JavaScript turns arrays of objects into `[object Object]` when inserted into a string — `JSON.stringify()` fixes that
- Mistral's smallest model is good enough for summarisation tasks
- Gmail requires an App Password for SMTP, not your normal password

## Constraints
- n8n is self-hosted in Docker — workflow only runs while laptop is on
- No API keys in this repo

## Architecture diagram
(To be added)

## Workflow screenshot
![n8n workflow for the daily news digest](workflow.png)

## Files
- `rss-news-feed.json` — the n8n workflow export. Import it into n8n to use it. Credentials are not included; add your own Mistral and SMTP credentials in n8n.
