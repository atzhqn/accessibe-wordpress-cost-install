# accessibe wordpress: how much does the plugin cost, how do you install it, and will it keep your site out of ADA trouble? (Plans, 7-day trial, and real reviews)

The WordPress plugin from accessiBe — officially called **Web Accessibility by accessiBe** — is free to install but free to use for exactly 7 days. After the trial, plans start at **$490/year or $49/month** (Standard tier, up to 1,000 unique URLs). Every feature sits behind that paywall; there is no permanent free tier. Below is the full plan list, the install steps for both WordPress.org and WordPress.com, a caching gotcha the official docs admit will make the widget invisible, and what actual users say in the plugin's review section.

> **Quick take:** Most personal blogs and small business sites fit the **Standard plan ($490/year or $49/month, up to 1,000 unique URLs)**. All four plans include identical features — you're only paying for page count. There's a 7-day free trial with no credit card, so you can test it before committing.
>
> 👉 [Start the 7-day free trial of accessWidget on your WordPress site](https://try.accessibe.com/nhnegj1mlx0q)

## What accessWidget actually does on a WordPress site

accessWidget is accessiBe's AI-powered accessibility layer. Once installed, it runs an automated audit of your site's code, remediates code-level accessibility issues, and re-scans every 24 hours — without modifying your source code. On the visitor side, it adds an accessibility interface where people can enlarge fonts, swap typefaces, adjust color contrast, and stop animations.

The company's pitch is ADA Title III and WCAG compliance. One detail worth knowing: accessiBe's own support documentation states compliance with **WCAG 2.1**, while its marketing blog references fixes against **WCAG 2.2 Level AA**. The two official sources don't agree on the version number, so treat whichever claim you care about with that in mind.

## accessibe wordpress pricing: all four plans

Plans are priced by the number of **unique URLs** on your site, not monthly traffic (despite what the WordPress.org FAQ page still says). Per accessiBe's support docs, each unique URL counts as one page, and URL-parameter variants count as the same page — so `domain.com/about` and `domain.com/about?ref=twitter` are one page, not two.

All plans include the same features: an accessibility statement and certification, screen-reader and keyboard navigation adjustments, the visitor-facing interface, monthly compliance audits, daily monitoring scans, and automatic cloud updates.

| Plan | Unique URLs covered | Annual price | Monthly price | Link |
| --- | --- | --- | --- | --- |
| Standard | Up to 1,000 | $490/yr | $49/mo | [Check Standard pricing](https://try.accessibe.com/nhnegj1mlx0q) |
| Large | Up to 10,000 | $1,490/yr | $149/mo | [See Large plan details](https://try.accessibe.com/nhnegj1mlx0q) |
| Huge | Up to 100,000 | $1,990/yr | $199/mo | [View Huge plan terms](https://try.accessibe.com/nhnegj1mlx0q) |
| Jumbo | Up to 1,000,000 | $3,490/yr | $349/mo | [Review Jumbo plan pricing](https://try.accessibe.com/nhnegj1mlx0q) |

One pricing discrepancy to flag: the WordPress.org plugin FAQ says plans start at "$490 a year (or $59/mo)," but accessiBe's own support and pricing pages list the Standard monthly rate as **$49**. The official pricing page is the more current source, so $49/month is the figure to plan around. Prices are as shown on accessiBe's public pages; confirm the final number at checkout.

## Monthly vs annual: what you actually save

Paying annually saves real money on every tier:

- **Standard:** $490/yr vs $588 billed monthly — save **$98/year** (~17%)
- **Large:** $1,490/yr vs $1,788 — save **$298/year**
- **Huge:** $1,990/yr vs $2,388 — save **$398/year**
- **Jumbo:** $3,490/yr vs $4,188 — save **$698/year**

If you're committed to the tool at all, annual is the rational default. The catch is cancellation notice, covered below.

## How to install it on WordPress.org (and WordPress.com)

**On self-hosted WordPress (WordPress.org):**

1. Download the .zip file from the plugin's page.
2. In your dashboard, go to **Plugins > Add New > Upload Plugin** and select the file.
3. Click **Install Now**, then **Activate**.
4. Sign up or log in to your accessiBe account inside the plugin.
5. Select your domain to start the 7-day trial.

AccessiBe says installation takes about two minutes. Alternatively, you can skip the plugin entirely and paste the implementation script accessiBe gives you into your site's settings — that route also unlocks the Advanced & Customized Installation option if you want the widget to match your brand design.

**On WordPress.com:** search for "accessibility" in the plugin marketplace, select Web Accessibility by accessiBe, install and activate, create an account (Google sign-in or email works), pick your domain, and the trial starts. From there you can use **Customize Widget** to match the icon to your site's design.

### The install problem nobody mentions: cache plugins

Here's a real trap, straight from accessiBe's own support docs: **if you install the plugin and don't see the widget on your site, a caching plugin is the most likely cause.** Cache plugins serve stored versions of your pages, so the changes never appear. AccessiBe specifically names **W3 Total Cache, WP Super Cache, WP Rocket, Hyper Cache, and Cachify** — if one of those is installed, refresh it or delete the cached files before assuming the plugin is broken.

Before spending money, it's worth testing the trial on your actual theme and setup:

👉 [Install accessWidget and start the free 7-day trial](https://try.accessibe.com/nhnegj1mlx0q)

## Auto-renewal and cancellation: the fine print

This is the part most coverage skips. accessWidget licenses **renew automatically by default**. To cancel, accessiBe's support documentation requires notice through the customer portal:

- **Yearly plans:** at least **30 days** before the end of the current license period
- **Monthly plans:** at least **15 days** before the end of the current period

If you cancel after the notice window, your license stays active until the next renewal cycle and you're charged for it. If the Cancel license option doesn't appear in your portal, you have to contact support by email or website chat. Public pages don't display a separate refund policy, so don't count on one — if you're unsure, decide within the 7-day trial window rather than after your card has been charged.

## What real users say in the plugin reviews

The plugin currently shows 33 reviews on WordPress.org, and they're genuinely split.

The most useful positive review (April 2024) is blunt about cost: *"Though pricey, we feel like this plugin is well done and it helps us create a website that is truly more accessible for all users."*

The negatives cluster around three themes:

- **Paywall frustration.** A 2024 reviewer noted *"All of its features are behind a paywall"* and questioned whether it belongs in the free directory at all. Another (2023) called it essentially a funnel into a paid service with nothing truly free — which matches how the product works.
- **Screen reader experience.** A 2025 reviewer reported that a screen reader user on a site they managed found the widget *"adds a layer of complexity for screenreader users,"* and pointed to publicly documented lawsuits involving overlay-based compliance claims. Their conclusion: *"there is no shortcut in accessibility."*
- **Reputation history.** In early 2021, WordPress.org removed roughly 33 five-star reviews from the plugin's page after accessibility consultant Joe Dolson documented suspicious account patterns among reviewers; WP Tavern covered the removal at the time. A 2022 review in the plugin's own section references this episode. AccessiBe has continued shipping the plugin since — v2.14 landed December 2, 2026 — but it's context worth having before you trust a wall of five-star ratings.

On the maintenance front: the plugin has been updated regularly, with several security-only releases between 2025 and 2026 (v2.12 in November 2025 fixed a documented vulnerability affecting versions up to 2.11). It holds 10K+ active installs and sits around #1,736 in the WordPress.org popularity rankings — a mid-tier plugin, not a runaway hit.

## Who this fits, and who should look elsewhere

accessWidget is a reasonable fit if you want an automated layer that handles common code-level issues and gives visitors adjustment controls, and you accept that it's a paid service with annual pricing in the hundreds of dollars. Sites with a handful of pages stay in the cheapest tier.

It's a poorer fit if:

- **You expect the widget alone to make you lawsuit-proof.** No overlay vendor — accessiBe, UserWay, OneTap, or others in this category — can credibly promise that, and some users report accessibility complaints persisting with such widgets installed. If you face hard compliance requirements (legal exposure, government or enterprise contracts), pair any automated tool with a manual accessibility audit by a specialist.
- **You need something free permanently.** This plugin has a 7-day trial and then a paid wall. Equalize Digital's Accessibility Checker and similar tools have free tiers if budget is zero.
- **Your audience relies heavily on screen readers.** The 2025 review above is one data point, but it reflects a broader, ongoing debate about whether overlays help or hinder screen reader users. A manual fix of your theme and templates is the slower but more fundamental route.

**Final decision rules:**

1. Up to ~1,000 unique URLs, want an automated layer → **Standard, annual, $490/year.**
2. Larger site or multiple properties → count your unique URLs (parameter variants don't count as extra pages) and pick the smallest tier that fits.
3. Unsure whether the widget works with your theme → run the 7-day trial first, and check that a cache plugin isn't hiding it.
4. Compliance is a legal requirement, not a preference → treat this as one layer, and budget for a human audit alongside it.

If that matches what you're after:

👉 [Try accessWidget free for 7 days on your WordPress site](https://try.accessibe.com/nhnegj1mlx0q)
