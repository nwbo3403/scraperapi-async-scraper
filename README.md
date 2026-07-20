# ScraperAPI Async Scraper Complete Guide: How Does It Work, When Should You Use It, Which Plan Fits Your Scale — Plus Full Pricing Breakdown and Exclusive Discount Tips

If you've ever tried to scrape a JavaScript-heavy site at any real volume, you've probably stared at a wall of timeout errors and wondered where your afternoon went. Synchronous scraping sounds simple — send a request, get data back, move on — until a well-protected site decides to keep you waiting, retry your requests into a void, or just quietly return garbage HTML.

That's the problem ScraperAPI's **async scraper** was built for. This guide covers everything: what the async scraper actually does differently, when to use it versus the standard synchronous API, how to get started in Python in about five minutes, and — because budget always matters — a complete breakdown of every ScraperAPI plan currently available, including the new Growth-tier plans introduced in May 2026.

---

**What Is ScraperAPI's Async Scraper (And Why Should You Care)?**

ScraperAPI is a web scraping API that handles the infrastructure you'd rather not think about — proxy rotation across 40 million+ IPs, automatic CAPTCHA solving, JavaScript rendering via headless browsers, and anti-bot bypass for Cloudflare, DataDome, PerimeterX, and more. You send a URL, it returns the HTML. Simple on the surface, serious machinery underneath.

The **async scraper** is a separate endpoint (`https://async.scraperapi.com/jobs`) that changes the fundamental model: instead of your code waiting around for a response, you submit the job and let ScraperAPI work on it in the background — for up to 24 hours — retrying with increasingly advanced mechanisms until it achieves the highest possible success rate. Then it delivers the result to you, either via a status URL you poll or, better, a webhook that pushes the data directly to your endpoint the moment it's ready.

> "We recommend using our Async API when success rate matters more than response time — ideal for recurring or scheduled data collection." — ScraperAPI Docs

That sentence is the whole thing in one line. If you need data *right now* and the site is easy, use the synchronous API. If you need data *reliably* from sites that fight back, use the async scraper.

---

**Synchronous vs. Async: The Practical Difference**

Here's the honest breakdown of how the two modes compare:

| Factor | Synchronous API | Async Scraper |
|---|---|---|
| **Response model** | Wait for data; blocking | Submit job; receive data via status URL or webhook |
| **Best for** | Simple sites, fast turnaround | Hard-to-scrape sites, high-volume batches |
| **Timeout risk** | High on complex/slow sites | None — jobs run up to 24 hours |
| **Retry handling** | Manual | Automatic, with advanced bypass logic |
| **Success rate** | Good on easy targets | Near 100% on supported sites |
| **Use with webhooks** | No | Yes — push delivery when job completes |
| **Batch submissions** | One URL at a time | Up to 50,000 URLs per batch job |

The performance difference compounds fast at scale. A synchronous scraper waiting sequentially on a site with 3-second average response time and occasional timeouts can turn a 10,000-URL job into a multi-hour ordeal with partial failures. The async scraper submits the whole batch, lets ScraperAPI's infrastructure handle the retries and anti-bot dance, and delivers all results when they're ready.

For async scraping at scale — whether you're running price monitoring pipelines, SERP tracking, or competitive intelligence workflows — this is the architecture that actually holds up. 👉 [Start a free trial and get 5,000 credits to test it yourself](https://www.scraperapi.com/?fp_ref=coupons)

---

**How to Use ScraperAPI's Async Scraper: Step-by-Step**

**Step 1 — Submit a Single Scraping Job**

The async scraper endpoint accepts a POST request with your API key and target URL:

python
import requests

initial_request = requests.post(
    url='https://async.scraperapi.com/jobs',
    json={
        'apiKey': 'YOUR_API_KEY',
        'url': 'https://quotes.toscrape.com/'
    }
)

print(initial_request.text)


The response comes back immediately with a job ID and a `statusUrl`:

json
{
  "id": "222cdaa5-efd1-4962-ad6c-c51e2eea59b7",
  "status": "running",
  "statusUrl": "https://async.scraperapi.com/jobs/222cdaa5-efd1-4962-ad6c-c51e2eea59b7",
  "url": "https://quotes.toscrape.com/"
}


Note that: the job is now running in the background. Your script isn't blocked.

**Step 2 — Check Job Status (or Use a Webhook Instead)**

Poll the `statusUrl` to check if the job is done:

python
import requests

r = requests.get("https://async.scraperapi.com/jobs/222cdaa5-efd1-4962-ad6c-c51e2eea59b7")
print(r.text)


When it's finished, the `status` field flips to `"finished"` and the full page HTML arrives in the `response.body` field. For production use, ScraperAPI strongly recommends setting up a **webhook** instead — the result gets pushed to your endpoint automatically without any polling loop.

**Step 3 — Parse the Data**

Use BeautifulSoup or any HTML parser to extract what you need from the response body:

python
import requests
from bs4 import BeautifulSoup

r = requests.get("https://async.scraperapi.com/jobs/222cdaa5-efd1-4962-ad6c-c51e2eea59b7")
res = r.json()

soup = BeautifulSoup(res["response"]["body"], "html.parser")
all_quotes = soup.find_all("div", class_="quote")

for quote in all_quotes:
    print(quote.find("span", class_="text").text)


**Step 4 — Submit Batch Jobs for Scale**

The real power is the batch endpoint. Instead of looping through URLs and submitting one by one, send them all at once:

python
import requests

urls = [f"https://quotes.toscrape.com/page/{x}/" for x in range(1, 11)]

scraping_jobs = requests.post(
    url='https://async.scraperapi.com/batchjobs',
    json={
        'apiKey': 'YOUR_API_KEY',
        'urls': urls
    }
)

print(scraping_jobs.json())


A single batch job supports up to **50,000 URLs**. If your workload exceeds that, split into multiple batches. Results for each URL come back independently via their own status URLs or to your webhook.

---

**Supercharging Async Jobs with Advanced Parameters**

The async scraper endpoint accepts the same `apiParams` as the standard API, giving you full control over how each job runs:

python
import requests

initial_request = requests.post(
    url='https://async.scraperapi.com/jobs',
    json={
        'apiKey': 'YOUR_API_KEY',
        'apiParams': {
            'render': True,          # Enable JS rendering (headless browser)
            'country_code': 'us',    # Geolocate to the US
            'premium': True,         # Use premium residential proxies
        },
        'url': 'https://example.com/'
    }
)


Here's the full parameter set you can pass inside `apiParams`:

| Parameter | Type | Effect |
|---|---|---|
| `render` | boolean | JavaScript rendering via headless browser |
| `premium` | boolean | Premium residential proxy pool |
| `ultra_premium` | boolean | Ultra-premium proxy (hardest sites) |
| `country_code` | string | Geolocate to a specific country |
| `device_type` | string | `desktop` or `mobile` |
| `autoparse` | boolean | Return structured JSON for supported domains |
| `follow_redirect` | boolean | Follow HTTP redirects |
| `retry_404` | boolean | Retry on 404 responses |
| `max_cost` | integer | Cap credit spend per job (returns 403 if exceeded) |

The `max_cost` parameter is particularly useful for budget control — you can set a hard ceiling on how many credits any single async job is allowed to consume before it gives up.

---

**When to Use the Async Scraper (And When Not To)**

Use the ScraperAPI async scraper when:

- **Success rate is the priority**, not raw speed
- You're scraping sites with heavy bot protection (Cloudflare, DataDome, PerimeterX)
- You need to process **large batches of URLs** without managing concurrency yourself
- You're building a **recurring or scheduled data collection pipeline**
- You've been seeing a creeping drop in success rates from the synchronous API
- You want to deliver results via webhook rather than polling in a loop

Stick with the synchronous API when:

- You need data immediately (real-time lookups, single requests)
- The target sites are relatively simple and fast to respond
- You're doing ad-hoc development and testing

The async scraper runs jobs for up to 24 hours and stores results for up to 72 hours (24 hours guaranteed). If you don't retrieve results within that window, the data is deleted and you'll need to resubmit — worth remembering for long overnight jobs.

---

**ScraperAPI Plans: Full Breakdown (All Tiers, No Omissions)**

Before picking your async scraper setup, you need to understand how ScraperAPI bills. The credit system is the part most people underestimate — and it determines whether your budget lasts a week or a month.

**How Credits Actually Work**

ScraperAPI charges **API credits**, not flat requests. The number of credits a single request consumes depends on the target domain and the parameters you enable:

| Request Type | Credit Cost |
|---|---|
| Standard HTML request | 1 credit |
| `render=true` (JS rendering) | 10 credits |
| `premium=true` | 10 credits |
| `screenshot=true` | 10 credits |
| `premium=true` + `render=true` | 25 credits |
| `ultra_premium=true` | 30 credits |
| `ultra_premium=true` + `render=true` | **75 credits** |
| Cloudflare / DataDome / PerimeterX bypass | 10 credits (auto) |
| Amazon product pages | 5 credits |
| Google / Bing SERP | 25 credits |
| LinkedIn | 30 credits |

Note the non-linear stacking: `premium` + `render` isn't 10+10=20, it's 25. `ultra_premium` + `render` isn't 30+10=40, it's 75. This is the single most important thing to understand before signing up.

**Free Plan**

ScraperAPI offers a permanent free tier with **1,000 API credits/month** and 5 concurrent connections — enough to test and prototype, not enough to run production workloads. New accounts also get a **7-day trial with 5,000 credits**, no credit card required. That's a solid window to test your specific target sites and calculate realistic monthly costs before committing. 👉 [Create a free account here](https://www.scraperapi.com/?fp_ref=coupons)

**All Paid Plans (Including New May 2026 Growth Tiers)**

In May 2026, ScraperAPI introduced two new **Growth plans** — Professional and Advanced — designed for teams that need higher volume without going full Enterprise. Here's the complete picture across all tiers:

| Plan | Monthly Price | Annual Price/mo | API Credits | Concurrent Threads | Geotargeting | Pay-As-You-Go | Purchase |
|---|---|---|---|---|---|---|---|
| **Free** | $0 | $0 | 1,000 | 5 | Limited | ❌ |  [Sign up free](https://www.scraperapi.com/?fp_ref=coupons) |
| **Hobby** | $49 | $44.10 | 100,000 | 20 | US & EU | ❌ |  [Get Hobby](https://www.scraperapi.com/?fp_ref=coupons) |
| **Startup** | $149 | $134.10 | 1,000,000 | 50 | US & EU | ❌ |  [Get Startup](https://www.scraperapi.com/?fp_ref=coupons) |
| **Business** | $299 | $269.10 | 3,000,000 | 100 | Global (50+ countries) | ❌ |  [Get Business](https://www.scraperapi.com/?fp_ref=coupons) |
| **Scaling** | $475 | $427.50 | 5,000,000 | 200 | Global | ✅ |  [Get Scaling](https://www.scraperapi.com/?fp_ref=coupons) |
| **Professional** *(New)* | $975 | — | 10,500,000 | 300 | Global | ✅ |  [Get Professional](https://www.scraperapi.com/?fp_ref=coupons) |
| **Advanced** *(New)* | $1,975 | — | 21,500,000 | 500 | Global | ✅ |  [Get Advanced](https://www.scraperapi.com/?fp_ref=coupons) |
| **Enterprise** | Custom | Custom | 22,000,000+ | 500+ | Global + dedicated | ✅ |  [Contact Sales](https://www.scraperapi.com/?fp_ref=coupons) |

**Key notes:**

- Annual billing saves **10% across all paid plans**
- Professional and Advanced now available directly from the dashboard without contacting sales — a new self-serve option for high-volume teams
- Professional includes a **bonus 250K credits** as a limited-time launch offer; Advanced includes a **bonus 500K credits**
- Pay-As-You-Go overage only activates on Scaling and above — Hobby, Startup, and Business are cut off when credits run out (auto-upgrade is an option)
- Credits **do not roll over** month to month; unused credits expire at the billing cycle end
- Analytics history: 30 days on Hobby; unlimited on Business and above

**Choosing the Right Plan for Async Scraping**

The async scraper is available on all plans — even the free tier. But async scraping is typically used for large-scale, high-success-rate jobs, which means you're usually enabling `render=true`, `premium=true`, or targeting high-cost domains. That multiplier effect is worth calculating upfront.

A quick reality check:

- If you're running 10,000 JS-rendered pages/month: that's 100,000 credits → **Hobby plan** covers it exactly (at $49/month)
- If you're processing 500,000 JS-rendered pages/month: that's 5,000,000 credits → **Scaling plan** at $475/month
- If you're doing SERP scraping at 100,000 queries/month: that's 2,500,000 credits → **Business plan** at $299/month
- If you're running continuous multi-source pipelines at scale: **Professional or Advanced** is the self-serve path; **Enterprise** if you need dedicated infrastructure

---

**Data Retention and Job Limits to Know**

A few async-specific constraints that matter in production:

- **Job lifetime**: Each async job runs until it succeeds or until **24 hours** have passed
- **Result storage**: Results are stored for up to **72 hours** (24 hours guaranteed) — retrieve them before they're deleted
- **Batch size cap**: Up to **50,000 URLs per batch job**; split larger workloads into multiple batches
- **Cost control**: Use the `max_cost` parameter in `apiParams` to prevent a single job from consuming more credits than intended

---

**Real-World Performance: What Sites Work (And What Don't)**

The async scraper is built to handle hard sites, but "hard" has limits. Based on independent benchmarks (Scrapeway, April 2026), here's how ScraperAPI performs by site category:

| Target | Success Rate | Notes |
|---|---|---|
| Zillow | 100% | Excellent |
| Etsy | 99% | Strong |
| Amazon | 98% | Strong; structured data endpoint available |
| LinkedIn | 95% | Works but expensive (30 credits/request) |
| Walmart | 93% | Good |
| Google SERP | ~82–90% | Variable; structured data endpoint available |
| Instagram | 0% | Not supported |
| Twitter/X | 0% | Not supported |
| Booking.com | 0% | Not supported |

The async scraper's biggest wins are on e-commerce and real estate. Social media platforms (Instagram, Twitter/X) return 0% success rates regardless of mode — that's a hard limitation, not an async-solvable problem.

---

**Discount Codes and Ways to Save**

ScraperAPI runs periodic promotional offers and coupon codes. Currently verified codes doing the rounds include `SCRAPE10`, `DATALOVER`, and `ANWAR10`, each offering around 10% off subscription plans. The most reliable way to get a verified discount is via the affiliate link — some partner links carry built-in promotional pricing or trial credit bonuses.

Annual billing is the cleanest guaranteed discount: **10% off every paid plan**, applied automatically when you switch from monthly to yearly billing in the dashboard.

If you're on a large-scale project and none of the self-serve tiers fit cleanly, the Enterprise team can put together custom pricing with dedicated credit volumes and support. 👉 [Start with the free trial — 5,000 credits, no card required](https://www.scraperapi.com/?fp_ref=coupons)

---

**Common Questions About ScraperAPI's Async Scraper**

**Does the async scraper cost more credits than the synchronous API?**

No. The async scraper uses the same credit pricing as the standard API — the same multipliers, the same domain costs. What's different is the *reliability* of the request, not the cost per request.

**Can I use the async scraper without a webhook?**

Yes. You can poll the `statusUrl` endpoint to check job status and retrieve results when they're ready. Webhooks are recommended for production pipelines (no polling loop, push delivery) but aren't required.

**What happens if my async job doesn't succeed within 24 hours?**

The job expires and the data is not returned. You'll need to resubmit. This is rare on supported sites — the async scraper keeps retrying with progressively more advanced methods — but it can happen on sites ScraperAPI doesn't actively support (Booking.com, Instagram, etc.).

**Can I cancel a running async job?**

Yes, there's a cancel endpoint. Be aware that credits may still be charged if the job has already been submitted and started processing.

**Is the async scraper available on the free plan?**

Yes. The free plan's 1,000 monthly credits and 5 concurrent connections apply to async jobs just like synchronous ones.

---

**Putting It All Together**

The ScraperAPI async scraper solves a specific, real problem: high-volume scraping on sites that fight back, without the timeout anxiety and retry management that synchronous scraping at scale requires. Submit jobs, get results — let the infrastructure handle the hard part.

The credit system is the only real gotcha. If you go in knowing that JS rendering costs 10x, premium proxies cost 10x, and combining them stacks non-linearly (up to 75x), you can plan your workload and pick the right plan without surprises. The new May 2026 Growth plans (Professional at $975/month and Advanced at $1,975/month) give high-volume teams a self-serve path that previously required a sales conversation — a genuine improvement for teams that need 10M+ credits monthly but aren't ready for a custom Enterprise deal.

Start with the 7-day free trial, test your actual target sites with both the synchronous and async endpoints, and do the credit math before committing to a paid tier. The free trial exists precisely for this — use it.

👉 [Try ScraperAPI's Async Scraper free — no credit card needed](https://www.scraperapi.com/?fp_ref=coupons)
