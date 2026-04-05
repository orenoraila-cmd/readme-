  
**HIGGSFIELD**

README — Data Collection & Extraction

| HackNU 2026 · Growth Engineering Track Claude Viral Growth Machine — Reverse Engineering |
| :---- |

April 5, 2026

# **Dataset overview**

| File | Source | Rows | Date range |
| :---- | :---- | :---- | :---- |
| **reddit.csv** | Reddit public API (PRAW) | 603 posts | Oct 2025 – Apr 2026 |
| **hn\_claude\_comments\_.csv** | HN Algolia API | 1,020 comments | Oct 2025 – Apr 2026 |
| **hn\_claude\_stories.csv** | HN Algolia API | 723 stories | Oct 2025 – Apr 2026 |
| **youtube\_api.csv** | YouTube Data API v3 | 100 videos | Scraped Apr 2026 |
| **youtube\_scrap.csv** | yt-dlp \+ HTML scraper | 76 videos / 57 channels | Oct 2025 – Apr 2026 |

# **Reddit extraction**

| Tool | PRAW (Python Reddit API Wrapper). Endpoint: subreddit.search() with keyword "claude". |
| :---- | :---- |
| **Subreddits** | ClaudeAI, Anthropic, artificial, singularity, OpenAI, LocalLLaMA, ChatGPT, MachineLearning |
| **Auth** | OAuth2 read-only app credentials. Free tier. 60 req/min. |

## **Fields collected**

| Field | Description | Type |
| :---- | :---- | :---- |
| **score** | Net upvotes at scrape time | int |
| **upvote\_ratio** | Upvotes / total votes | float |
| **num\_comments** | Total comment count | int |
| **num\_crossposts** | Times post was crossposted | int |
| **link\_flair\_text** | Post category tag (Humor, News, Praise...) | str |
| **created\_utc** | Unix timestamp | int |
| **subreddit\_subscribers** | Sub size at scrape time | int |

## **Derived fields**

| Derived field | Formula | Value type |
| :---- | :---- | :---- |
| **engagement\_score\_simple** | score \+ num\_comments | int |
| **comments\_per\_score** | num\_comments / (score \+ 1\) | float |
| **score\_per\_subscriber** | score / subreddit\_subscribers | float |
| **has\_xpost** | num\_crossposts \> 0 | bool |
| **controversy** | num\_comments / (score \+ 1\) | float |
| **hour** | created\_utc hour in UTC | int |
| **day\_of\_week** | created\_utc day name | str |

## **Edge cases & rate limits**

| Rate limit | Hit 60 req/min cap. Applied time.sleep(1) between batch calls. 403 errors on private subs logged and skipped. |
| :---- | :---- |
| **Deleted posts** | \[removed\] and \[deleted\] selftext/authors dropped from analysis. Count logged. |
| **Score \= 0** | Retained — Reddit applies vote fuzzing on new posts. Zero score is valid early-life data. |
| **Vote fuzzing** | Score is a relative signal, not an absolute count. Cross-platform comparisons invalid. |

# **Hacker News extraction**

| Tool | HN Algolia Search API (hn.algolia.com/api/v1/search). No authentication required. |
| :---- | :---- |
| **Quota** | 10,000 requests/hour — not reached. Paginated with hitsPerPage=1000. |
| **Query** | "claude" keyword, date-range filtered Oct 2025 – Apr 2026\. Both comments and stories endpoints. |

| Field | Description |
| :---- | :---- |
| **points** | Story karma score |
| **num\_comments** | Direct comment count on story |
| **comment\_text** | Full comment body — HTML entities decoded via html.unescape() |
| **created\_at\_i** | Unix timestamp |
| **reply\_count** | Nested reply count (replies\_kids\_count) |
| **story\_title** | Parent story title (for comments) |

## **Edge cases**

| HTML entities | All comment\_text processed through html.unescape(). Ensures \&amp; \&lt; \&gt; are decoded. |
| :---- | :---- |
| **Thread structure** | Nested threads flattened to top-level for keyword analysis. Reply chains not preserved. |
| **Deleted comments** | HN marks deleted comments with "\[deleted\]" author. Dropped from sentiment analysis. |

# **YouTube extraction — two methods**

## **Method 1: YouTube Data API v3**

| Tool | YouTube Data API v3 (search.list \+ videos.list endpoints) |
| :---- | :---- |
| **Query terms** | "claude ai", "claude code", "claude sonnet", "anthropic claude" |
| **Quota** | 10,000 units/day free. search.list costs 100 units; videos.list costs 1 unit/video. Collected 100 videos before quota. |
| **Auth** | API key (no OAuth). Read-only public data. |

| Field | Description |
| :---- | :---- |
| **view\_count** | Total views at scrape time |
| **like\_count** | Total likes |
| **comment\_count** | Total comments |
| **vph\_velocity** | Computed: view\_count / max(age\_hours, 1\) |
| **engagement\_rate** | Computed: (likes \+ comments) / views \* 100 |
| **search\_rank** | Position in search results (1 \= first result) |
| **duration\_min** | Video length in minutes |
| **seo\_tags** | Pipe-separated keyword tags from video metadata |
| **top\_comment** | Text of highest-liked comment |
| **top\_comment\_likes** | Like count on top comment |

## **Derived coefficients from API data**

| Metric | Symbol | Formula | Dataset value |
| :---- | :---- | :---- | :---- |
| **View-to-Like ratio** | VTL | likes / views | Median 0.0238 (2.38%) |
| **Comment-to-View ratio** | CTV | comments / views | Median 0.00124 |
| **Comment density** | CD | comments / views × 1,000 | Median 1.23 per 1K views |
| **Info Density Coefficient** | IDC | views / duration\_min | Median 7,490 views/min |
| **Time Decay Coefficient** | TDC | vph / age\_days | Mean 12.45 VPH/day |
| **Engagement Rate** | ER | (likes \+ comments) / views × 100 | Median 2.53% |

## **Method 2: yt-dlp \+ HTML scraper**

| Tool | yt-dlp (metadata extraction only, no video download) \+ requests \+ BeautifulSoup for search pages |
| :---- | :---- |
| **Query terms** | "claude ai", "claude code", "anthropic claude", "claude sonnet", "claude opus", "claude 3.5" |
| **Why both methods?** | API has 10K unit/day quota. Scraper gives broader channel coverage (76 videos, 57 channels) and different metadata (keyword tags, hashtags). |
| **Fields** | view\_count, length\_seconds, keywords\_tags, hashtags\_parsed, channel\_name, search\_query |

## **YouTube edge cases & rate limits**

| Quota exhaustion | Day-1 quota hit at 100 videos. Switched to scraper for additional volume. 24h reset applied. |
| :---- | :---- |
| **VPH reliability** | Videos under 48h old have inflated VPH (denominator too small). Flagged in analysis. |
| **Missing likes (scrape)** | yt-dlp could not retrieve like counts for most scraped videos. Excluded from VTL calculation; noted in dataset. |
| **Live streams** | is\_live=True videos excluded from duration and VPH analysis (infinite duration edge case). |
| **Geo-blocks** | 3 videos returned HTTP 403 despite being public. Routed through US runner — still failed. Logged and excluded. |
| **Rate limiting** | time.sleep(0.5) between video detail calls. Exponential backoff (0.5, 1, 2, 4s) on 429\. |

# **Platform prioritization rationale**

## **Platforms included**

| Reddit | Highest signal-to-noise for sentiment and content-type analysis. Structured flair system enables clean category comparison. Crosspost count is an explicit API field (unique advantage). 8 subreddits give cross-community signal. |
| :---- | :---- |
| **Hacker News** | Highest-quality developer TAM. Comment quality vs. quantity makes keyword analysis more meaningful. Free API with no auth requirement. Best proxy for developer/technical discourse. |
| **YouTube** | Only platform where algorithmic signals (VPH, rank, duration, ER) are measurable from public data. Both API and scraping viable. Critical for understanding content mechanics. |

## **Platforms excluded**

| Platform | Reason excluded |
| :---- | :---- |
| **X / Twitter** | API requires paid access ($100/month basic tier since 2023). Free tier limited to 500k tweet reads/month with no search functionality. Excluded on cost grounds. |
| **LinkedIn** | No public API for posts/engagement. Headless browser scraping detected and blocked within 10-20 requests. Login required for content beyond public profiles. Excluded. |
| **TikTok** | No public engagement API without business account. Public scraping requires login for view counts. Excluded. |
| **Instagram** | GraphQL API requires login for non-public content. Public profile scraping blocked after 5-10 requests. Excluded. |

# **Assumptions and tradeoffs**

| Score as proxy for reach | Reddit vote fuzzing makes absolute scores unreliable. We use score for relative comparisons within our dataset only. Cross-platform comparisons are not made. |
| :---- | :---- |
| **VPH computation** | YouTube does not expose true VPH. We compute views / hours\_since\_publish. This understates VPH for old viral videos (large denominator) and overstates for very new ones. Videos under 48h flagged as unreliable. |
| **Sentiment via keyword matching** | Presence/absence of keyword lists rather than ML classifier. Coarser but auditable and reproducible. No external model dependencies. |
| **UGC share (87%)** | Based on 76 videos from scrape dataset. True population is larger. Direction of finding is robust; exact percentage is a lower bound estimate. |
| **Crossposting attribution** | We cannot verify if crossposts were made by the original poster or another user. The 9.1x score lift is real regardless of who crossposted. |
| **HN sentiment timing** | April 2026 sentiment is dominated by the OpenClaw ban story (1,020 points). Month-level sentiment should be read with this context. |

Tools: PRAW 7.x · HN Algolia API · YouTube Data API v3 · yt-dlp · requests · BeautifulSoup · pandas · scipy