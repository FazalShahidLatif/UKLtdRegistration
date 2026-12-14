# UK Ltd Registration — Organic Traffic, Ranking & Competitor Audit

**Date:** 14 December 2026  
**Site:** https://ukltdregistration.com  
**Data exported:** 13–14 December 2026  
**Scope:** Google Search Console (full year, 28 days, 7 days, 24 hours), rank tracker (288 rows / 257 keywords / 21 URLs), competitor export (107 domains).

## Data files used

- `ukltdregistration.com-Performance-on-Search-2026-11-21.zip` — full year 20 Nov 2025 to 19 Nov 2026; 1,000 queries / 184 pages.
- `ukltdregistration.com-Performance-on-Search-2026-12-14 (1).zip` — 28 days 14 Nov to 11 Dec 2026; 1,000 queries / 108 pages.
- `ukltdregistration.com-Performance-on-Search-2026-12-14.zip` — 7 days 5–11 Dec 2026; 1,000 queries / 86 pages.
- `ukltdregistration.com-Performance-on-Search-2026-12-14 (2).zip` — hourly 13 Dec 04:00 to 14 Dec 03:00; 810 queries / 54 pages. Partial/incomplete; not used for trend.
- `ukltdregistration.com-organic.Positions-uk-20261213-2026-12-14T01_21_08Z.csv` — 288 rows, 257 unique keywords, 21 URLs, timestamps 26 Sep to 13 Dec 2026.
- `ukltdregistration.com-organic.Competitors-uk-20261213-2026-12-14T01_23_38Z.csv` — 107 competitor rows, aggregate domain-level data.

## Method and limits

- The **Chart** file is used for totals because it covers every day. The **Queries** and **Pages** files are top-N exports (1,000 queries / 108, 86 or 184 pages), so their row sums can differ from the Chart. Use the Chart for totals and the exports for distribution.
- The **Positions** file is a rank-tracker sample, not a complete keyword list. Some keyword difficulty (KD) and CPC values are 0, meaning missing data; treat those as “verify before prioritizing.”
- The **Competitor** file is aggregate domain-level data. Its `Common Keywords` column is only 1–2 for every competitor, so it is **not** a true keyword-overlap report. It shows competitor scale/type, not exact shared keywords.
- The GSC query export has no URL column. Page-to-query mapping in this report is inferred from the site structure and the Positions file; the Pages export is the source of truth for page impressions/clicks.
- This audit covers organic traffic, impressions, clicks, CTR, positions and competitor scale. It does **not** include conversion, revenue or lead-value data.

---

## 1. Executive summary

1. **The site is not losing traffic broadly; it has a click-concentration and CTR problem.** The current 28-day period (14 Nov–11 Dec 2026) has **309 clicks / 61,699 impressions / 0.50% CTR**. The last 7 days (5–11 Dec) has **72 / 14,589 / 0.49%**. The full year has **281 / 130,660 / 0.22%**. The last week is slightly weaker than the middle two weeks (0.494% vs 0.575% and 0.650%), but the 28-day CTR is essentially stable versus the prior 21 days (0.503%). The problem is structural, not a broad traffic collapse.
2. **Clicks are extremely concentrated.** The top page has **253 clicks**; the top two pages have **290**; the top three **305**; the top five **309**. Against the Chart total of 309, that is 81.9% / 93.9% / 98.7% / 100%. Against the page-export click total of 317, it is 79.8% / 91.5% / 96.2% / 97.5%. `blog/set-up-limited-company-online` has 253 clicks at 9,824 impressions and 2.58% CTR. The homepage has 37 clicks / 1,336 impressions / 2.77%. `blog/cheap-company-formation` has 15 / 231 / 6.49%. Every other page has 2 clicks or fewer.
3. **Most pages and queries get impressions but no clicks.** 95 of 108 page rows have zero clicks; those rows carry 22,187 impressions (35.0% of the page-export total). 17 zero-click pages with at least 100 impressions carry **20,542 impressions**. On the query side, 978 of 1,000 rows have zero clicks and carry 45,515 impressions (94.8%); 74 zero-click queries with at least 100 impressions carry **17,534 impressions**.
4. **The click engine is the “free” long-tail cluster, not the money terms.** The top 10 queries produce 214 of 288 clicks (74.3%); the top 20 produce 286 of 288 (99.3%). Examples: “free company formation uk” 27 clicks / 50 impressions / 54.0% CTR; “free uk company registration” 23 / 53 / 43.4%; “free ltd company registration” 23 / 45 / 51.1%; “free company formation” 22 / 51 / 43.1%. These are low-volume, high-intent-to-click long-tail terms.
5. **The high-volume head terms are zero-click.** The largest zero-click queries are: “register a company” 1,037 impressions / 0 clicks / 75.9; “company registration uk” 922 / 0 / 66.6; “set up a limited company online” 664 / 0 / 45.5; “company formation agents” 641 / 0 / 34.3; “company registration” 510 / 0 / 59.4; “company formation uk” 479 / 0 / 35.7; “register a limited company” 394 / 0 / 68.6; “strike off company” 376 / 0 / 41.0. These are the money terms; they generate impressions but no clicks.
6. **The main service/conversion pages are underclicked.** `/register-a-limited-company-uk` has 13,726 impressions / 1 click / 72.0; `/services/banking` 13,867 / 2 / 44.5; `/services/virtual-office` 1,187 / 1 / 74.1; `/blog/closing-uk-company-guide` 8,993 / 0 / 33.0; `/blog/best-uk-business-bank-accounts-non-residents-2026` 6,288 / 0 / 35.8. The educational guide `/blog/set-up-limited-company-online` is the only high-CTR page at 2.58%. The site is getting clicks from the guide, not from the pages that closer to a formation decision.
7. **The full-year data adds high-position zero-click queries.** “Form UK Ltd company from Pakistan for e-commerce” has 4,242 impressions / 0 clicks / 6.5; “UK VAT registration threshold 2026” 1,330 / 0 / 9.4; “UK SIC code for forex trading own capital” 1,017 / 0 / 8.8; “LLC formation news” 1,014 / 0 / 10.2. These are not only low-position problems: the site ranks 6–11 and still gets no clicks, which points to snippet/intent/content mismatches.
8. **Competitor scale is mixed; the site is narrower than broad competitors.** Ten direct competitors (relevance 0.05+) track 7–735 organic keywords and 1–289 organic traffic. Broad competitors track 520–2,930 keywords and 71–5,752 traffic. The site tracks 257 keywords / 21 URLs. The competitor export’s “Common Keywords” is only 1–2 for every row, so it cannot support exact keyword-gap claims; use it for scale/type.
9. **There are 90 tracked keyword opportunities:** 14 Tier 1 quick wins, 2 priority high-volume terms, 57 content/link opportunities, and 17 head-term/authority targets. The top high-volume opportunities include “vat threshold 2026” (6,600 / 52 / KD 22), “llc company registration” (3,600 / 36 / KD 26), “check company name availability uk” (1,600 / 45 / KD 29), and “dissolved company” (880 / 59 / KD 16).
10. **The prize is real.** If the 17 zero-click pages with at least 100 impressions achieved just 1% CTR, they would add about **205 clicks**; at 2% they would add about **411** — more than doubling the 28-day total. The first fixes are not new content everywhere; they are fixing the pages that already have impressions and zero clicks.

---

## 2. Data windows and trends

| Window | Clicks | Impressions | CTR | What it shows |
|---|---:|---:|---:|---|
| Full year: 20 Nov 2025 – 19 Nov 2026 | 281 | 130,660 | 0.22% | Long-run baseline; the site was very low in early Nov 2026. |
| Current 28 days: 14 Nov – 11 Dec 2026 | 309 | 61,699 | 0.50% | Best 28-day period in the data; strong mid-week lift, one zero day (6 Dec) and a low 11 Dec (4 clicks / 2,550 impressions / 0.16%). |
| Prior 21 days: 14 Nov – 4 Dec 2026 | 237 | 47,110 | 0.503% | Essentially the same CTR as the full 28 days. |
| Last 7 days: 5–11 Dec 2026 | 72 | 14,589 | 0.494% | Slightly lower CTR than the prior two weeks; 78% of clicks from the set-up page. |
| Prior 28 days: 17 Oct – 10 Nov 2026 | 27 | 17,852 | 0.151% | Very low period before the mid-Nov lift. |
| 28 days ending 19 Nov 2026 | 63 | 29,958 | 0.210% | The site was still low at the end of Nov. |
| Last 7 days: 13–19 Nov 2026 | 40 | 16,058 | 0.249% | Early improvement. |
| Prior 7 days: 6–12 Nov 2026 | 5 | 4,055 | 0.123% | The low point. |

**Current 28-day weeks (14 Nov–11 Dec):**

| Week | Clicks | Impressions | CTR |
|---|---:|---:|---:|
| 14–20 Nov | 54 | 17,205 | 0.314% |
| 21–27 Nov | 96 | 14,770 | 0.650% |
| 28 Nov–4 Dec | 87 | 15,135 | 0.575% |
| 5–11 Dec | 72 | 14,589 | 0.494% |
| **Total** | **309** | **61,699** | **0.501%** |

**Read:** The site had a very low early-Nov period (5 clicks / 0.123% in the prior 7 days), improved to 40 clicks / 0.249% by 13–19 Nov, then reached 309 clicks / 0.50% over the current 28 days. The current 28-day is the strongest in the data. The last week is 25% below the prior week in clicks and 14% below the prior week in CTR; 6 Dec had 0 clicks / 2,084 impressions, and 11 Dec had 4 clicks / 2,550 impressions / 0.16%. That is a mild recent dip, not a long collapse. The bigger issue is that the high-impression pages are not converting impressions into clicks.

---

## 3. Where the clicks and impressions are

### 3.1 Page concentration — current 28 days

| Page | Clicks | Impressions | CTR | Position |
|---|---:|---:|---:|---:|
| `/blog/set-up-limited-company-online` | 253 | 9,824 | 2.58% | 37.5 |
| `/` homepage | 37 | 1,336 | 2.77% | 41.5 |
| `/blog/cheap-company-formation` | 15 | 231 | 6.49% | 55.4 |
| `/services/banking` | 2 | 13,867 | 0.01% | 44.5 |
| `/blog/tide-business-account-uk-ltd-non-resident-review-2026` | 2 | 703 | 0.28% | 11.2 |
| `/register-a-limited-company-uk` | 1 | 13,726 | 0.01% | 72.0 |
| `/services/virtual-office` | 1 | 1,187 | 0.08% | 74.1 |
| `/blog/best-uk-business-bank-accounts-for-high-risk-importers-2026` | 1 | 126 | 0.79% | 9.4 |
| `/success-stories` | 1 | 83 | 1.20% | 16.8 |
| `/blog/sic-code-forex-trading-own-capital` | 1 | 59 | 1.69% | 4.7 |
| `/blog/forex-review-uk-business-account` | 1 | 14 | 7.14% | 19.4 |
| `/blog/dhaka-garment-manufacturers-uk-market` | 1 | 3 | 33.33% | 8.3 |
| `/blog/non-resident-uk-company-formation-checklist` | 1 | 1 | 100.00% | 17.0 |

Then the zero-click pages:

| Page | Clicks | Impressions | CTR | Position |
|---|---:|---:|---:|---:|
| `/blog/closing-uk-company-guide` | 0 | 8,993 | 0.00% | 33.0 |
| `/blog/best-uk-business-bank-accounts-non-residents-2026` | 0 | 6,288 | 0.00% | 35.8 |
| `/blog/limited-company-formation-guide` | 0 | 1,009 | 0.00% | 65.5 |
| `/blog/uk-company-directors-rights-duties-responsibilities` | 0 | 929 | 0.00% | 47.3 |
| `/blog/companies-house-vs-formation-agent-uk-2026` | 0 | 694 | 0.00% | 41.3 |
| `/blog/business-banking-uk-ltd-non-residents` | 0 | 513 | 0.00% | 52.1 |
| `/uk-ltd-formation-for-non-residents` | 0 | 510 | 0.00% | 64.2 |
| `/blog/scotland-uk-ltd-formation` | 0 | 299 | 0.00% | 77.5 |
| `/blog/vat-registration-threshold-uk-2026` | 0 | 240 | 0.00% | 42.8 |
| `/blog/uk-vs-llc` | 0 | 212 | 0.00% | 15.8 |
| `/blog/form-uk-ltd-company-from-pakistan-for-ecommerce` | 0 | 137 | 0.00% | 13.2 |
| `/blog/how-to-register-uk-company-from-usa-complete-step-by-step-guide-2026` | 0 | 137 | 0.00% | 48.7 |
| `/blog/uk-company-name-rules-2026` | 0 | 125 | 0.00% | 27.9 |
| `/blog/dissolution-of-company-meaning` | 0 | 119 | 0.00% | 56.1 |
| `/blog/company-secretary-role-uk` | 0 | 118 | 0.00% | 40.9 |
| `/blog/us-citizens-uk-company-formation` | 0 | 115 | 0.00% | 47.8 |
| `/blog/birmingham-uk-ltd-formation` | 0 | 104 | 0.00% | 80.6 |

**Totals and concentration:** The page export has 108 rows summing to 317 clicks / 63,347 impressions. The Chart total is 309 / 61,699. The top 1 page is 79.8% of the page-export click total; top 2 91.5%; top 3 96.2%; top 5 97.5%; top 10 99.1%. 95 of 108 page rows are zero-click, carrying 22,187 impressions (35.0%). The 17 zero-click pages with at least 100 impressions carry 20,542 impressions.

**What this means:** The site has one high-performing guide and a long tail of pages that rank but do not get clicks. The homepage and cheapest page are small but high-CTR. The largest impression pages — banking (13,867), register (13,726), closing (8,993), best bank (6,288) — have 2, 1, 0 and 0 clicks respectively. The set-up page is the exception.

### 3.2 Query concentration — current 28 days

**Top clicks (free long-tail cluster):**

| Query | Clicks | Impressions | CTR | Position |
|---|---:|---:|---:|---:|
| free company formation uk | 27 | 50 | 54.00% | 27.8 |
| free uk company registration | 23 | 53 | 43.40% | 20.0 |
| free ltd company registration | 23 | 45 | 51.11% | 32.7 |
| company formation free | 23 | 43 | 53.49% | 11.9 |
| free company formation | 22 | 51 | 43.14% | 33.1 |
| free companies house registration | 21 | 33 | 63.64% | 20.4 |
| ltd company formation free | 20 | 32 | 62.50% | 27.4 |
| free limited company registration | 20 | 25 | 80.00% | 24.9 |
| register company for free | 18 | 34 | 52.94% | 21.6 |
| free limited company formation | 17 | 43 | 39.53% | 25.7 |
| free uk company formation | 17 | 35 | 48.57% | 17.1 |
| free company formation online | 16 | 30 | 53.33% | 13.8 |
| free ltd company formation | 16 | 29 | 55.17% | 23.7 |
| ltd company formation | 12 | 37 | 32.43% | 41.3 |

The top 10 queries are 214 of 288 clicks (74.3%); the top 20 are 286 of 288 (99.3%). The click engine is a small set of “free” long-tail terms.

**Largest zero-click queries:**

| Query | Impressions | Clicks | Position |
|---|---:|---:|---:|
| register a company | 1,037 | 0 | 75.9 |
| company registration uk | 922 | 0 | 66.6 |
| set up a limited company online | 664 | 0 | 45.5 |
| company formation agents | 641 | 0 | 34.3 |
| company registration | 510 | 0 | 59.4 |
| company formation uk | 479 | 0 | 35.7 |
| register a limited company | 394 | 0 | 68.6 |
| strike off company | 376 | 0 | 41.0 |
| limited company formation | 362 | 0 | 71.9 |
| formation company | 356 | 0 | 62.7 |
| company registration in uk | 354 | 0 | 69.2 |
| limited company registration | 336 | 0 | 72.5 |
| formation company uk | 329 | 0 | 55.6 |
| the company formation | 322 | 0 | 61.5 |
| register ltd company | 297 | 0 | 72.2 |
| register a company uk | 294 | 0 | 75.9 |
| uk company formation service | 292 | 0 | 52.6 |
| register limited company | 292 | 0 | 70.4 |
| company registration united kingdom | 286 | 0 | 72.2 |
| new company registration | 283 | 0 | 64.8 |
| register as a limited company | 278 | 0 | 75.2 |
| companies formation uk | 275 | 0 | 41.8 |
| registration of company | 271 | 0 | 73.6 |
| international business bank account uk | 265 | 0 | 72.2 |
| closing a company | 250 | 0 | 37.8 |

There are 74 zero-click queries with at least 100 impressions, carrying 17,534 impressions. The list is dominated by registration/head terms and one closing term. The query export has no URL column; the Positions file shows these terms mapping mostly to `/register-a-limited-company-uk`, `/blog/set-up-limited-company-online`, and `/blog/closing-uk-company-guide`.

### 3.3 7-day and full-year views

**Last 7 days (5–11 Dec):** 72 clicks / 14,589 impressions / 0.494%. The set-up page has 56 clicks / 1,747 impressions / 3.21% / 31.4; homepage 7 / 303 / 2.31% / 40.2; cheapest page 10 / 77 / 12.99% / 49.3. Zero-click pages: register 0 / 3,960 / 0 / 70.0; banking 0 / 2,824 / 0 / 43.8; closing 0 / 2,033 / 0 / 35.1; best bank 0 / 1,624 / 0 / 38.3; virtual office 0 / 224 / 0 / 68.8; directors 0 / 223 / 0 / 48.3; Scotland 0 / 192 / 0 / 76.0; business-banking 0 / 150 / 0 / 50.0; non-resident 0 / 145 / 0 / 62.7; tide 0 / 128 / 0 / 12.0; dissolution 0 / 119 / 0 / 56.1; companies-house-vs-agent 0 / 101 / 0 / 56.6. The 7-day zero-click queries are company registration 444 / 0 / 59.0; register a company 317 / 0 / 73.9; company registration uk 235 / 0 / 65.4; uk company registration 207 / 0 / 66.7; set up a limited company online 155 / 0 / 47.8; register a limited company 114 / 0 / 69.0; strike off company 101 / 0 / 41.1.

**Full year (20 Nov 2025 – 19 Nov 2026):** 281 clicks / 130,660 impressions / 0.22%. Top pages by clicks: homepage 75 / 11,682 / 0.64% / 22.9; Tide review 43 / 7,838 / 0.55% / 8.1; set-up guide 28 / 3,877 / 0.72% / 45.8; virtual office 14 / 12,955 / 0.11% / 75.3; non-resident formation 8 / 2,344 / 0.34% / 16.2; UK vs Delaware 7 / 968 / 0.72% / 8.6; success stories 5 / 4,809 / 0.10% / 7.2; can I register 5 / 1,426 / 0.35% / 28.5; Pakistan exporter 5 / 341 / 1.47% / 8.3; high-risk bank 5 / 150 / 3.33% / 9.5; FAQ 5 / 92 / 5.43% / 4.8; VAT 4 / 6,959 / 0.06% / 10.0; UK vs LLC 4 / 2,331 / 0.17% / 12.2.

Top full-year pages by impressions: register 24,214 / 2 / 69.7; virtual office 12,955 / 14 / 75.3; homepage 11,682 / 75 / 22.9; Tide 7,838 / 43 / 8.1; VAT 6,959 / 4 / 10.0; success stories 4,809 / 5 / 7.2; company-name-check 4,635 / 0 / 55.6; banking 3,963 / 3 / 44.3; set-up 3,877 / 28 / 45.8; best bank 3,593 / 0 / 41.6; directors 3,194 / 2 / 73.2; closing 2,678 / 0 / 31.5; non-resident 2,344 / 8 / 16.2; UK vs LLC 2,331 / 4 / 12.2; formation cost 2,331 / 0 / 15.2. There are 32 zero-click pages with at least 100 impressions, carrying 24,271 impressions. Top zero-click pages: company-name-check 4,635 / 0 / 55.6; best bank 3,593 / 0 / 41.6; closing 2,678 / 0 / 31.5; formation cost 2,331 / 0 / 15.2; companies-house-vs-agent 2,302 / 0 / 38.1; limited-company-formation-guide 1,176 / 0 / 66.1; pricing 1,107 / 0 / 63.5; Revolut vs Wise 942 / 0 / 23.0; registered office address 720 / 0 / 69.4; confirmation statement 640 / 0 / 73.3; Scotland 513 / 0 / 69.9; Ltd vs sole trader 330 / 0 / 33.7; UK registered office 277 / 0 / 9.3; services 238 / 0 / 30.9; UK residents 216 / 0 / 11.4; required documents 206 / 0 / 35.0; Southeast Asia founders 206 / 0 / 39.2; strategic research hub 187 / 0 / 40.5; confirmation statement 179 / 0 / 61.5; duplicate formation cost 168 / 0 / 28.1; banking for Ireland 167 / 0 / 23.8; SIC food 161 / 0 / 9.2; contact 158 / 0 / 20.3; IP 156 / 0 / 23.4; refund 148 / 0 / 6.0.

**Full-year zero-click queries (top):** form UK Ltd company from Pakistan for e-commerce 4,242 / 0 / 6.5; limited company formation 3,816 / 0 / 76.4; set up a limited company online 2,084 / 0 / 66.9; UK VAT registration threshold 2026 1,330 / 0 / 9.4; UK limited 1,096 / 0 / 18.7; company formation agents 1,078 / 0 / 43.4; limited company registration 1,019 / 0 / 72.3; UK SIC code for forex trading own capital 1,017 / 0 / 8.8; LLC formation news 1,014 / 0 / 10.2; ltd company formation 969 / 0 / 69.5; register ltd company 887 / 0 / 71.7; limited company formation uk 847 / 0 / 75.7; virtual office 741 / 0 / 82.6; UK company formation 730 / 0 / 59.5; set up limited company online 582 / 0 / 67.1; formation agent 570 / 0 / 38.0; UK company formation non resident 604 / 0 / 68.7; new company registration 540 / 0 / 56.1; register a limited company 531 / 0 / 72.5; companies formation uk 471 / 0 / 60.2; create a limited company online 443 / 0 / 68.6; London virtual office 420 / 0 / 74.1.

The full-year data is important because it shows the site has had high-impression zero-click pages and high-position zero-click queries for a long time, not just in the last 28 days. The “form UK Ltd from Pakistan for e-commerce” query at 6.5 with 0 clicks and the “UK VAT registration threshold 2026” at 9.4 with 0 clicks are the clearest content/snippet mismatch cases.

---

## 4. Why CTR is not improving (and the recent dip)

1. **Position and intent mismatch on the money terms.** The largest head-term queries sit at 45–76; the site is not in the top 10. The SERP includes ads, AI overview, video, and competitors. A page at 60–75 gets impressions but a low share of clicks. The site needs a few top-10 wins, not more long-tail content.
2. **Click concentration.** 97.5% of page-export clicks come from the top five pages. 95 of 108 page rows are zero-click. The site’s average is really one page’s average. If the set-up page fluctuates, the whole site’s CTR moves.
3. **Zero-click high-impression pages.** 17 pages with at least 100 impressions have zero clicks (20,542 impressions); 74 queries with at least 100 impressions have zero clicks (17,534). These are not small tail pages; they are the register, banking, closing, best-bank, virtual-office, directors, and VAT pages. The full-year data shows the same pattern on company-name-check (4,635 / 0 / 55.6), best bank (3,593 / 0 / 41.6), closing (2,678 / 0 / 31.5), and formation cost (2,331 / 0 / 15.2).
4. **High-position zero-click queries prove it is not only a position problem.** “Form UK Ltd company from Pakistan for e-commerce” is 6.5 with 0 clicks; “UK VAT registration threshold 2026” is 9.4 with 0; “UK SIC code for forex trading own capital” is 8.8 with 0; “LLC formation news” is 10.2 with 0. At 6–11, the site should get clicks if the title/snippet matches intent. Something in the snippet, page framing, or query interpretation is wrong.
5. **Content/template defects.** The closing page starts with “Compliance Invalid Date.” The form-UK page starts with “Company Formation Invalid Date” and contains an internal SEO note: “4,419 monthly searches, 0 clicks — you’re seeing it but not clicking.” The best-bank page contains an unrelated “SIC Codes for Food & Agricultural Exporters” section. These are trust/relevance/CTR problems and are easy fixes.
6. **Keyword portfolio imbalance.** The site is over-indexed on “free” long-tail and under-indexed on transactional head terms. The free long-tail drives clicks but is lower commercial value. The register, banking, and virtual-office pages are the money pages but sit at 44–74. A balanced portfolio needs a few head-term wins plus long-tail clusters plus strong CTAs.
7. **Internal linking/architecture.** The register page has 62 tracked keywords / 66,280 volume / average position 68.1 / 60 of 62 above position 50. The virtual-office page has 46 / 15,460 / 74.0 / 44 of 46 above 50. The set-up page has 15 / 13,660 / 35.1 / only 2 of 15 above 50. The strong page is the set-up guide. The weak pages need the same treatment, plus internal links from the guide and homepage to the register, banking, VAT, and closing pages.
8. **Measurement gap.** Clicks are not leads. The register/banking/virtual-office pages may have lower click volume but higher commercial value. Add event tracking for form, WhatsApp, phone, and CTA clicks; report by page and intent. This audit is organic traffic/ranking/CTR only.

---

## 5. Competitor audit

### 5.1 Direct and close competitors (relevance 0.05+)

| Domain | Relevance | Common keywords | Organic keywords | Organic traffic | Organic cost |
|---|---:|---:|---:|---:|---:|
| ukltd.uk | 0.23 | 2 | 62 | 10 | £88 |
| paylar.com | 0.12 | 1 | 7 | 1 | £49 |
| technicallymoney.com | 0.12 | 1 | 18 | 2 | £1 |
| activategloballimited.com | 0.11 | 1 | 83 | 1 | £0 |
| sevenoakprestige.com | 0.09 | 1 | 246 | 63 | £296 |
| sidikies.com | 0.08 | 1 | 27 | 167 | £4,189 |
| firstcorporatefinance.co.uk | 0.06 | 1 | 164 | 84 | £4,601 |
| digiformation.co.uk | 0.05 | 1 | 97 | 26 | £495 |
| moneynavigator.io | 0.05 | 1 | 735 | 20 | £248 |
| parkerwalsh.co.uk | 0.05 | 1 | 495 | 289 | £1,343 |

The closest direct competitor is **ukltd.uk** (0.23 relevance, 62 keywords, 10 traffic, £88). **parkerwalsh.co.uk** is the most substantial direct/paid competitor by traffic (495 keywords / 289 traffic / £1,343), followed by **sidikies.com** (27 / 167 / £4,189) and **firstcorporatefinance.co.uk** (164 / 84 / £4,601). **sevenoakprestige.com** (246 / 63 / £296), **moneynavigator.io** (735 / 20 / £248), **digiformation.co.uk** (97 / 26 / £495), **activategloballimited.com** (83 / 1 / £0), **technicallymoney.com** (18 / 2 / £1), and **paylar.com** (7 / 1 / £49) are smaller or niche.

### 5.2 Broad competitors (500+ organic keywords)

| Domain | Relevance | Organic keywords | Organic traffic | Organic cost |
|---|---:|---:|---:|---:|
| ifastgb.com | 0.01 | 2,340 | 5,752 | £19,633 |
| gosolo.net | 0.01 | 1,343 | 3,850 | £120,807 |
| ltd24.co.uk | 0.01 | 2,065 | 800 | £2,899 |
| businessglobalizer.com | 0.02 | 1,430 | 728 | £3,275 |
| trade2base.com | 0.01 | 2,930 | 438 | £881 |
| companyclosure.org.uk | 0.02 | 707 | 650 | £5,488 |
| alba.uk.com | 0.01 | 687 | 1,063 | £7,940 |
| easydigitalcompany.com | 0.02 | 978 | 545 | £1,361 |
| tkegexpat.com | 0.02 | 798 | 81 | £188 |
| rajoka.com | 0.01 | 770 | 541 | £4,248 |
| datatracks.com | 0.01 | 520 | 708 | £4,613 |
| britvex.com | 0.02 | 537 | 210 | £2,567 |
| employernews.co.uk | 0.01 | 1,435 | 431 | £2,219 |
| ukcompany.eu | 0.01 | 1,042 | 121 | £327 |
| futurestrategy.co.uk | 0.04 | 924 | 71 | £246 |
| startupdeals.co.uk | 0.04 | 1,071 | 116 | £1,186 |

The broad competitors have 520–2,930 keywords and 71–5,752 traffic. The site’s 257 tracked keywords / 21 URLs is narrower than all of them. The broad competitors are directory/marketplace-style portfolios with large keyword coverage and ad spend. The site should not try to outcontent or outspend them on their head terms. The direct competitors are smaller; the site can out-content/out-parse them for specific long-tail.

### 5.3 What the competitor data does and does not say

- It says the competitive set includes a few small direct/paid sites and several large broad portfolios. The site’s main threats are the broad portfolios for head terms; the direct sites are smaller.
- It does **not** provide keyword lists. The `Common Keywords` column is 1–2 for every row, so it is not a usable overlap metric. Do not claim “the site shares X keywords with competitor Y” from this file.
- The site’s 257 tracked keywords are a sample, not the full GSC query universe. The GSC 28-day export has 1,000 query rows but no volume/KD. Use the Positions file for keyword-level opportunity and the GSC Pages/Queries files for actual impressions/clicks.
- Practical implication: target the low-KD long-tail where the site can rank; fix the high-impression zero-click pages; build focused clusters; do not chase the broad competitors’ 2,000+ keyword head terms without authority and links.

---

## 6. Keyword gaps and opportunities

### 6.1 What the Positions file shows

- 288 rows, 257 unique keywords, 21 URLs, timestamps 26 Sep–13 Dec 2026.
- The latest row per keyword was used. The register page has 62 keywords / 66,280 volume / average position 68.1 / 60 of 62 above 50. The virtual-office page has 46 / 15,460 / 74.0 / 44 of 46 above 50. The set-up page has 15 / 13,660 / 35.1 / 2 of 15 above 50. The company-name-check page has 36 / 11,820 / 48.2 / 11 of 36 above 50. The closing page has 31 / 11,600 / 54.1 / 18 of 31 above 50. The VAT page has 11 / 8,740 / 59.0 / 9 of 11 above 50. The banking page has 13 / 4,110 / 48.0 / 4 of 13 above 50. The directors page has 16 / 3,330 / 66.0 / 10 of 16 above 50.
- The 90 opportunities in `docs/uk-ltd-organic-opportunities-2026-12-14.csv` are: **14 Tier 1 quick wins, 2 priority high-volume, 57 content/link, and 17 head-term/authority.**
- Some KD/CPC values are 0 because the tracker has no data (e.g. “closed corporation” 1,900 / 86 / KD 0; “best business banks…” 1,300 / 77 / KD 0). Verify before using those as low-difficulty opportunities.

### 6.2 Top opportunities by volume

| Keyword | Volume | Position | KD | URL | Tier |
|---|---:|---:|---:|---|---|
| llc registration | 9,900 | 61 | 34 | `/register-a-limited-company-uk` | Head term / authority |
| register a company | 9,900 | 65 | 62 | `/register-a-limited-company-uk` | Head term / authority |
| company registration in england | 8,100 | 71 | 71 | `/register-a-limited-company-uk` | Head term / authority |
| vat threshold 2026 | 6,600 | 52 | 22 | `/blog/vat-registration-threshold-uk-2026` | Priority high-volume |
| uk company formation | 4,400 | 46 | 76 | `/blog/set-up-limited-company-online` | Head term / authority |
| register a ltd business | 4,400 | 63 | 22 | `/register-a-limited-company-uk` | Head term / authority |
| register a limited company | 4,400 | 64 | 24 | `/register-a-limited-company-uk` | Head term / authority |
| uk company registration | 4,400 | 66 | 65 | `/register-a-limited-company-uk` | Head term / authority |
| llc company registration | 3,600 | 36 | 26 | `/blog/set-up-limited-company-online` | Priority high-volume |
| companies formation | 3,600 | 38 | 78 | `/blog/set-up-limited-company-online` | Head term / authority |
| virtual office address | 3,600 | 55 | 54 | `/services/virtual-office` | Head term / authority |
| set up limited company | 2,900 | 13 | 9 | `/blog/limited-company-formation-guide` | Tier 1 quick win |
| register company uk | 2,900 | 55 | 33 | `/blog` | Head term / authority |
| register ltd company | 2,900 | 64 | 30 | `/register-a-limited-company-uk` | Head term / authority |
| check company name availability | 1,900 | 50 | 31 | `/company-name-check` | Head term / authority |
| limited company registration | 1,900 | 77 | 22 | `/register-a-limited-company-uk` | Head term / authority |
| closed corporation | 1,900 | 86 | 0 | `/blog/closing-uk-company-guide` | Head term / authority |
| check company name availability uk | 1,600 | 45 | 29 | `/company-name-check` | Tier 2 content/link |
| register llc | 1,600 | 67 | 34 | `/register-a-limited-company-uk` | Head term / authority |
| register a ltd company | 1,600 | 68 | 25 | `/register-a-limited-company-uk` | Head term / authority |
| register a limited company uk | 1,600 | 71 | 34 | `/register-a-limited-company-uk` | Head term / authority |
| companies house business name check | 1,300 | 52 | 37 | `/company-name-check` | Head term / authority |
| what is a close company | 1,300 | 58 | 22 | `/blog/closing-uk-company-guide` | Head term / authority |
| register a company in uk | 1,300 | 76 | 34 | `/register-a-limited-company-uk` | Head term / authority |
| best business banks in the uk for international trade | 1,300 | 77 | 0 | `/blog/best-uk-business-bank-accounts-non-residents-2026` | Head term / authority |
| business bank account online | 1,300 | 78 | 53 | `/services/banking` | Head term / authority |
| london virtual office | 1,000 | 74 | 46 | `/services/virtual-office` | Head term / authority |
| virtual office in london | 1,000 | 78 | 37 | `/services/virtual-office` | Head term / authority |
| dissolved company | 880 | 59 | 16 | `/blog/closing-uk-company-guide` | Tier 2 content/link |
| register a ltd company uk | 880 | 63 | 27 | `/register-a-limited-company-uk` | Head term / authority |

The full 90-row list is in the CSV. The top 30 are mostly register-page head terms and the VAT/virtual-office clusters. The highest-value quick win is **“set up limited company” (2,900 / 13 / KD 9)** on the limited-company-formation-guide page; it is already ranking 13 and should be protected/expanded. The highest-volume moderate-difficulty opportunity is **“vat threshold 2026” (6,600 / 52 / KD 22)** on the VAT page; the page has 240 impressions / 0 clicks / 42.8 in the current 28 days and 6,959 / 4 / 10.0 for the full year. It is a priority even though it is classified “Priority high-volume,” not a quick win, because the page position is 52.

### 6.3 Low-KD long-tail quick wins (selected)

| Keyword | Volume | Position | KD | URL | Action |
|---|---:|---:|---:|---|---|
| set up limited company | 2,900 | 13 | 9 | `/blog/limited-company-formation-guide` | Protect/expand; add FAQ/CTA |
| formation agent | 720 | 45 | 15 | `/blog/companies-house-vs-formation-agent-uk-2026` | Add comparison table/FAQ; target top 10 |
| dissolved via compulsory strike-off | 210 | 49 | 12 | `/blog/closing-uk-company-guide` | Add section/FAQ; internal links |
| uk vat threshold 2026 | 260 | 49 | 9 | `/blog/vat-registration-threshold-uk-2026` | Add 2026 table/deadlines; target top 20 |
| what is a company director | 260 | 38 | 20 | `/blog/uk-company-directors-rights-duties-responsibilities` | Add short answer/FAQ; target top 10 |
| companies house search name availability | 320 | 33 | 13 | `/company-name-check` | Add FAQ/tool CTA; target top 10 |
| bank business | 390 | 38 | 9 | `/services/banking` | Add online account section; target top 10 |
| register company online | 390 | 43 | 9 | `/register-a-limited-company-uk` | Add step/FAQ; internal links |
| dissolved company | 880 | 59 | 16 | `/blog/closing-uk-company-guide` | Add section/FAQ; target top 20 |
| open ltd uk | 590 | 69 | 11 | `/register-a-limited-company-uk` | Add section/FAQ; internal links |
| form a limited company uk | 590 | 64 | 14 | `/register-a-limited-company-uk` | Add section/FAQ; internal links |
| uk virtual office | 480 | 78 | 10 | `/services/virtual-office` | Add section/FAQ; target top 20 |
| create a ltd company uk | 390 | 77 | 9 | `/register-a-limited-company-uk` | Add section/FAQ; internal links |
| registering a limited company uk | 260 | 64 | 20 | `/register-a-limited-company-uk` | Add section/FAQ; internal links |
| pvt limited company registration | 260 | 60 | 9 | `/register-a-limited-company-uk` | Add section/FAQ; internal links |
| how to tell if a company name is taken | 210 | 62 | 8 | `/company-name-check` | Add FAQ/tool CTA; target top 20 |
| business names uk | 210 | 61 | 15 | `/company-name-check` | Add FAQ/tool CTA; target top 20 |
| best virtual office | 210 | 58 | 19 | `/services/virtual-office` | Add section/FAQ; target top 20 |
| responsibilities as a director | 170 | 37 | 5 | `/blog/uk-company-directors-rights-duties-responsibilities` | Add short answer/FAQ; target top 10 |
| how to close down a business | 170 | 33 | 19 | `/blog/closing-uk-company-guide` | Add section/FAQ; target top 10 |
| director of company means | 110 | 22 | 5 | `/blog/uk-company-directors-rights-duties-responsibilities` | Add short answer/FAQ; target top 10 |
| uk company formation non resident | 170 | 80 | 3 | `/uk-ltd-formation-for-non-residents` | Add section/FAQ; target top 20 |
| how much does a virtual office cost | 170 | 79 | 15 | `/services/virtual-office` | Add pricing/FAQ; target top 20 |
| copyright name | 170 | 42 | 15 | `/blog/uk-startup-ip-protection` | Add FAQ/section; internal links |

These are the low-density opportunities to build first. The pattern: 100–900 monthly searches, KD 3–20, positions 33–80. They are not huge by volume, but they are winnable and support topical authority. The high-volume head terms (9,900 / 8,100 / 6,600 / 4,400) are a separate authority/links project; the site should not expect to rank for them quickly.

### 6.4 GSC high-impression zero-click queries to fix first

From the current 28 days, the largest zero-click queries are the register/closing head terms listed in section 3.2. From the full year, the highest-position zero-click queries are:

| Query | Impressions | Clicks | Position | Likely page |
|---|---:|---:|---:|---|
| form UK Ltd company from Pakistan for e-commerce | 4,242 | 0 | 6.5 | `/blog/form-uk-ltd-company-from-pakistan-for-ecommerce` |
| UK VAT registration threshold 2026 | 1,330 | 0 | 9.4 | `/blog/vat-registration-threshold-uk-2026` |
| UK SIC code for forex trading own capital | 1,017 | 0 | 8.8 | `/blog/sic-code-forex-trading-own-capital` |
| LLC formation news | 1,014 | 0 | 10.2 | check/derive page |
| UK limited | 1,096 | 0 | 18.7 | homepage/register |
| company formation agents | 1,078 | 0 | 43.4 | `/blog/companies-house-vs-formation-agent-uk-2026` |
| limited company registration | 1,019 | 0 | 72.3 | `/register-a-limited-company-uk` |
| ltd company formation | 969 | 0 | 69.5 | `/register-a-limited-company-uk` |
| register ltd company | 887 | 0 | 71.7 | `/register-a-limited-company-uk` |
| limited company formation uk | 847 | 0 | 75.7 | `/register-a-limited-company-uk` |
| virtual office | 741 | 0 | 82.6 | `/services/virtual-office` |
| UK company formation | 730 | 0 | 59.5 | `/blog/set-up-limited-company-online` |
| set up limited company online | 582 | 0 | 67.1 | `/register-a-limited-company-uk` or set-up page |
| formation agent | 570 | 0 | 38.0 | `/blog/companies-house-vs-formation-agent-uk-2026` |
| UK company formation non resident | 604 | 0 | 68.7 | `/uk-ltd-formation-for-non-residents` |
| new company registration | 540 | 0 | 56.1 | `/register-a-limited-company-uk` |
| register a limited company | 531 | 0 | 72.5 | `/register-a-limited-company-uk` |
| companies formation uk | 471 | 0 | 60.2 | `/blog/set-up-limited-company-online` |
| create a limited company online | 443 | 0 | 68.6 | `/register-a-limited-company-uk` |
| London virtual office | 420 | 0 | 74.1 | `/services/virtual-office` |

The first four are the most urgent: they rank 6.5–10.2 but get zero clicks. Check the SERP for AI overview/ads/video, the title/meta, the page’s first answer, and whether the page actually addresses the query. The “LLC formation news” query may need a news/current-page treatment; derive the page from the site’s URL/position data.

---

## 7. Recommended action plan (ordered)

### First 7 days — fix trust/CTR defects and the highest-impression zero-click pages

1. **Form-UK page:** remove “Company Formation Invalid Date” and the internal SEO note (“4,419 monthly searches, 0 clicks — you’re seeing it but not clicking”). Add a 2–3 sentence short answer at the top, a step-by-step, a comparison table, an FAQ, and a clear CTA. Update the title/meta to include “Pakistan” and “e-commerce.” Target: 4,242 / 0 / 6.5 full-year; 137 / 0 / 13.2 current 28 days.
2. **Closing page:** remove “Compliance Invalid Date.” Add a short answer on strike-off vs liquidation, a comparison table (cost/time/risk), a “which should I choose” section, an FAQ, and a CTA. Target: 8,993 / 0 / 33.0 current 28 days; 2,678 / 0 / 31.5 full year.
3. **Best-bank page:** remove the unrelated SIC section. Retitle/H1 for “best business banks in the UK for international trade.” Add an international-trade comparison section, a table, and a CTA. Target: 6,288 / 0 / 35.8 current 28 days; 3,593 / 0 / 41.6 full year.
4. **Register page:** add a “Register a Company” hub/section with the exact head terms (“register a company,” “company registration uk,” “uk company registration,” “register a limited company”), a comparison table, pricing, steps, FAQ, and internal links. Update the title/meta to include “Company Registration UK” and “Register a Company.” Target: 13,726 / 1 / 72.0 current 28 days; 24,214 / 2 / 69.7 full year; zero-click queries 1,037 / 0 / 75.9 and 922 / 0 / 66.6.
5. **VAT page:** add a 2026 threshold table, registration deadlines, mandatory vs voluntary, consequences of exceeding the threshold, FAQ, and CTA. Target: 240 / 0 / 42.8 current 28 days; 6,959 / 4 / 10.0 full year; “vat threshold 2026” 6,600 / 52 / KD 22.

### Days 8–30 — fix the next high-impression pages and build quick-win clusters

6. **Directors page:** add a “7 directors’ duties” short answer/table, a “what is a company director” FAQ, a “directors’ obligations/liabilities” section, and a CTA. Target: 929 / 0 / 47.3 current 28 days; 3,194 / 2 / 73.2 full year; “directors duties” 720 / 94; “what is a company director” 260 / 38 / KD 20.
7. **Companies-house-vs-formation-agent page:** add a comparison table (cost, speed, responsibility, risk), a “who should use which” section, FAQ, and CTA. Target: 694 / 0 / 41.3 current 28 days; 2,302 / 0 / 38.1 full year; “formation agent” 720 / 45 / KD 15.
8. **Business-banking page:** add an “open a business bank account online” section, a comparison table, requirements, and a CTA. Target: 513 / 0 / 52.1 current 28 days; 1,780 / 2 / 46.3 full year.
9. **Non-resident formation page:** rewrite the H1/intro, add a non-resident formation answer, package comparison, documents checklist, FAQ, and CTA. Target: 510 / 0 / 64.2 current 28 days; 2,344 / 8 / 16.2 full year; “uk company formation non resident” 170 / 80 / KD 3.
10. **Virtual-office page:** rewrite the H1 (“Virtual Office UK — London Registered Office Addresses”), add a “virtual office address” section, a comparison/FAQ, and a CTA. Target: 1,187 / 1 / 74.1 current 28 days; 12,955 / 14 / 75.3 full year; “virtual office address” 3,600 / 55; “london virtual office” 1,000 / 74; “virtual office in london” 1,000 / 78.
11. **UK vs LLC page:** add a comparison table (ownership, liability, taxation, compliance, filing), a “which fits you” section, FAQ, and CTA. Target: 212 / 0 / 15.8 current 28 days; 2,331 / 4 / 12.2 full year.
12. **Company-name-check page:** add a clear tool/CTA, a “how the check works” section, common-name examples, FAQ, and internal links. Target: 4,635 / 0 / 55.6 full year; 1,900 / 50 / KD 31 and 1,600 / 45 / KD 29.
13. **Build the low-KD quick-win cluster:** start with the 14 Tier 1 quick wins and the 2 priority high-volume terms. Add dedicated sections/pages where the current page is too broad; use the set-up page as the template. The CSV lists all 90.

### Days 31–90 — authority, internal links, and measurement

14. **Internal linking:** link the set-up guide to the register, banking, VAT, closing, virtual-office, and directors pages with descriptive anchors. Link the register page to the set-up guide and VAT/closing pages. Add breadcrumbs and `Service`/`FAQPage`/`Article` schema where appropriate. Fix orphan/weak internal links.
15. **Head-term authority project:** for the 17 head-term/authority targets, build dedicated content/links rather than adding more long-tail. Prioritize “register a company,” “company registration in england,” “uk company formation,” “register a ltd business,” “limited company registration,” and “virtual office address.” These need top-10 content, internal links, and possibly digital PR/links; do not expect long-tail tactics to move them.
16. **Conversion tracking:** add events for form, WhatsApp, phone, and CTA clicks; report by page/intent. Compare clicks to leads. The free long-tail may bring volume but not the highest-value leads; the register/banking pages may bring fewer clicks but better leads.
17. **Measurement:** track GSC 28-day/7-day, the rank tracker, page CTR, zero-click high-impression count, and lead/conversion data. Targets: increase clicks from the 17 zero-click pages from 0 to at least 100 in 28 days; lift overall CTR from 0.50% toward 1.0% as positions improve; get “vat threshold 2026,” “formation agent,” “what is a company director,” and “set up limited company” into the top 10 or top 5; reduce the number of zero-click pages with 1,000+ impressions.

---

## 8. What to measure next

| Metric | Current (28 days) | Target / check |
|---|---:|---|
| Total clicks / impressions / CTR | 309 / 61,699 / 0.50% | +100 clicks and CTR toward 0.8–1.0% after fixes |
| Clicks from top 5 pages | 309 of 317 (97.5%) | Reduce concentration; grow pages outside the top 5 |
| Zero-click pages with 100+ impressions | 17 / 20,542 impressions | Reduce to <10 / <10,000 impressions |
| Zero-click queries with 100+ impressions | 74 / 17,534 impressions | Reduce the count; improve snippet/intent |
| Set-up page clicks / CTR | 253 / 2.58% | Protect; use as template |
| Register page clicks / impressions / position | 1 / 13,726 / 72.0 | 10+ clicks; move to top 20 for key head terms |
| Banking page clicks / impressions / position | 2 / 13,867 / 44.5 | 10+ clicks; improve “business bank account online” |
| Closing page clicks / impressions / position | 0 / 8,993 / 33.0 | 20+ clicks; improve snippet/CTR |
| Best-bank page clicks / impressions / position | 0 / 6,288 / 35.8 | 10+ clicks; remove SIC section; target international trade |
| VAT page clicks / impressions / position | 0 / 240 / 42.8 (current); 4 / 6,959 / 10.0 (full year) | 10+ current; target top 10 for “vat threshold 2026” |
| Tracked quick-win keywords in top 10 | 1 (“set up limited company” at 13) | 5+ within 60–90 days |

---

## 9. Bottom line

The site’s traffic is not collapsing; its **click efficiency** is. The current 28-day CTR is 0.50%, with 309 clicks, and 97.5% of page-export clicks come from the top five pages. The top page is the set-up guide (253 clicks / 2.58%). The main money pages — register (13,726 / 1 / 72.0), banking (13,867 / 2 / 44.5), closing (8,993 / 0 / 33.0), best bank (6,288 / 0 / 35.8), and virtual office (1,187 / 1 / 74.1) — have very high impressions but almost no clicks. The full-year data adds high-position zero-click queries at 6.5–10.2, especially “form UK Ltd company from Pakistan for e-commerce” and “UK VAT registration threshold 2026.”

The fix is a focused CTR/content/architecture pass on the pages that already have impressions: remove the invalid dates/SEO notes/unrelated SIC section, add short answers/FAQs/comparison tables, target the exact head terms, and build the low-KD quick-win cluster. Competitor data shows the site is narrower than broad portfolios but larger than most direct competitors; the competitor export cannot prove exact keyword overlap. The 90-row opportunity CSV gives the keyword list. The next step is to implement the first five fixes and measure the 28-day/7-day GSC data plus conversion events.

---

*Report saved to `docs/uk-ltd-organic-audit-2026-12-14.md`. Opportunity list: `docs/uk-ltd-organic-opportunities-2026-12-14.csv`.*