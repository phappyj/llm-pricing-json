# LLM API Pricing (JSON) — December 2026

A machine-readable list-price sheet for LLM APIs, kept in one plain JSON file so your code, your
spreadsheet or your agent can read current prices without scraping five vendor pages.

22 LLM API models from OpenAI, Anthropic, Google, DeepSeek and xAI, plus 25 AI subscription plans
and the current image / video generation rates. All prices are in **USD** and, for text models,
**per 1,000,000 tokens** unless stated otherwise.

Prices were checked against each provider's own pricing page on **14 December 2026**
(`lastUpdated` in the JSON). The same data powers the cost calculators on
**[aicostdesk.com](https://aicostdesk.com/)**.

---

## Changed, 14 December 2026

**GPT-6.3 Astra** is OpenAI's flagship from 11 December 2026, at the same **$8.00 in / $40.00 out**
per 1M tokens (cached input $0.40; long context above 272K tokens $16.00 / $60.00). GPT-6.2 Astra
still answers requests, so its row stays at its last published standard rate and its note says it is
the previous generation and that Fast mode is $24 / $120.

Three plan tiers joined the file: **Grok Ultra $200** (50x Plus usage), **Midjourney Mega $120** a
month or $96 annual, and **Runway Max $95** a month or $76 annual. **Lindy Team** is now **$49.99**
for 5,000 credits a seat (was $29.99 for 3,000). The file carries **22 models** and **25 plans**.

Nothing else moved: Claude, Gemini (including 3.8 Flash's scheduled 1 January increase), DeepSeek,
Grok, Copilot, Cursor, Midjourney, Runway, Manus, Devin, Replit, Lovable, Meta Muse and Pickle all
read back at the same list prices. `upcomingChanges` still carries the Gemini 3.8 Flash increase and
the Gemini 4 Argon retirement on 15 December 2026.

---

## Correction, 8 December 2026

No list price moved in the 8 December re-read of the whole set, but two notes were wrong and are fixed: OpenAI's
long-context step applies above **272,000** input tokens (not 200,000), and OpenAI does bill cache writes —
**$2.50** per 1M tokens for a 30-minute cache and **$5.00** for 12 hours. `recentChanges` carries the correction
with the old and new wording.

## Added, 8 December 2026

Three entries joined the file the same day:

| Entry | Price | What it is |
| --- | --- | --- |
| **ChatGPT Pro 500** (plan) | $500 / month | OpenAI's top Pro tier: Ultrafast for GPT-6 Astra and GPT-6.1 Sol, and twice the Pro 100 Work and Codex allowance. |
| **GitHub Copilot Max** (plan) | $100 / month | 20,000 AI credits a month — 10,000 base plus a 10,000 flex allotment, $200 of usage at 1 credit = $0.01 — and priority access to premium models. |
| **Grok Build 0.1** (model) | $1.00 in / $0.20 cached / $2.00 out per 1M | Retired: xAI ended the model on **November 19, 2026**, so the row keeps its last published rate and says so in `note`. Prompts of 200K+ tokens were billed double. |

Prices come from OpenAI's Pro tiers help article, GitHub's usage-based billing documentation and
xAI's release notes. The file now carries **21 models** and **22 plans**.

---

## ✅ Gemini 4 prices doubled on 1 December 2026

**Gemini 4 Carbon and Gemini 4 Argon** left promotional pricing on **1 December 2026**. Both went
from **$2 / $10** to **$4 / $20** per 1M tokens (input / output), and cached input went from
$0.10 to $0.20. The prices in `pricing.json` are the new, post-promotion rates.

| Model | Until 30 Nov 2026 | From 1 Dec 2026 | Change |
| --- | ---: | ---: | --- |
| Gemini 4 Carbon | $2.00 in / $10.00 out | $4.00 in / $20.00 out | ×2 |
| Gemini 4 Argon | $2.00 in / $10.00 out | $4.00 in / $20.00 out | ×2 |

The move is recorded in `pricing.json` under `recentChanges`, with the `before` and `after`
prices, so you can diff it in code instead of trusting a changelog.

Two side effects, if you sized a Gemini 4 pipeline against November's table: both models now cost
more than **Gemini 4 Neon** ($3.00 / $15.00), and **GPT-6.2 Sol** at $2.00 / $10.00 is half the price
for identical volume.

A second hike is already scheduled: **Gemini 3.8 Flash** goes from **$0.75 / $3.75** to
**$1.50 / $7.50** per 1M tokens on **1 January 2027** (`upcomingChanges`).

---

## What's in the file

| File | What it is |
| --- | --- |
| `pricing.json` | The dataset: `models[]`, `plans[]`, `imageModels[]`, `videoModels[]`, `upcomingChanges[]`, `recentChanges[]` |
| `README.md` | This document |
| `LICENSE` | MIT |

Top-level shape of `pricing.json`:

```json
{
  "source": "https://aicostdesk.com",
  "lastUpdated": "2026-12-01",
  "currency": "USD",
  "units": { "models": "USD per 1,000,000 tokens", "plans": "USD per month" },
  "models": [
    {
      "id": "gemini-4-carbon",
      "name": "Gemini 4 Carbon",
      "provider": "Google",
      "tier": "flagship",
      "input": 4.0,
      "cachedInput": 0.2,
      "output": 20.0,
      "contextWindow": null,
      "note": "Standard rate since Dec 1, 2026; the $2 / $10 promotional rate ended Nov 30, 2026.",
      "sourceUrl": "https://ai.google.dev/gemini-api/docs/pricing"
    }
  ],
  "plans": [],
  "imageModels": [],
  "videoModels": [],
  "upcomingChanges": [],
  "recentChanges": []
}
```

Field notes:

- `input`, `cachedInput`, `output` — USD per 1M tokens. `cachedInput` is the discounted rate for
  cache hits (typically 10% of input, but not always — see Anthropic).
- `contextWindow` — total context in tokens where the source states it; `null` where our dataset
  does not track it. Long-context surcharge thresholds live in `note`.
- `tier` — `flagship`, `mid` or `budget`, our grouping, not a vendor term.
- `sourceUrl` — the official page the number came from.
- `plans[].annualMonthlyEquivalent` — monthly price if you pay yearly, or `null` when the vendor
  has no annual option.

---

## Quick start

### curl + jq

```bash
curl -s https://raw.githubusercontent.com/phappyj/llm-pricing-json/main/pricing.json \
  | jq '.models[] | select(.provider == "Google") | {name, input, output}'
```

### JavaScript (Node 18+, browser, Deno)

```js
const res = await fetch(
  "https://raw.githubusercontent.com/phappyj/llm-pricing-json/main/pricing.json"
);
const { models, lastUpdated } = await res.json();

const price = (id) => models.find((m) => m.id === id);

// Monthly cost of 3,000 requests, 900 input + 700 output tokens each, no caching.
function monthlyCost(modelId, requests, inTok, outTok, cacheHitRate = 0) {
  const m = price(modelId);
  const billedIn = inTok * (1 - cacheHitRate);
  const cachedIn = inTok * cacheHitRate;
  return (
    (requests * (billedIn * m.input + cachedIn * m.cachedInput + outTok * m.output)) / 1_000_000
  );
}

console.log(lastUpdated, monthlyCost("gpt-6.2-sol", 3000, 900, 700).toFixed(2)); // "26.40"
```

### Python 3

```python
import json
import urllib.request

URL = "https://raw.githubusercontent.com/phappyj/llm-pricing-json/main/pricing.json"
data = json.load(urllib.request.urlopen(URL))

models = {m["id"]: m for m in data["models"]}
sol = models["gpt-6.2-sol"]

# One chat message: 900 input, 700 output tokens.
per_message = (900 * sol["input"] + 700 * sol["output"]) / 1_000_000
print(data["lastUpdated"], f"${per_message:.4f} per message")  # $0.0088 per message

# Anything with a scheduled price change?
for change in data["upcomingChanges"]:
    print(change["effective"], change["affectedModels"], change["before"], "->", change["after"])
```

Clone it instead if you would rather vendor the data:

```bash
git clone https://github.com/phappyj/llm-pricing-json.git
```

---

## LLM API prices, per 1M tokens (14 December 2026)

Standard, short-context list prices. Cached input is the cache-hit rate where the vendor offers one.

<!-- MODELS -->
| Model | Provider | Tier | Input | Cached input | Output | Long-context / notes |
| --- | --- | --- | ---: | ---: | ---: | --- |
| GPT-6.3 Astra | OpenAI | flagship | $8.00 | $0.40 | $40.00 | OpenAI's flagship since December 11, 2026. Long context (>272K) is $16 / $60 with $0.80 cached input; cache writes $20 (30m) / $40 (12h). |
| GPT-6.2 Astra | OpenAI | flagship | $8.00 | $0.40 | $40.00 | Previous-generation flagship; GPT-6.3 Astra replaced it in the standard table on Dec 11, 2026. Long context (>272K) is $16 / $60; cache writes $10 (30m) / $20 (12h). Fast mode is $24 / $120. |
| GPT-6.2 Sol | OpenAI | mid | $2.00 | $0.10 | $10.00 | Long context (>272K) $4 / $15; cache writes $2.50 (30m) / $5.00 (12h). |
| GPT-6.1 Terra | OpenAI | mid | $1.00 | $0.05 | $5.00 | Long context (>272K) $2 / $7.50. |
| GPT-6 Luna | OpenAI | budget | $0.10 | $0.01 | $0.50 | Cheapest GPT-6 family model; long context (>272K) $0.20 / $0.75. |
| GPT-5.4 mini | OpenAI | budget | $0.75 | $0.075 | $4.50 | Previous-generation mini tier. |
| GPT-5.4 nano | OpenAI | budget | $0.20 | $0.02 | $1.25 | Previous-generation nano tier. |
| Claude Fable 5.2 | Anthropic | flagship | $8.00 | $0.20 | $40.00 | Cache writes $10 (5m) / $16 (1h). |
| Claude Opus 5.5 | Anthropic | flagship | $4.00 | $0.20 | $20.00 | Strong general reasoning at Opus tier; cache writes $5 (5m) / $8 (1h). |
| Claude Sonnet 5.5 | Anthropic | mid | $2.00 | $0.10 | $10.00 | The workhorse tier for coding and production apps; cache writes $2.50 (5m) / $4 (1h). |
| Claude Haiku 5.5 | Anthropic | budget | $0.10 | $0.01 | $0.50 | Rate applies to prompts up to 100K tokens; above that $0.50 / $2.50. |
| Gemini 4 Carbon | Google | flagship | $4.00 | $0.20 | $20.00 | Standard rate since Dec 1, 2026; the $2 / $10 promotional rate ended Nov 30, 2026. Implicit caching only. |
| Gemini 4 Argon | Google | flagship | $4.00 | $0.20 | $20.00 | Retired Dec 15, 2026: requests route to Gemini 4 Carbon at the same $4 / $20. Implicit caching only. |
| Gemini 4 Neon | Google | flagship | $3.00 | $0.15 | $15.00 | 1M-token context, long-decode output; implicit caching only, no cache-write fee. |
| Gemini 4 Hydrogen | Google | mid | $1.50 | $0.075 | $7.50 | Fast, low-cost Gemini 4 tier; implicit caching only, no cache-write fee. |
| Gemini 3.8 Flash | Google | mid | $0.75 | $0.075 | $3.75 | Promotional rate through Dec 31, 2026 — doubles to $1.50 / $7.50 on Jan 1, 2027. |
| Gemini 3.5 Flash-Lite | Google | budget | $0.30 | $0.03 | $2.50 | High-volume lightweight tasks. |
| DeepSeek Flash | DeepSeek | budget | $0.30 | $0.006 | $1.20 | Peak rate. Off-peak (half price): $0.15 / $0.60. Peak is 01:00-04:00 and 06:00-10:00 UTC, Mon-Fri. |
| DeepSeek V4 Pro | DeepSeek | mid | $1.32 | $0.044 | $3.96 | Peak rate. Off-peak (half price): $0.66 / $1.98. Peak is 01:00-04:00 and 06:00-10:00 UTC, Mon-Fri. |
| Grok 4.7 | xAI | flagship | $2.00 | $0.50 | $6.00 | Prompts of 200K+ tokens are billed at $4 / $12. |
| Grok 4.3 | xAI | mid | $1.25 | $0.20 | $2.50 | 1M context; 200K+ prompts at $2.50 / $5. |
| Grok Build 0.1 | xAI | mid | $1.00 | $0.20 | $2.00 | **Retired November 19, 2026**; last published rate. 200K+ prompts were $2 / $0.40 / $4. |

<details>
<summary><strong>Subscription plans, USD / month (25 plans)</strong></summary>

| Plan | Vendor | $/month | Billed annually ($/month eq.) | Includes |
| --- | --- | ---: | ---: | --- |
| ChatGPT Go | OpenAI | $8.00 | — | Entry plan; may show ads. |
| ChatGPT Plus | OpenAI | $20.00 | — | GPT-6.3 models, Codex, deep research. |
| ChatGPT Pro 100 | OpenAI | $100.00 | — | Higher Work and Codex usage. |
| ChatGPT Pro 200 | OpenAI | $200.00 | — | GPT-6.2 Sol Ultrafast in Codex; highest usage short of Pro 500. |
| ChatGPT Pro 500 | OpenAI | $500.00 | — | Ultrafast for GPT-6 Astra and GPT-6.1 Sol, plus twice the Pro 100 Work and Codex allowance. |
| Claude Pro | Anthropic | $20.00 | $17.00 | $17/mo if billed annually ($200 up front). |
| Claude Max | Anthropic | $100.00 | — | 5x Pro usage + $100/mo API credits. |
| Claude Ultra | Anthropic | $200.00 | — | 10x Pro weekly usage, no 5-hour cap, $200/mo API credits. |
| Google AI Plus | Google | $4.99 | — | 2x free usage, 400GB storage. |
| Google AI Pro | Google | $19.99 | $16.67 | $199.99/yr annual option, 5TB storage. |
| Google AI Ultra (5x) | Google | $99.99 | — | 5x Pro usage. |
| GitHub Copilot Pro | GitHub | $10.00 | — | Includes $15/mo in AI credits. |
| GitHub Copilot Pro+ | GitHub | $39.00 | — | Premium models + $70/mo credits. |
| GitHub Copilot Max | GitHub | $100.00 | — | 20,000 AI credits a month ($100 base + $100 flex, $200 of usage) and 2.9x Pro+ usage; priority access to new models. |
| Cursor Plus | Cursor | $8.00 | — | Grok models only on this tier. |
| Cursor Premium | Cursor | $30.00 | — | 4x Plus usage; 3rd-party models at API price. |
| Cursor Super | Cursor | $100.00 | — | 15x Plus usage. |
| Grok Ultra | xAI | $200.00 | — | 50x Plus usage; Grok plans are sold on grok.com/pricing (cursor.com/pricing redirects there). |
| Midjourney Basic | Midjourney | $10.00 | $8.00 | 3.3 fast hours/mo. |
| Midjourney Standard | Midjourney | $30.00 | $24.00 | 15 fast hours + unlimited Relax images. |
| Midjourney Pro | Midjourney | $60.00 | $48.00 | Stealth mode, 30 fast hours. |
| Midjourney Mega | Midjourney | $120.00 | $96.00 | Top tier: unlimited images and video in Relax mode, 60 fast hours. |
| Runway Standard | Runway | $15.00 | $12.00 | 625 credits/mo. |
| Runway Pro | Runway | $35.00 | $28.00 | 2,250 credits/mo. |
| Runway Max | Runway | $95.00 | $76.00 | 9,500 credits/mo, unused credits roll over for one month. |

</details>

<details>
<summary><strong>Image and video generation rates</strong></summary>

Image models, **USD per image** (`variants` holds the option → price map):

| Model | Provider | Options (USD/image) |
| --- | --- | --- |
| GPT Image 2.6 (Sunburst / Flare) | OpenAI | low $0.025 / medium $0.043 / high $0.053 |
| Nano Banana 2.1 (Gemini) | Google | 1K $0.0336 / 2K $0.0504 / 4K $0.113 |
| Nano Banana 2 (Gemini 3.1 Flash Image) | Google | 1K $0.067 / 2K $0.101 / 4K $0.151 |
| Grok Imagine Image 2.0 | xAI | standard $0.04 |
| Grok Imagine Image | xAI | standard $0.02 |

Video models, **USD per second**:

| Model | Provider | USD/second |
| --- | --- | ---: |
| Grok Imagine Video 1.5 Lite | xAI | $0.02 |
| Grok Imagine Video 1.5 | xAI | $0.08 |
| Gemini Omni 1.2 Flash (720p) | Google | $0.07 |

</details>

---

## How we price a token (and what this file does not include)

Monthly cost for a chat-style workload:

```
monthly = R × [ (I × (1 − c) × P_in + I × c × P_cache + O × P_out) / 1,000,000 ]
```

`R` requests per month, `I` input and `O` output tokens per request, `c` the share of input that
hits the cache, `P_in` / `P_cache` / `P_out` from `pricing.json`.

What these numbers deliberately leave out:

- **Long-context surcharges.** Several vendors double the rate above a threshold (200K tokens on
  some OpenAI and xAI models, 100K on Claude Haiku 5.5). The prices above are the standard tier;
  the threshold and the surcharge rate are in each model's `note`.
- **Batch / off-peak discounts.** DeepSeek prices here are peak rates, with the off-peak rate in
  the note. Vendor batch APIs are not tracked.
- **Tool calls, storage, fine-tuning and egress.** Only token pricing is in the file.
- **Taxes and regional pricing.** USD list prices only.

## Related tools on aicostdesk.com

- **[Interactive LLM API cost calculator](https://aicostdesk.com/llm-api-calculator)** — requests,
  tokens, cache hit rate → monthly bill, side by side across all 22 models.
- **[Subscription vs API](https://aicostdesk.com/subscription-vs-api)** — when a $20 or $200 plan
  beats metered API pricing for your volume.
- **[Model comparisons](https://aicostdesk.com/compare/)** — head-to-head pages for 30+ pairs,
  including ChatGPT Plus vs API cost.
- **[AI workflow budget estimator](https://aicostdesk.com/ai-workflow-estimator)** — cost a whole
  content or coding workflow, not just one model.
- **[aicostdesk.com](https://aicostdesk.com/)** — the hub, plus a subscription vs API break-even
  calculator.

## Corrections

Vendors change prices, and a missed change makes this file wrong. If a number here disagrees with
the provider's own page, open an issue with the model id, the price you see, and the URL — or the
same page it came from. Please include the date you checked it.

## License

MIT — see [LICENSE](LICENSE). The data is collected from public vendor pricing pages; the vendors
own their pricing, this repository only keeps a snapshot of it. Not affiliated with OpenAI,
Anthropic, Google, DeepSeek, xAI or any plan vendor listed above.
