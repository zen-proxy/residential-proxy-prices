# Residential proxy prices compared

What residential proxies cost per GB at 11 providers, copied from each provider's own pricing page. Every price was checked on **26 December 2026**.

The full table is a CSV you can open in Excel or Google Sheets, or load in code: [residential_proxy_prices.csv](residential_proxy_prices.csv).

We're [ZenProxy](https://zenproxy.io), and we're in the table too. That's why every row links to its source: check any price yourself before you buy.

## Price per GB at common amounts

The lowest price each provider publishes for exactly that amount. A dash means it doesn't publish one; the CSV has the amounts it does.

| Provider | 1 GB | 10 GB | 100 GB | 1 TB |
|---|---|---|---|---|
| [Bright Data](https://brightdata.com/pricing/proxy-network/residential-proxies) | $4.00 with coupon | – | – | – |
| [DataImpulse](https://dataimpulse.com/residential-proxies/) | – | – | – | $0.80 |
| [Decodo](https://decodo.com/proxies/residential-proxies) | $4.00 | $3.50 monthly | $2.75 monthly | $2.00 monthly |
| [Evomi](https://evomi.com/pricing) | – | – | $0.49 monthly | $0.79 |
| [IPRoyal](https://iproyal.com/residential-proxies/) | $7.00 monthly | $5.25 monthly | $4.55 monthly | $3.36 monthly |
| [LightningProxies](https://lightningproxies.net/pricing/residential-proxies) | $4.50 | – | $2.20 | – |
| [Webshare](https://www.webshare.io/residential-proxy) | $3.50 monthly | $2.75 monthly | $2.25 monthly | $1.50 monthly |
| [ZenProxy Residential Lite](https://zenproxy.io/proxies/residential) | $0.49 | $0.40 | $0.36 | $0.36 |
| [ZenProxy Residential Premium](https://zenproxy.io/proxies/residential-premium) | $2.49 | $2.20 | $1.59 | $1.20 |

Three more publish prices at other amounts:

- [NodeMaven](https://nodemaven.com/pricing/): $4.25 at 2 GB down to $2.85 at 200 GB, monthly
- [Oxylabs](https://oxylabs.io/pricing/residential-proxy-pool): $5.00 up to 3 GB, $4.00 up to 25 GB, $3.50 up to 142 GB and $2.00 from 1,250 GB, monthly
- [Proxy-Cheap](https://www.proxy-cheap.com/services/residential-proxies): $1.50 from 3 GB, $1.20 from 4 GB and $0.78 from 51 GB

"Monthly" means the price is for a plan that renews each month. The others are bought once or topped up as you go.

## What the price per GB leaves out

- **Cheap and premium pools aren't the same product.** ZenProxy Residential Lite and Evomi Core are budget pools. Compare budget with budget, and premium with premium.
- **Subscriptions bill every month,** whether you use the data or not. Pay-once data can cost more per GB, but nothing when you stop.
- **Data can expire.** DataImpulse, Evomi (pay as you go) and IPRoyal say theirs doesn't. ZenProxy's lasts 180 days.
- **Targeting differs.** Some plans only let you pick the country. Others add the city or the internet provider.
- **Discounts and tax.** Some prices need a coupon or are shown as a sale, and some leave out VAT. The notes column says which.
- **The site you're visiting matters most.** A cheap pool that gets blocked there costs more than a dearer one that works. Buy the smallest amount and test it first.

## The data

| Column | What it holds |
|---|---|
| `provider` | Provider, and the product where it sells more than one |
| `billing` | How that price is charged |
| `gb` | The amount the price is for (1,000 = 1 TB) |
| `usd_per_gb` | Price per GB in US dollars |
| `source_url` | The provider's own page |
| `checked_on` | The day it was checked |
| `notes` | Coupons, VAT, minimum orders and expiry |

```python
import csv

with open("residential_proxy_prices.csv", encoding="utf-8") as f:
    rows = [row for row in csv.DictReader(f) if row["gb"] == "100"]

for row in sorted(rows, key=lambda r: float(r["usd_per_gb"])):
    print(row["usd_per_gb"], row["provider"], row["billing"])
```

## Spotted a price that changed?

Open an issue with a link to the provider's pricing page and we'll update it. Any provider can be added, as long as its prices are public.

## More

- [The same comparison on our site](https://zenproxy.io/learn/residential-proxy-prices), with how to choose
- [Proxy code examples](https://github.com/zen-proxy/proxy-code-examples)
- [Static residential IP guide](https://github.com/zen-proxy/static-residential-ip-guide)

Data and text released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): reuse them, with a link back to ZenProxy. Provider names belong to their owners, and none of them endorse this list.
