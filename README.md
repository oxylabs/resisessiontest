# Residential Proxies Session Retention Tester

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=resisessiontest&utm_campaign=banner&groupid=877)

<a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=resisessiontest&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/🚀_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
<a href="https://developers.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=resisessiontest&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📚_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
<a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=resisessiontest&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📊_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
<a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/💬_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
<a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/▶️_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>

- [What this tool measures](#what-this-tool-measures)
- [Parameters](#parameters)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

## What this tool measures

Residential exit nodes are real devices, so a sticky session lasts as long as the device stays reachable. Oxylabs holds a session for up to 24 hours when the exit node allows it, but the useful number for a given country, city and workload is empirical: of a batch of sessions opened now, how many are still on the same IP ten minutes later?

This tool answers that. It opens a number of sticky sessions concurrently, checks the IP behind each one, waits, checks again, and reports the share that survived — a retention rate you can compare between locations or across times of day.

That matters for any flow that must stay on one IP from start to finish: a multi-step form, a logged-in area, a checkout, a paginated crawl where the site ties results to the session.

## Parameters

Tool to test % of sessions that manage to stay active for ~10 minutes.

Params:

    Required:
        -p string
            Oxylabs proxy password
        -u string
            Oxylabs proxy username

    Optional:
        -cc string
            country parameter (default "fr")
        -city string
            city parameter (default "nice")
        -iptarget string
            ip check target (default "https://ip.oxylabs.io")
        -sessions int
            sessions to test concurrently (default 100)

Example:
```
./resisessiontest -u myUsername -p myPassword -cc us -city los_angeles
```

## Practical use cases

| Use case | What the run tells you |
| --- | --- |
| Baseline retention | The share of sessions still alive after about ten minutes |
| Comparing locations | The same test run with different `-cc` and `-city` values |
| Sizing concurrency | How retention behaves as `-sessions` goes up |
| Verifying credentials | That the username and password open sessions at all |
| Checking the exit IP | The IP each session reports from `-iptarget` |
| Planning long flows | Whether a multi-step flow can rely on one sticky session |

## Why choose Oxylabs?

- **One of the largest proxy pools on the market:** 175M+ residential IPs across 195 countries, with country, city, state, ZIP, ASN and coordinate-level targeting.
- **Protocols you already use:** HTTP, HTTPS, SOCKS5 over TCP and UDP, and HTTP/3 over MASQUE, authenticated with a username and password or by whitelisting your IP.
- **Stability you can plan around:** an average 99.95% success rate on residential traffic, with 24/7 system maintenance by in-house engineers.
- **Ethically sourced:** the residential pool is built from informed, consenting participants, and Oxylabs is a founding member of the Ethical Web Data Collection Initiative.
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### How long does a sticky session last?

Up to 24 hours where the exit node stays available, and that is a ceiling rather than a promise — real devices drop off. This tool measures what actually happens for your parameters.

### How is a session kept?

With the `sessid` parameter in the proxy username. The same `sessid` returns the same exit IP for as long as the session holds; a new value starts a new one. See the [session control documentation](https://developers.oxylabs.io/products/proxies/residential-proxies/session-control?utm_source=github&utm_medium=referral&utm_content=resisessiontest&groupid=877).

### Why does retention differ between locations?

Because pool size and device behaviour differ. A large country at a busy hour holds sessions better than a narrow city filter in the middle of the night.

### Does a dropped session mean something is wrong?

No. Residential IPs come from devices that go offline; some attrition is expected. The number worth watching is the rate, and whether it changes.

### What should I do if a flow needs a guaranteed stable IP?

Use a product built on static addresses — [ISP Proxies](https://oxylabs.io/products/isp-proxies?utm_source=github&utm_medium=referral&utm_content=resisessiontest&groupid=877) or [Datacenter Proxies](https://oxylabs.io/products/datacenter-proxies?utm_source=github&utm_medium=referral&utm_content=resisessiontest&groupid=877) — rather than a sticky residential session.

## Learn more

- [Residential Proxies](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=resisessiontest&groupid=877) — the pool these sessions come from
- [Session control](https://developers.oxylabs.io/products/proxies/residential-proxies/session-control?utm_source=github&utm_medium=referral&utm_content=resisessiontest&groupid=877) — `sessid`, rotation and session lifetime
- [Location settings](https://developers.oxylabs.io/products/proxies/residential-proxies/location-settings?utm_source=github&utm_medium=referral&utm_content=resisessiontest&groupid=877) — the `cc` and `city` parameters used here
- [ISP Proxies](https://oxylabs.io/products/isp-proxies?utm_source=github&utm_medium=referral&utm_content=resisessiontest&groupid=877) — static addresses when a session must not change
- [Pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=resisessiontest&groupid=877)
- [Web scraping tutorials](https://github.com/oxylabs/web-scraping-tutorials) — the full index of Oxylabs tutorial repositories

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=resisessiontest&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
