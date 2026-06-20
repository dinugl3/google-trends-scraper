# Google Trends Scraper API Complete Guide: How to Extract Trends Data at Scale, Why PyTrends No Longer Works, and Which API Actually Delivers in Production (with Pricing Comparison)

So you want to pull Google Trends data into your project. Maybe you're doing keyword research, tracking competitor brand mentions, or building some kind of market intelligence dashboard. You fired up Python, found a library called PyTrends, ran three lines of code, got data back — and thought "great, problem solved."

Then a week later it stopped working.

That's basically the Google Trends scraping experience in a nutshell. And in 2026, it's gotten more complicated. Let's talk about what's actually going on, what your real options are, and how a proper **Google Trends scraper API** can save you a lot of headache.

---

## Why Google Trends Data Is So Valuable (and So Annoying to Collect)

Google Trends shows you the relative search interest for any keyword over time, broken down by region, search type, and time period. The numbers run from 0 to 100 — not raw search volume, but a normalized popularity score compared to the keyword's own peak.

That data is genuinely useful for a lot of things:

- **SEO and content strategy**: See whether a topic is rising or fading before you spend weeks writing about it
- **Market research**: Understand seasonal demand, regional differences, and consumer interest shifts
- **Product development**: Spot emerging niches before they're saturated
- **Investment research**: Some hedge funds actually use Trends data as a leading indicator
- **Brand monitoring**: Track how your brand's search interest compares to competitors over time

The problem is that Google doesn't offer a public API for this data. There's an official API in development, but it's been in closed alpha for a long time with no announced public release date. So anyone who wants programmatic access has to scrape it.

And Google does not make that easy.

---

## The PyTrends Problem: What Happened and Why It Matters

For years, the go-to solution was **PyTrends** — an unofficial Python library that wrapped Google's internal widget API. If you've ever Googled "how to scrape Google Trends Python," you've seen it recommended everywhere.

Here's the thing though: the PyTrends GitHub repository was **archived by its maintainers on April 17, 2025**. It's now read-only. No new commits, no bug fixes, no maintenance.

The library still installs. It still runs on simple queries for light personal use. But it's an unofficial wrapper around Google's internal endpoints — and those endpoints change without notice. When they do, PyTrends breaks, and there's no team to fix it.

Beyond the maintenance issue, there are well-documented rate limiting problems. Users consistently hit 429 errors even at modest query volumes, with unpredictable behavior around limits that Google doesn't publicly document. Running PyTrends at any serious scale means constantly babysitting your scraper, adding delays, rotating IPs, and hoping Google doesn't change something again.

For a one-off personal project, PyTrends might still work. For anything production-grade — a tool you're building for clients, a data pipeline that runs daily, a research project with a deadline — it's not a reliable foundation.

---

## How Google Trends Scraping Actually Works

To understand why scraping Google Trends is hard, it helps to understand what's happening under the hood.

When you open Google Trends and search for a keyword, the page makes a two-step request to Google's internal API:

1. First, it hits an `explore` endpoint to get widget tokens — temporary session-specific tokens that authorize the actual data requests
2. Then it uses those tokens to call `widgetdata` endpoints that return the actual numbers

This token flow is what makes it annoying. Every session needs fresh tokens. You can't just cache a URL and hit it repeatedly. And Google actively watches for automated patterns — too many requests from one IP, too regular a cadence, and you start getting blocked.

A proper **Google Trends scraper API** handles all of this for you: token management, proxy rotation, CAPTCHA handling, retry logic, and rate limit management. You send a request with your keyword and parameters, and get back clean JSON.

---

## Using ScraperAPI as Your Google Trends Scraper API

ScraperAPI is a web scraping infrastructure service used by over 10,000 companies and developers — including Deloitte, Sony, and Alibaba. It's not a dedicated Google Trends tool, but it has a specific Google Trends scraper solution that handles the tricky parts of extracting Trends data at scale.

Here's how it works in practice.

### The Basic Setup

The simplest approach is to use ScraperAPI's core scraping API to fetch Google Trends pages. You pass a Google Trends URL as the target, ScraperAPI handles the proxy rotation and anti-bot bypassing, and returns the rendered HTML or parsed data.

python
import requests

payload = {
    'api_key': 'YOUR_API_KEY',
    'url': 'https://trends.google.com/trends/explore?q=your+keyword&geo=US',
    'render': 'true'
}

response = requests.get('https://api.scraperapi.com', params=payload)
print(response.text)


### Getting LLM-Ready Output

One useful feature ScraperAPI offers for Google Trends data is the `output_format` parameter. Setting it to `text` or `markdown` returns the data in a format that's ready for language models — no parsing or extra processing steps needed. This is handy if you're feeding trend data into an AI pipeline.

### What Data You Can Extract

Through ScraperAPI's Google Trends solution, you can pull:

- **Interest over time** — the 0–100 normalized values showing search popularity across your chosen date range
- **Interest by region** — geographic breakdown of where searches are coming from
- **Related queries** — top and rising searches associated with your keyword
- **Related topics** — broader topic entities from Google's Knowledge Graph
- **Real-time trending searches** — what's spiking in search right now, with growth percentages and category tags

👉 [Start collecting Google Trends data with ScraperAPI — first 5,000 API calls free](https://www.scraperapi.com/?fp_ref=coupons)

### PyTrends + ScraperAPI Integration

If you have existing code built around PyTrends and don't want to rewrite everything, ScraperAPI can also work as a proxy layer. PyTrends supports custom proxy configurations, so you can route its requests through ScraperAPI's infrastructure to get around rate limits and blocks. This extends the life of your PyTrends-based scrapers while adding the reliability of ScraperAPI's proxy network.

---

## Key Use Cases: When You Actually Need a Google Trends Scraper API

### Keyword Research at Scale

Manually checking keyword trends one at a time in the browser is fine when you have 10 keywords. When you have 10,000 — to populate a content calendar, validate a keyword list, or build a topic clustering model — you need automation. A scraper API lets you process queries in batch or async mode, getting trend data for thousands of keywords without manual work.

### Competitor Brand Monitoring

Tracking whether your brand's search interest is rising or falling relative to competitors requires ongoing, consistent data collection. Setting up a scheduled pipeline with a reliable API means you get clean historical data without gaps — gaps that happen when PyTrends or manual methods break.

### Regional Market Analysis

Google Trends geo data tells you where demand is strongest for a product or topic. If you're deciding which markets to enter, or localizing content strategy by country or even state, you need reliable regional breakdowns. ScraperAPI's geotargeting support (global coverage on Business plans and above) means you can collect localized data without the complexity of managing your own proxy network.

### SEO and Content Intelligence Tools

If you're building a tool for clients or for internal use that incorporates trend data into content recommendations, keyword gap analysis, or content calendar planning, you need an API with an SLA — something PyTrends fundamentally cannot offer. Production tools need predictable uptime and support when things go wrong.

### AI and ML Training Data

Trend data is increasingly used as a feature in machine learning models — for demand forecasting, sentiment proxies, and market prediction. ScraperAPI returns data in LLM-ready formats, making it straightforward to feed into AI pipelines.

---

## ScraperAPI Plans: Full Pricing Breakdown

ScraperAPI uses an API credit system. Standard pages cost 1 credit per request; JavaScript-rendered pages and certain premium targets cost more. Google Trends pages require JavaScript rendering, so factor that into your credit usage calculations.

All plans include a 7-day free trial with 5,000 API credits (no credit card required). There's also a permanent free tier with 1,000 credits for testing.

| Plan | Monthly Price | Annual Price (10% off) | API Credits | Concurrent Threads | Geotargeting | Buy |
|------|--------------|----------------------|-------------|-------------------|--------------|-----|
| **Hobby** | $49/mo | $44.10/mo | 100,000 | 20 | US & EU only |  [Start Trial](https://www.scraperapi.com/?fp_ref=coupons) |
| **Startup** | $149/mo | $134.10/mo | 1,000,000 | 50 | US & EU only |  [Start Trial](https://www.scraperapi.com/?fp_ref=coupons) |
| **Business** | $299/mo | $269.10/mo | 3,000,000 | 100 | Global |  [Start Trial](https://www.scraperapi.com/?fp_ref=coupons) |
| **Scaling** ⭐ Most Popular | $475/mo | $427.50/mo | 5,000,000 | 200 | Global |  [Start Trial](https://www.scraperapi.com/?fp_ref=coupons) |
| **Professional** | $975/mo | $877.50/mo | 10,500,000 | 300 | Global + Priority Support |  [Start Trial](https://www.scraperapi.com/?fp_ref=coupons) |
| **Advanced** | $1,975/mo | $1,777.50/mo | 21,500,000 | 500 | Global + Priority Routing |  [Start Trial](https://www.scraperapi.com/?fp_ref=coupons) |
| **Enterprise** | Custom | Custom | 22M+ | 500+ | Global + Dedicated Team |  [Contact Sales](https://www.scraperapi.com/contact-sales/?fp_ref=coupons) |

**All plans include:** JS rendering, premium proxies, JSON auto-parsing, rotating proxy pools, custom header support, CAPTCHA & anti-bot detection, custom session support, automatic retries, unlimited bandwidth, 99.9% uptime guarantee.

**Geotargeting note:** If your Google Trends use case requires pulling data by country or sub-region across markets beyond the US and EU, you'll need Business plan or higher for global geotargeting coverage.

**Pay-as-you-go:** Available on Scaling, Professional, Advanced, and Enterprise plans — so if you blow through your credits before renewal, you can keep going at a fixed per-credit rate rather than hitting a wall.

---

## How ScraperAPI Compares to Other Google Trends Scraper Options

There are a few ways to approach this problem. Here's an honest look at where they each land:

**PyTrends (archived, free)** — Fine for personal projects and one-offs. Archived since April 2025, no maintenance, rate limit problems at any serious scale. Not suitable for production pipelines.

**Raw HTTP scraping (DIY)** — You implement the token flow yourself. Brittle — Google changes internal endpoints without notice, breaking your scraper unpredictably. You're also responsible for proxy management, CAPTCHA handling, retry logic. High maintenance overhead.

**Dedicated Google Trends API tools** — Some providers (like Scrape.do, SerpApi) offer specific Google Trends endpoints with structured JSON output. Can be cost-effective for Trends-only use cases but limited to that one data source.

**ScraperAPI** — General-purpose scraping infrastructure that handles Google Trends along with any other public website. Particularly useful if you're already scraping other data sources (Google Search results, Amazon, competitor websites) and want one tool for everything. Strong proxy network (40M+ IPs across 50+ countries), transparent pricing, 7-day refund policy.

The right choice depends on whether Google Trends is the only thing you're scraping or one of many data sources. If it's the only thing, a specialized Trends API might be cheaper per query. If you're doing broader data collection work, ScraperAPI's infrastructure approach makes more sense.

---

## Practical Tips for Scraping Google Trends Without Getting Blocked

A few things that make a real difference in reliability:

**Space out your requests.** Google's internal rate limits aren't documented, but sending requests too rapidly from the same session pattern triggers blocks. Adding jitter (random small delays) between requests helps.

**Vary your geotargeting.** If you need data for multiple countries, rotating between geo parameters naturally varies your request patterns.

**Use async where possible.** ScraperAPI's async scraper service lets you submit large batches of requests and collect results when they're ready, rather than waiting synchronously. This is the right approach for processing thousands of keywords.

**Monitor your credit usage.** Google Trends pages with JavaScript rendering cost more credits than simple HTML pages. Keep an eye on your usage dashboard so you're not surprised at the end of the month.

**Test with a small batch first.** Before spinning up a large collection job, test your query parameters and response parsing on 10–20 keywords. Catching issues early saves credits and time.

---

## Getting Started: From Zero to Trend Data in Minutes

The quickest path to running Google Trends data collection with ScraperAPI:

1. **Sign up** for a free trial — 5,000 API credits, no credit card required. 👉 [Create your account](https://www.scraperapi.com/?fp_ref=coupons)

2. **Grab your API key** from the dashboard

3. **Make your first request** — pass a Google Trends URL as the target, set `render=true` for JavaScript rendering

4. **Parse the response** — or use `output_format=markdown` to get a cleaner text output for further processing

5. **Scale up** — once your pipeline is working, upgrade to a paid plan based on your monthly volume needs

ScraperAPI also has solid documentation covering Python, Node.js, PHP, Ruby, Java, and cURL examples. If you get stuck, their support team responds within 24 hours (and faster on higher-tier plans).

---

## Bottom Line

The days of just running five lines of PyTrends code and calling it done are behind us. The library is archived, the rate limit situation was always fragile, and anyone building something that actually has to work reliably needs a proper infrastructure solution.

A **Google Trends scraper API** like ScraperAPI gives you the proxy rotation, CAPTCHA handling, and retry logic that makes data collection actually reliable — without building and maintaining all of that yourself. You focus on what to do with the data; the API handles the hard parts of getting it.

If you're doing any meaningful volume of keyword research, market analysis, or trend monitoring, it's worth starting with the free trial and seeing how quickly your pipeline comes together.

👉 [Try ScraperAPI free — 5,000 API credits, no credit card needed](https://www.scraperapi.com/?fp_ref=coupons)
