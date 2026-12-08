# Bright Data pay as you go: is there a monthly minimum, what does $8/GB cover, and when does the $499 plan actually save money? (full price table)

Bright Data's pay as you go rates are **$8 per GB** for residential and ISP traffic, **$0.60 per GB** for datacenter traffic, and **$1.50 per 1,000** requests or records for the Web Unlocker, SERP and Web Scraper APIs. None of those needs a monthly commitment. The official billing FAQ says you can run the datacenter, ISP and residential networks without one, and gives the exact steps: click the pencil next to the zone name and set the plan to Pay-As-You-Go. Per-IP and dedicated resources are the exception, and those bill whether traffic flows or not.

What follows is the current rate card by product, the two promotions worth your time, the billing rules that decide what actually leaves your balance, and the monthly volume at which a $499 plan starts winning.

> **Quick pick.** Residential PAYG at **$8/GB**, or **$4/GB** for three months with code `RESIGB50`. Scraping public pages with no anti-bot fight, datacenter at **$0.60/GB**, about a thirteenth of the residential rate.
> 👉 [Open a Bright Data account and switch a zone to pay as you go](https://get.brightdata.com/1i6720kvc3fm)

## Every product and plan on the current price list

| Product | Billed by | PAYG price | Commitment | Start |
| --- | --- | --- | --- | --- |
| API free tier (Web Unlocker, SERP, Web Scraper, Browser API) | 5,000 credits/month | $0 | None | [Use the free credits first](https://get.brightdata.com/1i6720kvc3fm) |
| Residential, shared pool (IPv4, IPv4+IPv6, IPv6) | GB | **$8/GB**, or **$4/GB** for 3 months with `RESIGB50` | None | [Start residential PAYG](https://get.brightdata.com/1i6720kvc3fm) |
| Datacenter, shared pool | GB | **$0.60/GB** | None | [Start datacenter PAYG](https://get.brightdata.com/1i6720kvc3fm) |
| ISP / static residential, shared pool | GB | **$8/GB** | None | [Start ISP PAYG](https://get.brightdata.com/1i6720kvc3fm) |
| Browser API | GB of browser traffic | **$8/GB** | None | [Price the Browser API](https://get.brightdata.com/1i6720kvc3fm) |
| Web Unlocker, SERP API, Web Scraper API | 1,000 requests or records | **$1.50** | None | [Start an API product](https://get.brightdata.com/1i6720kvc3fm) |
| Datacenter IPs, shared, prepaid 30 days | IP | $14 for 10 IPs up to $900 for 1,000 | Prepaid, 30-day expiry | [Buy shared datacenter IPs](https://get.brightdata.com/1i6720kvc3fm) |
| Datacenter IPs, dedicated, prepaid 30 days | IP | $22 for 10 IPs up to $750 for 500 | Prepaid, 30-day expiry | [Buy dedicated datacenter IPs](https://get.brightdata.com/1i6720kvc3fm) |
| Residential monthly, $499 | Month | about $7.03/GB (roughly 71 GB) | $499/month, no rollover | [Compare the $499 plan](https://get.brightdata.com/1i6720kvc3fm) |
| Residential monthly, $999 | Month | lower per-GB rate | $999/month, no rollover | [See the $999 tier](https://get.brightdata.com/1i6720kvc3fm) |
| Residential monthly, $1,999 | Month | lowest published per-GB rate | $1,999/month, no rollover | [See the $1,999 tier](https://get.brightdata.com/1i6720kvc3fm) |
| ISP traffic packs | Month | $499 = 71 GB, $999 = 166 GB, $1,999 = 399 GB | Monthly, 30-day expiry | [Check ISP packs](https://get.brightdata.com/1i6720kvc3fm) |
| Datacenter traffic pack | Month | $499 = 1,000 GB | 30-day expiry | [Check the datacenter pack](https://get.brightdata.com/1i6720kvc3fm) |
| Enterprise | Contract | Quote | Custom volume, SLA, account manager | [Ask sales for enterprise terms](https://get.brightdata.com/1i6720kvc3fm) |

Three things apply across the card. All prices are in US dollars, and any local-currency figure on the site is indicative only, so a non-USD card settles at your issuer's rate that day. Every country is charged the same per-GB rate, with no regional surcharge. And on the shared pools, no usage means no payment.

Where the committed plans differ from PAYG is not the meter but the floor: a minimum is charged at the start of each month while the account is active, and it does not roll over. Fifty gigabytes used on a $499 plan still costs $499.

## How you actually get onto pay as you go

The switch takes place inside the zone, not at signup, which is why people who signed up during a trial sometimes think a commitment is mandatory.

1. Open the zone in the dashboard.
2. Click the pencil icon next to the zone name.
3. Set the plan to Pay-As-You-Go and save.

Do one check before you assume the switch fixed everything. If the zone's IP type is pay-per-IP, dedicated, or built on dedicated gIPs, the per-IP charge survives the plan change and bills on allocation. Shared-pool datacenter, ISP and residential zones are the ones that genuinely cost nothing when idle.

There is a second gate for new accounts. Sign up with a personal email and no payment method on file, and Proxy Networks plus the Web Unlocker API stay restricted. Adding a card lifts the restriction, is a verification charge only, and comes with **$5 in bonus credit**.

## `RESIGB50` and the first-deposit match: the arithmetic

`RESIGB50` takes **50% off residential pricing for three months**, so PAYG traffic bills at **$4/GB** instead of $8/GB. Month four returns to the list rate. No end date is published for the code, and it has been sitting on the residential pricing page since at least late October 2026. It covers residential traffic; datacenter and ISP rates don't move.

Run the numbers on a real workload. At 100 GB a month you pay $400 instead of $800, saving $400 a month and $1,200 across the three months. At 20 GB a month it's $80 instead of $160, or $240 instead of $480 for the quarter. If activating the code throws an error about too many activations, the official FAQ says to wait a day and retry.

The first-deposit match is the other one worth taking. Bright Data matches your first deposit dollar for dollar up to **$500**, so a $500 deposit becomes $500 of your own money plus $500 of promotional funds. Putting in $600 still gets you $500. Three conditions decide whether the bonus survives:

- Promotional funds must be used **within 90 days** of arriving.
- Your account has to spend at least **$5 a month**; fall below that and the remaining promo balance can be voided.
- Promo funds are never refundable, and subscription fees are generally non-refundable.

Separately, every new account gets **5,000 free credits a month** for the Web Unlocker, SERP API, Web Scraper API, Scraper Studio and Browser API, where one credit equals one request or record. Credits renew monthly, don't roll over, and stop if you move to a pre-commit plan. Proxies sit outside that allowance and get a one-time $2 trial credit valid for seven days.

👉 [Apply RESIGB50 to a residential zone at $4/GB](https://get.brightdata.com/1i6720kvc3fm)

## Six places the invoice grows past the per-GB rate

**Both directions count.** Billed bandwidth is request headers and payload plus response headers and payload, measured to the megabyte with no rounding up. A 100 KB page bills 100 KB plus a small amount for TCP handshake and network overhead. Requests routed through the super proxy aren't billed at all, which matters if you already front your traffic with one.

**Zone limits are recalculated every 15 minutes.** You can cap a zone by dollars or by bytes, and the zone then pauses, alerts, or both. The check isn't live, so a fast job can overshoot its cap by up to 15 minutes of traffic. Under heavy load the statistics themselves lag, and the `recalc` button next to a date in the zone's statistics table forces a refresh.

**Alerts at 85%, a stop at 100%.** You get an email when 85% of your balance is gone, and at 100% the account is suspended unless you add funds. Auto-recharge is the fix: it fires when your balance drops below a quarter of the amount you set, rounded up, so a $200 setting recharges as soon as you fall under $50. Whole dollars only.

**$150 for a chargeback.** A card dispute or bank chargeback with no justification carries a $150 handling fee. Accounts also get blocked for mismatches between payment method and personal details, for logging in from a country that differs from the card's issuer country, for repeated declined payments, and for failed 3D Secure authentication. Clearing a block typically means supplying company registration documents or a photo of the flagged payment method.

**Dedicated and gIP resources bill while idle.** Unlimited datacenter and ISP plans are prepaid per IP and renew monthly by default. Dedicated residential gIPs carry a fixed monthly charge on top of per-GB traffic, taken on the 1st and prorated for a partial month. If you only need shared pools, stay off these.

**Joining mid-month prorates the commitment, then tops it back up.** Bright Data's own example: join the residential network on June 25 with a $500 minimum, pay $500 up front, and June's charge comes to $100 because the account was active for 6 of 30 days. On July 1 the invoice takes that $100, leaving $400, and the card is charged another $100 to restore the $500 minimum for July. Billing runs on the dashboard's UTC+0 clock, so the hour you enable or disable a zone changes the daily charge, and invoices land by the third Israeli business day of the month.

👉 [Turn on auto-recharge before your first large crawl](https://get.brightdata.com/1i6720kvc3fm)

## KYC decides your start date

Residential and mobile traffic waits on a compliance check. A Bright Data representative runs a short KYC process, which can include a video call, so budget a few days between payment and first request if residential IPs are central to the job. Datacenter and API work doesn't sit behind that gate.

Worth clearing up a claim you'll see in comparison articles: Bright Data's own documentation describes KYC as a requirement for residential and mobile access, and does not restrict pay as you go to registered companies. If you're an individual developer buying datacenter or API capacity, the official text doesn't exclude you.

## PAYG or a monthly plan: where the line sits

At list price, $499 of pay-as-you-go residential traffic buys **62.4 GB**. The $499 monthly plan lists roughly **71 GB** at about $7.03/GB. So the crossover is around 62 GB a month: below it, PAYG costs less in actual dollars; above it, the same $499 buys more data on the plan. Spend $499 on the plan and use 50 GB, and your effective rate is $10/GB, worse than staying flexible.

The coupon moves that line hard. At $4/GB, $499 of PAYG buys **124 GB**, so the $499 plan can't compete during the first three months no matter how much you push through. The $999 and $1,999 tiers cut the per-GB rate further and only pay off if your baseline spend already sits in that range; unused allowance is gone on the 1st.

Datacenter has its own crossover. At $0.60/GB, $499 of PAYG buys about **831 GB**. The $499 datacenter pack lists 1,000 GB with a 30-day expiry, so it wins only if you'll burn close to a terabyte inside that window.

👉 [Put your monthly volume against the $499 plan](https://get.brightdata.com/1i6720kvc3fm)

## Picking your setup

- **Under about 60 GB of residential traffic a month:** stay on PAYG, use `RESIGB50`, and take the deposit match if you'll spend $500 anyway.
- **60 GB or more, every month:** the $499 plan is cheaper per gigabyte, but only if the volume is steady. Spiky months belong on PAYG.
- **Public pages, no anti-bot fight:** datacenter at $0.60/GB, which is where most budgets should start.
- **Fixed IPs for logins or allowlists:** the prepaid datacenter IP packages, keeping in mind the 30-day expiry and that dedicated IPs bill regardless of use.
- **An API-shaped job:** burn the 5,000 monthly credits first, then $1.50 per 1,000 requests or records.

Two things to confirm before you pay. Open the zone and check the plan actually reads Pay-As-You-Go after you edit it, since a zone left on a committed plan charges the minimum on the 1st whether you used it or not. Then check the IP type of every zone you keep switched on: shared pools cost nothing when idle, dedicated and gIP zones do.

👉 [Start with pay as you go at $8/GB and switch a zone in two clicks](https://get.brightdata.com/1i6720kvc3fm)
