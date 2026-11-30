# VPS price breakdown: what $1.99 a month buys, what's blocked by default, and when the cheap tier stops being cheap (BageVM's full plan table, renewal checks included)

BageVM's lowest listed price is **$1.99/month** for 1 vCPU, 1GB RAM, 10GB SSD and 1TB of transfer in Los Angeles. The same configuration in Hong Kong is **$2.99**, and the largest plan on the pricing page, 4 vCPU with 8GB RAM, 50GB SSD and 10TB of transfer, runs $10.99 in Los Angeles or $15.99 in Hong Kong. The order page charges no setup fee and prices are shown in USD.

Three things decide whether a price like that works for you: what the plan actually includes, what is switched off by default, and what you pay in the second billing cycle. The default blocks matter more than the price here. BageVM ships with port 25 closed and outbound port 22 closed, and the provider's fair-use rule caps sustained CPU at 80% averaged across any six-hour window. A $1.99 box is fine for a static site. It is not a mail server and not a video encoder.

> **Quick pick:** Los Angeles LARGE at **$10.99/month** (4 vCPU, 8GB RAM, 50GB SSD, 10TB) is the value plan if you need Docker, a database or a handful of services on one box. If you need an Asian location, Hong Kong TINY at **$2.99/month** covers a single site or a proxy, and the Hong Kong premium grows with plan size, so don't jump to the biggest box by default. 👉 [See BageVM's current plan list and prices](https://www.bagevm.com/pricing.php?aff=71)

## Every plan on BageVM's pricing page

Eight plans are listed, four in Los Angeles and four in Hong Kong, and the specs are identical between the two locations. Only the price changes.

| Plan (location) | vCPU / RAM / SSD | Transfer | Price (USD/month) | Order |
| --- | --- | --- | --- | --- |
| Los Angeles TINY | 1 / 1GB / 10GB | 1TB | $1.99 | [Order LA TINY](https://www.bagevm.com/pricing.php?aff=71) |
| Los Angeles STARTER | 2 / 2GB / 20GB | 2TB | $3.99 | [Order LA STARTER](https://www.bagevm.com/pricing.php?aff=71) |
| Los Angeles MEDIUM | 2 / 4GB / 30GB | 5TB | $5.99 | [Order LA MEDIUM](https://www.bagevm.com/pricing.php?aff=71) |
| Los Angeles LARGE | 4 / 8GB / 50GB | 10TB | $10.99 | [Order LA LARGE](https://www.bagevm.com/pricing.php?aff=71) |
| Hong Kong TINY | 1 / 1GB / 10GB | 1TB | $2.99 | [Order HK TINY](https://www.bagevm.com/pricing.php?aff=71) |
| Hong Kong STARTER | 2 / 2GB / 20GB | 2TB | $5.99 | [Order HK STARTER](https://www.bagevm.com/pricing.php?aff=71) |
| Hong Kong MEDIUM | 2 / 4GB / 30GB | 5TB | $8.99 | [Order HK MEDIUM](https://www.bagevm.com/pricing.php?aff=71) |
| Hong Kong LARGE | 4 / 8GB / 50GB | 10TB | $15.99 | [Order HK LARGE](https://www.bagevm.com/pricing.php?aff=71) |

Two notes before you treat that table as final. The pricing page itself carries a disclaimer that products and prices "may not be updated in time due to adjustment," so the order page is the authoritative number at checkout. Each plan comes with 1 IPv4 and 1 IPv6, and templates for Debian, Ubuntu, AlmaLinux and Rocky Linux are included at no charge.

## Los Angeles vs Hong Kong: what the location premium actually buys

Hong Kong costs about 50% more than Los Angeles at every tier except the largest, where the gap narrows to 45%. The specifications and the transfer allowance are the same on both sides.

| Plan | Los Angeles | Hong Kong | Difference |
| --- | --- | --- | --- |
| TINY (1 vCPU, 1GB) | $1.99 | $2.99 | +$1.00 |
| STARTER (2 vCPU, 2GB) | $3.99 | $5.99 | +$2.00 |
| MEDIUM (2 vCPU, 4GB) | $5.99 | $8.99 | +$3.00 |
| LARGE (4 vCPU, 8GB) | $10.99 | $15.99 | +$5.00 |

You are paying for the data center location, not for extra bandwidth or disk. Whether that is worth $1 to $5 a month depends on where your users sit, and one caveat applies: BageVM states plainly on the order page that these plans come with **no China mainland optimization guarantee**. The Hong Kong, Japan and Singapore locations are Asian data centers at Asian latency, not CN2 or CMI routes, so buying Hong Kong specifically to speed up visitors inside mainland China is likely to disappoint. Buy it because Singapore or Hong Kong is genuinely closer to your audience, or because you need an Asian IP for a service that checks region.

### The Japan plan that isn't on the pricing page

The pricing page lags behind the catalog. The order page for Japan Standard LARGE shows 4 vCPU, 4GB RAM, 50GB SSD, 15TB of transfer at 5000Mbps in and out, 1 IPv4 plus 1 IPv6, at **$25.99/month** with no setup fee. That configuration appears nowhere on the pricing page, and the checkout requires you to acknowledge the no-China-optimization condition before ordering. Treat the pricing table as a starting point and check the order page for the region you want. 👉 [Check the Japan Standard LARGE order page](https://www.bagevm.com/cart.php?a=add&aff=71&pid=76)

## What the monthly price does not cover

The pricing page advertises that CPU, transfer, storage and RAM are bundled into one price, and that holds for the base plan. The restrictions are the part worth reading.

- **Port 25 is blocked.** No outbound mail from the VPS. If email delivery is part of the plan, this rules the provider out entirely rather than costing extra.
- **Outbound port 22 is blocked by default.** The order page states this explicitly. Git over SSH to an external host, rsync to another server and similar workflows need a support ticket to unblock. The provider reportedly opens it on request.
- **CPU is shared, with an 80% ceiling.** Average usage across any continuous six-hour period is not supposed to exceed 80%. Long compiles, batch transcodes and sustained inference will run into that rule.
- **Extra IPs and native IPs are paid options.** Both appear on the order page as selectable add-ons. The captured order summary showed $0.00 because nothing was selected, so the surcharge depends on what you pick.

This is the same pattern the rest of the market uses, and the add-ons are usually where the real bill lands. IONOS advertises VPS hosting "from $2/month" without publishing which configuration that price refers to, then charges **$5/month per additional IPv4 address**, **$6/month** for a Plesk Web Host Edition license, and Acronis cloud backup from **$0.065/GB/month**. At VPS.org, daily backups add **30%** to the plan price, so a $10 server becomes $13, and the $2.50 entry plan is IPv6-only with IPv4 as a **$2/month** add-on. BageVM's base plans already include one IPv4, which is the item most likely to cost you $2 to $5 elsewhere. 👉 [Compare BageVM's included IPv4 and plan pricing](https://www.bagevm.com/pricing.php?aff=71)

## Cost per gigabyte of RAM, against the bigger names

Stripping the plans down to RAM cost makes the positioning obvious. Los Angeles LARGE at $10.99 for 8GB works out to **$1.37 per GB of RAM**, with 4 vCPU, 50GB SSD and 10TB of transfer attached. Los Angeles TINY is $1.99 per GB. Hong Kong LARGE is $2.00 per GB.

Managed and cloud competitors sit several times higher, and they include things BageVM does not:

- VPS.org lists 4 vCPU with 8GB RAM, 160GB SSD and 4TB of transfer at **$40/month**, which is $5.00 per GB of RAM. It bills hourly with a 672-hour monthly cap, offers a 30-day refund window and does not support downgrading a plan because disks cannot shrink.
- DigitalOcean's shared-CPU Droplets start at **$4/month**, and its premium shared tier is **$7/month** for 1GB RAM, 1 vCPU, 25GB NVMe and 1TB of transfer. Dedicated CPU is a separate bracket entirely: CPU-Optimized starts at **$42/month** for 2 vCPU and 4GB, General Purpose at **$63/month** for 8GB, Storage-Optimized at **$131/month** for 16GB and 300GB.

A $4 or $7 entry price at a large cloud provider buys a small shared-CPU machine. Getting 8GB of RAM and 10TB of transfer for $10.99 is a different product category, and the trade is that you manage the server yourself, accept the 80% CPU rule and live without port 25.

## First term vs renewal: the number that decides your real monthly cost

Headline prices are frequently first-term prices. Pair Networks shows how large the gap can be, and the structure is worth internalizing even though the page is dated April 2024 and the figures should be re-checked before anyone relies on them. VPS Select is listed at $30/month on a 36-month term, paid in full at **$1,080** at signup, and it renews at **$40/month ($477/year), billed every three years**. Over six years the total is $1,080 plus $1,440, or $2,520, which averages **$35/month** rather than $30. The terms state that the discounted rate applies to the first term only, and monthly billing gets no discount at all.

Apply that arithmetic to any cheap VPS before committing. BageVM's order page presents a billing-cycle selector and a "Total Recurring Monthly" line, with no separate renewal rate published on the page. Confirm what the second cycle costs before you pay for a year or more upfront. A $2.99 plan that renews at $5.99 is still cheap. A $2.99 plan that renews at $11.98 is a different purchase, and only the checkout page or support can tell you which one you are buying. 👉 [Open BageVM's order page to see the billing cycles](https://www.bagevm.com/pricing.php?aff=71)

## Which BageVM plan fits which job

- **Static site, small blog, DNS, a monitoring probe:** Los Angeles TINY at $1.99. 1GB of RAM runs nginx comfortably and 1TB of transfer is more than a personal site will use.
- **WordPress with a cache plugin, or a small WooCommerce store:** STARTER at $3.99 (2 vCPU, 2GB) in Los Angeles. The extra gigabyte matters more than the extra core once PHP and MySQL share the box.
- **Docker containers, n8n-style automation, a small Postgres or MySQL instance, a lightweight game server:** Los Angeles LARGE at $10.99. Four cores and 8GB give you room for several containers, and 10TB of transfer removes bandwidth from your list of worries.
- **Asian audience or an Asian IP requirement:** Hong Kong TINY at $2.99 for one site, Hong Kong MEDIUM at $8.99 if you need 4GB.
- **Mail server:** none of these plans. Port 25 is blocked and the provider's policy is not built around mail delivery.
- **Sustained heavy compute:** none of these plans either. The 80% six-hour average rule points you toward a dedicated-CPU product, which at DigitalOcean starts at $42/month.

## Questions worth asking before you pay

**Does a plan include IPv4?** Yes, one IPv4 address and one IPv6 address per plan, stated on the order page. That is not universal, which is why it is worth checking.

**Can I run a mail server?** No. Port 25 is blocked, and outbound port 22 is blocked by default as well. Ask support to open 22 if your workflow needs it.

**What is the refund policy?** Neither the pricing page nor the order page states a refund window, so ask sales before paying annually. For reference, VPS.org offers 30 days on a first purchase and excludes domain registrations.

**Will the price rise on renewal?** The pricing page does not publish a renewal rate and warns that listed prices may lag behind adjustments. Get the second-cycle price in writing before a long prepay.

**Is a control panel included?** The order page lists operating system templates (Debian, Ubuntu, AlmaLinux, Rocky Linux) and no panel license. Assume you are managing the server over SSH unless the order page says otherwise.

**Do I get China-optimized routing?** No. BageVM states no China mainland optimization guarantee on the order page, and the Asian locations are standard data center routes.

## Final selection rules

Match the plan to the workload and ignore the upgrade ladder: a single site needs Los Angeles TINY at $1.99 or Hong Kong TINY at $2.99; a CMS with a database needs STARTER at $3.99; anything running containers or multiple services belongs on LARGE at $10.99, which is the best value per gigabyte of RAM on the page. Skip the provider entirely if you need outbound mail, sustained CPU, or a route into mainland China.

Two things to confirm at checkout: the renewal price for the billing cycle you select, and whether outbound port 22 needs to be opened for your workflow. Both are answerable before payment, and both change what the $1.99 headline actually costs you. 👉 [Start from BageVM's pricing page and pick a plan](https://www.bagevm.com/pricing.php?aff=71)
