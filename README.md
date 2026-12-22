# simba-calc-open-data

Machine-readable reference data behind the Simba Calc calculators: LLM API list prices, workflow-automation plan prices, and Korea's 2026 → 2027 payroll insurance rates including the 2027 freelancer withholding rate.

Every value here was transcribed from a vendor pricing page or a statute on the date recorded in the file. Figures that are not yet promulgated are marked as such instead of being presented as final.

## Live demos

| Site | What it does |
|---|---|
| <https://calc.simbacalc.com/> | Simba Calc — Korean salary & 4 major insurances (`#salary`), AI API token cost (`#ai`), n8n vs Make vs Zapier (`#auto`), plus loan, capital-gains, acquisition-tax and pre-sale interest calculators |
| <https://tools.simbacalc.com/> | SimbaTools — browser-only import duty & landed cost (2026 de minimis rules), invoice PDF, image converter |
| <https://simba-ai-insights.blogspot.com/> | Notes on the numbers: AI tool pricing, automation costs and where the data comes from |

## Contents

| File | Dataset | Prices / rates read on | Basis |
|---|---|---|---|
| `data/ai-api-pricing-2026.json` | 12 LLM API models from OpenAI, Anthropic and Google | 2026-12-16 | Official vendor pricing pages |
| `data/automation-pricing-2026.json` | n8n Cloud, Make and Zapier plans and billing rules | 2026-12-22 | n8n.io/pricing, make.com/en/pricing, zapier.com/pricing |
| `data/korea-4ins-2027.json` | Korea's four major insurances for 2026 vs 2027, caps and floors, minimum wage, freelancer withholding | 2026-12-22 13:00 KST | Statutes, notices and official committee results (listed under `sources` in the file) |

All files are UTF-8 JSON. `version` equals the `as_of` date in `YYYY-MM-DD` form.

---

## `data/ai-api-pricing-2026.json`

Standard (non-batch) list prices in USD per 1,000,000 tokens. Prices were read from the official OpenAI, Anthropic and Google pricing pages on 2026-12-16.

| Model | Provider | Tier* | Input $/1M | Cached input $/1M | Output $/1M |
|---|---|---|---:|---:|---:|
| GPT-6.3 Astra | OpenAI | Frontier | 8.00 | 0.400 | 40.00 |
| GPT-6.2 Sol | OpenAI | Tier 2 | 2.00 | 0.100 | 10.00 |
| GPT-6.1 Terra | OpenAI | Tier 3 | 1.00 | 0.050 | 5.00 |
| GPT-6 Luna | OpenAI | Economy | 0.10 | 0.010 | 0.50 |
| Claude Fable 5.2 | Anthropic | Frontier | 8.00 | 0.200 | 40.00 |
| Claude Opus 5.5 | Anthropic | Tier 2 | 4.00 | 0.200 | 20.00 |
| Claude Sonnet 5.5 | Anthropic | Tier 3 | 2.00 | 0.100 | 10.00 |
| Claude Haiku 5.5 | Anthropic | Economy | 0.10 | 0.010 | 0.50 |
| Gemini 4 Carbon | Google | Frontier | 4.00 | 0.200 | 20.00 |
| Gemini 4 Neon | Google | Tier 2 | 3.00 | 0.150 | 15.00 |
| Gemini 4 Hydrogen | Google | Tier 3 | 1.50 | 0.075 | 7.50 |
| Gemini 3.5 Flash-Lite | Google | Economy | 0.30 | 0.030 | 2.50 |

\* Tier is Simba Calc's own grouping, not a vendor tier name.

**Billing model**

```
monthly_usd = ( input_tokens  × (1 − cache_hit_rate) × input_per_million
              + input_tokens  × cache_hit_rate      × cached_input_per_million
              + output_tokens                         × output_per_million ) / 1,000,000
              × 0.5  (only when the Batch API is used)
```

- Batch input and output are 50% off the standard rates for every model listed.
- Cache-hit rate is the share of input tokens read from cache. Cache writes are not modelled.
- Claude Haiku 5.5 charges $0.10 / $0.50 only up to 100k-token prompts.
- Claude 4.7 and later tokenize the same text into roughly 30% more tokens than earlier models.
- Announced changes (in `announced_changes`): Gemini 3.8 Flash doubles to $1.50 / $7.50 on 2027-01-01; Gemini 4 cache writes cost 1.25× the input rate from 2027-01-12.

**Fields**

| Field | Type | Meaning |
|---|---|---|
| `models[].id` | string | Stable key used by the calculator (`astra`, `sol`, …) |
| `models[].provider` | string | `OpenAI`, `Anthropic` or `Google` |
| `models[].tier` | string | Simba Calc grouping (`Frontier`, `Tier 2`, `Tier 3`, `Economy`) |
| `models[].model` | string | Model name as shown on the vendor pricing page |
| `models[].input_per_million` | number | USD per 1M input tokens |
| `models[].cached_input_per_million` | number | USD per 1M cached input tokens |
| `models[].output_per_million` | number | USD per 1M output tokens |

**Example — monthly cost of one model (Node.js)**

```js
const data = require('./data/ai-api-pricing-2026.json');
const m = data.models.find(x => x.id === 'sonnet55'); // Claude Sonnet 5.5

const inputTokens = 50_000_000;
const outputTokens = 12_000_000;
const cacheHit = 0.70;

const monthly = (
  inputTokens * (1 - cacheHit) * m.input_per_million +
  inputTokens * cacheHit * m.cached_input_per_million +
  outputTokens * m.output_per_million
) / 1e6;

console.log(monthly.toFixed(2)); // 153.50 (batch: 76.75)
```

---

## `data/automation-pricing-2026.json`

Plan prices read on 2026-12-22. All figures are **annual billing shown as a monthly equivalent**; the monthly-billing price is included where the vendor publishes one. n8n bills in EUR, Make and Zapier in USD. The reference conversion used by the calculator is **€1 = $1.05**.

**How each platform counts usage**

| Platform | Billing unit | What counts |
|---|---|---|
| n8n | execution | 1 execution per whole workflow run; steps and users are not metered |
| Make | credit | 1 credit per module action, trigger module included; routers and error handlers are free |
| Zapier | task | 1 task per successful action step; triggers, filters, paths, delays and formatter steps are free |

A 10-step run therefore costs 1 execution on n8n, 10 credits on Make and 9 tasks on Zapier.

**n8n Cloud** (`EUR`)

| Plan | Annual / mo | Monthly | Included | Overage |
|---|---:|---:|---:|---:|
| Starter | €20 | €24 | 2,500 executions | — |
| Pro | €50 | €60 | 10,000 executions | — |
| Pro 50K | €120.83 | €145 | 50,000 executions | €2 per 1,000 |
| Business | €667 | €800 | 40,000 executions | self-hosted only |

n8n Community Edition is free to self-host (unmetered executions, unlimited workflows and users); server cost is separate and not included.

**Make** (`USD`)

| Plan | Annual / mo | Monthly | Included credits | Overage per 1,000 credits |
|---|---:|---:|---:|---:|
| Free | $0 | $0 | 1,000 | — |
| Core | $12 | $16 | 10,000 | $1.20 |
| Pro | $21 | $28 | 10,000 | $2.10 |
| Teams | $38 | $51 | 10,000 | $3.80 |

The calculator uses Core up to 300,000 credits (base + $1.20 per extra 1,000), then Pro. Make switched from operations to credits on 2026-08-27.

**Zapier** (`USD`)

| Plan | Annual / mo | Monthly | Included tasks | Notes |
|---|---:|---:|---:|---|
| Free | $0 | $0 | 100 | 2-step Zaps |
| Professional | $19.99 | $29.99 | 750 | 17 task tiers up to 2,000,000 tasks (see `professional_tiers`) |
| Professional 10,000 | $129 | $193.50 | 10,000 | |
| Professional 50,000 | $289 | $433.50 | 50,000 | |
| Team | $69 | $103.50 | 2,000 | 25 seats |

`professional_tiers` lists every tier the calculator selects from (750 → $19.99 … 10,000 → $129 … 50,000 → $289 … 2,000,000 → $3,389). Zapier's pay-per-task overage is on by default at 1.25× the annual base rate (2.5× monthly) and hard-stops at 3× the allowance.

**Worked example — 10-step workflow, annual billing**

| Runs / month | n8n Cloud | Make Core | Zapier Professional |
|---:|---|---|---|
| 1,000 | €20 (~$21, Starter) | $12 | $129 (10,000-task tier) |
| 5,000 | €50 (~$52.50, Pro) | ~$60 (50,000 credits) | $289 (50,000-task tier) |
| 10,000 | €50 (Pro) | $120 (100,000 credits) | $489 (100,000-task tier) |

**Example — read plan prices (Python)**

```python
import json

with open("data/automation-pricing-2026.json", encoding="utf-8") as f:
    data = json.load(f)

for plan in data["platforms"]["n8n"]["plans"]:
    print(plan["plan"], plan["annual_monthly"], "EUR/mo")
# Starter 20 EUR/mo
# Pro 50 EUR/mo
# Pro 50K 120.83 EUR/mo
# Business 667 EUR/mo
```

---

## `data/korea-4ins-2027.json`

Rates as of **2026-12-22 13:00 KST**. Korea's four major social insurances are in transition for 2027: the national pension rate is enacted, the long-term care rate passed the Cabinet but awaits publication of the enforcement decree, and the employment insurance amendment is still a proposal.

**Employee contribution rates**

| Contribution | 2026 | 2027 | Status | Basis |
|---|---:|---:|---|---|
| National pension (국민연금) | 4.75% | 5.00% | `confirmed` | Standard monthly income, clamped to floor/ceiling |
| Health insurance (건강보험) | 3.595% | 3.595% | `confirmed` (frozen) | Monthly salary; total rate stays 7.19% |
| Long-term care (장기요양) | 13.14% | 13.90% | `pending_promulgation` | % of the employee's **health insurance premium** (= 0.4724% → 0.4997% of salary) |
| Employment insurance, unemployment (고용보험) | 0.90% | 0.90% | `proposed` | Monthly salary; amendment to 1.00% awaits promulgation |

Employer shares are in `employer_rates_percent`: national pension 4.75% → 5.00%, health insurance 3.595% → 3.595%, employment insurance 0.90% (1.00% proposed). Combined rates are in `total_rates_percent` (national pension 9.50% → 10.00%, health insurance 7.19% → 7.19%, long-term care 0.9448% → 0.9994% of salary, unemployment insurance 1.80% → 1.80% with 2.00% proposed).

**Floor and ceiling values**

| Item | Value (KRW) | Period / note |
|---|---:|---|
| National pension standard monthly income — floor | 410,000 | 2026-07 to 2027-06, 보건복지부고시 제2026-31호 |
| National pension standard monthly income — ceiling | 6,590,000 | Same notice; monthly income truncated to the nearest 1,000 KRW |
| Health insurance premium — floor | 10,080 | 2026 notice; 2027 notice not yet published, carried forward |
| Health insurance premium — ceiling | 4,591,740 | Same |

The July 2027 national pension floor/ceiling had not been announced on 2026-12-22; the calculator carries the current values forward.

**2027 minimum wage**

| Item | 2026 | 2027 |
|---|---:|---:|
| Hourly | 10,320 KRW | 10,700 KRW |
| Daily (8 hours) | 82,560 KRW | 85,600 KRW |
| Monthly (209 hours) | 2,156,880 KRW | 2,236,300 KRW |

Source: 고용노동부고시 제2026-60호 (2026-08-05), effective 2027-01-01.

### Freelancer withholding (인적용역 사업소득)

| Item | 2026 | 2027 |
|---|---:|---:|
| Income tax withheld | 3.00% | 2.00% |
| Local income tax (10% of income tax) | 0.30% | 0.20% |
| **Total withheld from payment** | **3.30%** | **2.20%** |

- **Law:** 소득세법 일부개정법률, **법률 제22151호**, promulgated **2026-12-22**, effective **2027-01-01** (제129조 제1항 제3호, 부칙 제16조).
- **Timing:** applies by **payment date**. Work finished in December 2026 but paid on or after 2027-01-01 is withheld at 2.20%.
- **Unchanged at 3.3%:** 의료보건 용역, 보험모집인, 방문판매원·후원방문판매원, 음료품 계약배달 판매원.
- **Not a tax cut:** withholding is a prepayment; the final tax is settled in the May 2028 comprehensive income tax return, so a smaller withholding also means a smaller refund.

| Gross payment (KRW) | Withheld 2026 (3.3%) | Withheld 2027 (2.2%) | Increase in hand |
|---:|---:|---:|---:|
| 1,000,000 | 33,000 | 22,000 | +11,000 |
| 3,000,000 | 99,000 | 66,000 | +33,000 |
| 5,000,000 | 165,000 | 110,000 | +55,000 |
| 10,000,000 | 330,000 | 220,000 | +110,000 |
| 36,000,000 / year | 1,188,000 | 792,000 | +396,000 |

Rounding: withholding is truncated below 10 KRW (the calculator and the Excel template use `ROUNDDOWN(amount × rate, -1)`).

### Worked check — 3,000,000 KRW/month, no meal allowance, 1 dependant

| Item | 2026 | 2027 (employment insurance still 0.90%) |
|---|---:|---:|
| National pension | 142,500 | 150,000 |
| Health insurance | 107,850 | 107,850 |
| Long-term care | 14,171 | 14,991 |
| Employment insurance | 27,000 | 27,000 |
| Income tax (simplified table) | 74,350 | 74,350 |
| Local income tax | 7,430 | 7,430 |
| **Total deduction** | **373,301** | **381,621** |
| **Net pay** | **2,626,699** | **2,618,379** |
| Increase in monthly deduction | | **+8,320** |

Amounts are truncated to the won, matching the calculator. An employer or insurer that rounds to 10 KRW will differ by a few won (for example, 4-insurance-only totals of 291,520 → 299,840 in the 10-KRW convention).

With a 200,000 KRW non-taxable meal allowance and 1 dependant, the same 3,000,000 KRW salary gives a 2026 deduction of 334,566 KRW and a 2027 deduction of 342,331 KRW (+7,765 KRW/month).

### Status labels

| Value | Meaning |
|---|---|
| `confirmed` | Enacted and published (확정) |
| `pending_promulgation` | Voted / passed Cabinet; enforcement decree not yet promulgated (의결·국무회의 통과, 공포 대기) |
| `proposed` | Amendment pre-announced; not promulgated (개정안·공포 전) |
| `carried_forward` | No 2027 notice yet; 2026 value assumed unchanged (현행 유지 가정) |

### What is not in this JSON

The Korean simplified withholding table (근로소득 간이세액표, 국세청, 2026-03-01 시행, 647 monthly-pay brackets × 1–5 dependants, plus the above-10M formulas) is applied by the calculator at <https://calc.simbacalc.com/#salary>. It is not reproduced in this JSON.

### Example — read the 2027 freelancer rate (Python)

```python
import json

with open("data/korea-4ins-2027.json", encoding="utf-8") as f:
    d = json.load(f)

fw = d["freelancer_withholding"]
print(fw["law"]["law_number"])                                   # 법률 제22151호
print(fw["rates_percent"]["2026"]["total"], "->",
      fw["rates_percent"]["2027"]["total"])                      # 3.3 -> 2.2
```

---

## Limitations

- **AI API prices** are standard list prices read on 2026-12-16; cache writes, taxes and negotiated discounts are excluded. Two Google changes are already announced for January 2027 (see `announced_changes`). Re-check vendor pages before committing to a budget.
- **Automation prices** are annual-billing monthly equivalents. n8n's EUR prices are converted at a fixed €1 = $1.05. Make's extra-credit cost is estimated from the published per-1,000 rate and volume discounts can be lower. Self-hosted server costs, seats and add-ons are excluded.
- **Korean rates** are a snapshot at 2026-12-22 13:00 KST. Rows marked `pending_promulgation` or `proposed` can change when the enforcement decree is published. The 2027 simplified withholding table was assumed unchanged until the 2027 table is published, and child tax credits for children aged 8–20 are not reflected.
- Nothing here is tax, legal, or accounting advice.

## Updates

- Each file carries `version` and `as_of`. Update both when values change.
- Sources and read dates are recorded in each file (`sources`) and on the live pages.
- When a vendor changes a price or a decree is promulgated, the match is: JSON file first, then the calculator and the Excel template.

## License

MIT — see [LICENSE](LICENSE). If you use this data, cite Simba Calc (<https://calc.simbacalc.com/>).

Contact: cypark1122@hotmail.com
