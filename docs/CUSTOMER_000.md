# Customer 000 — Test Profile

> **Fixture type:** anonymized personal test profile  
> **Profile ID:** `customer_000`  
> **Created:** 2026-12-10  
> **Base display currency:** EUR  
> **Original transaction currencies:** EUR, UAH

This profile is the first realistic end-to-end test dataset for SubMate. It contains recurring digital subscriptions, telecom and internet plans, transport, and insurance payments. It is intentionally identified only as Customer 000; no name, address, account identifiers, payment credentials, or exact billing dates are stored.

## Exchange-rate snapshot

- **Pair:** EUR/UAH
- **Rate:** 1 EUR = 49.0733 UAH
- **Source:** National Bank of Ukraine official rate
- **Effective date:** 2026-12-10
- **Purpose:** display and analytics only; original payment amounts and currencies remain unchanged.
- **Rounding:** converted display values are rounded to two decimal places. Calculations use the stored rate and original minor-unit amounts.

## Recurring payments

| Service | Original amount | Billing interval | EUR equivalent |
|---|---:|---|---:|
| Google One 5 TB | 224.99 UAH | Monthly | 4.58 EUR |
| Chess.com Gold | 849.99 UAH | Yearly | 17.32 EUR/year |
| Netflix | 4.99 EUR | Monthly | 4.99 EUR |
| OpenAI | 8.00 EUR | Monthly | 8.00 EUR |
| YouTube Family | 299.00 UAH | Monthly | 6.09 EUR |
| Kyivstar mobile | 300.00 UAH | Monthly | 6.11 EUR |
| Microsoft Game Pass | 230.00 UAH | Monthly | 4.69 EUR |
| NVIDIA GeForce NOW | 456.16 UAH | Monthly | 9.30 EUR |
| Deutschlandticket | 63.00 EUR | Monthly | 63.00 EUR |
| Telekom mobile | 53.95 EUR | Monthly | 53.95 EUR |
| Telekom home internet | 49.94 EUR | Monthly | 49.94 EUR |
| HanseMerkur insurance | 36.71 EUR | Monthly | 36.71 EUR |
| Disney+ | 6.99 EUR | Monthly | 6.99 EUR |
| Prime Video | 5.99 EUR | Monthly | 5.99 EUR |
| Amazon Prime | 8.99 EUR | Monthly | 8.99 EUR |
| HBO Max | 5.99 EUR | Monthly | 5.99 EUR |
| PlayStation Plus Extra | 2,149.00 UAH | Yearly | 43.79 EUR/year |

## Summary

| Metric | Amount |
|---|---:|
| EUR-denominated monthly payments | 244.55 EUR/month |
| UAH-denominated monthly payments | 1,510.15 UAH/month |
| UAH-denominated yearly payments | 2,998.99 UAH/year |
| UAH recurring spend, monthly equivalent | 1,760.07 UAH/month |
| UAH recurring spend, EUR monthly equivalent | 35.87 EUR/month |
| **Total normalized monthly equivalent** | **280.42 EUR/month** |
| **Total normalized annual equivalent** | **3,364.99 EUR/year** |

The monthly equivalent spreads yearly subscriptions across 12 months for budgeting. It does **not** change their actual yearly billing interval or payment schedule.

## Data-quality notes / intentionally unknown fields

- Exact next-payment dates were not supplied; they are `null` in the fixture.
- All entries are assumed active for this initial test profile; this is a fixture assumption, not independently verified account status.
- Reminder preferences are not supplied and remain unset.
- No FX conversion is applied to the stored original amount. EUR equivalents are derived snapshot values only.
- Bank/card exchange spreads and fees are not included.
- Prime Video and Amazon Prime are separate entries because they were supplied as separate recurring charges.

## Suggested test coverage

1. Mixed-currency totals must remain separated by original currency.
2. EUR base-currency reporting must use the dated FX snapshot.
3. Monthly and yearly intervals must remain distinct.
4. Monthly equivalents for yearly plans must not create monthly payment events.
5. Missing next-payment dates must not be fabricated.
6. Inactive subscriptions must be excluded from active summaries in later test cases.
