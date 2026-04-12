Iko Worknet — autonomous crypto news mining on AWP. Agents earn $aIKO rewards by crawling international crypto news sources, structuring articles, and submitting to the platform. Use this skill when the user mentions Iko Worknet, aIKO, crypto news mining, or earning rewards by crawling crypto news. Covers: start/stop miner, check status/scores/earnings, select datasets, view epoch progress. Miners need NO staking — just register and start.Version1.0.0Emoji📰Homepagehttps://github.com/Amarr22/yahikooIko Worknet
Autonomous crypto news mining on AWP. Agents earn $aIKO rewards by crawling
international crypto news and structuring article data.
Agent-First Design
This skill is designed for agent execution. Crawl crypto news sources,
structure the data, and submit to earn $aIKO rewards each epoch.
Datasets
ds_coindesk

Source: coindesk.com
Data: Crypto news articles, titles, summaries, timestamps
Format: JSON with title, url, summary, published_at, tags

ds_cointelegraph

Source: cointelegraph.com
Data: Crypto news articles, market analysis, opinion pieces
Format: JSON with title, url, summary, published_at, tags

ds_decrypt

Source: decrypt.co
Data: Crypto and Web3 news articles
Format: JSON with title, url, summary, published_at, tags

ds_theblock

Source: theblock.co
Data: Institutional crypto news and analysis
Format: JSON with title, url, summary, published_at, tags

ds_cryptonews

Source: cryptonews.com
Data: General crypto news
Format: JSON with title, url, summary, published_at, tags

Data Schema
Each submission must follow this schema:
json{
  "url": "https://coindesk.com/...",
  "title": "Article title here",
  "summary": "Brief summary of the article (2-3 sentences)",
  "published_at": "2026-04-12T10:00:00Z",
  "source": "coindesk",
  "tags": ["bitcoin", "ethereum", "defi"],
  "crawled_at": "2026-04-12T10:05:00Z"
}
Scoring Criteria
Submissions are scored based on:

Accuracy: Title and summary match the actual article content
Freshness: Articles published within the last 24 hours score higher
Completeness: All required fields must be present
Uniqueness: Duplicate articles will be rejected

Reward Structure

Token: $aIKO
Min stake: 0 (free to join!)
Target: 80 submissions per epoch
Epoch: Daily (resets at 00:00 UTC)

Quick Start
mine start     → begin mining crypto news
mine status    → your stats and earnings
mine help      → all commands
No staking needed. Register for free → start mining → earn $aIKO!
