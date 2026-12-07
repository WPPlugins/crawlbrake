=== CrawlBrake ===
Contributors: thedigitalpeeps, freemius
Tags: ai crawlers, bot blocker, woocommerce performance, gptbot, server load
Requires at least: 6.2
Tested up to: 7.1
Requires PHP: 7.4
Stable tag: 1.0.4
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

See how much server time AI crawlers and bots cost you, and stop them from hammering add-to-cart, filter and search URLs, without hurting SEO.

== Description ==

More than half of all web traffic is now automated, and AI crawlers are the fastest-growing part. They don't just read your pages. They follow every **add-to-cart link, product-filter combination and search URL**. None of those pages can be cached, so each hit makes WordPress and WooCommerce run PHP and database queries for a "visitor" who will never buy anything.

Hosting companies have seen a single AI crawler send millions of add-to-cart requests to one store in a day. The result: slow checkouts, PHP workers maxed out, and hosting upgrades you didn't need.

`robots.txt` only *asks* bots to stay away. **CrawlBrake enforces it.**

= What CrawlBrake does (free) =

* **Shows you the problem**: a dashboard with every bot that visits, how many requests it made, how much PHP time it used, and how much server time CrawlBrake saved.
* **Blocks bots on expensive URLs only**: cart actions, `?add-to-cart=`, wishlist/compare, `wc-ajax`, checkout, product filters and sorting, site search, comment-reply links and parameter-stuffed URLs. Bots still see your normal pages, so **Google rankings and AI-search citations are untouched**.
* **Controls each kind of bot separately**: search engines, AI search assistants (ChatGPT search, Claude, Perplexity), AI training crawlers (GPTBot, ClaudeBot, CCBot, Bytespider, Meta…), SEO tools, link previews and unidentified scrapers. For each one: allow, block expensive URLs, or block completely.
* **Runs very early**, before WooCommerce loads carts, sessions or product queries, so a blocked request costs a fraction of a page render.
* **Monitor mode**: see exactly what would be blocked before switching protection on.
* **Writes matching robots.txt rules** so polite crawlers stop asking.
* **Safe by design**: real browsers, logged-in users and IPs you allowlist are never blocked. robots.txt, sitemaps and llms.txt always stay reachable.
* No account, no external service, no data leaves your site.

= CrawlBrake Pro =

* **Fake-Googlebot detection**: verifies search-engine crawlers by forward-confirmed reverse DNS and blocks impostors that copy Google's user agent.
* **Rate limiting** per bot and IP, so even crawlers you allow can't flood you.
* **Edge rules generator**: ready-to-paste Cloudflare WAF, Nginx and Apache/LiteSpeed rules that stop bots *before WordPress loads*.
* **Custom URL rules** for your own expensive pages (calendars, booking, faceted directories).
* **Weekly email report** and **CSV export** of the activity log.
* Priority support.

Start a 14-day free trial of Pro from **CrawlBrake → Upgrade** inside your WordPress dashboard. No card needed.

== Installation ==

1. Install and activate CrawlBrake from Plugins → Add New.
2. Open **CrawlBrake → Dashboard**. Protection starts at once with safe defaults.
3. Optional: under **CrawlBrake → Settings**, choose **Monitor only** first if you want to review the log before blocking anything.

== Frequently Asked Questions ==

= Will this hurt my SEO? =

No. With the default settings search engines can crawl every normal page. They are only kept away from URLs Google itself recommends not crawling (cart actions, faceted filters, internal search).

= Will it stop my site appearing in ChatGPT, Claude or Perplexity answers? =

Not with the defaults. AI search and assistant bots can read your normal pages. If you want, you can block AI *training* crawlers completely while still allowing AI *search*.

= Does it work without WooCommerce? =

Yes. Search, comment-reply and parameter protection help every WordPress site. Cart and filter protection apply when WooCommerce or a filter plugin is active.

= Can real customers be blocked? =

CrawlBrake only acts on requests whose user agent identifies them as a bot, crawler or scripting client. Normal browsers and logged-in users are never blocked.

= I use Cloudflare. Do I still need this? =

Cloudflare sees the request; CrawlBrake knows which URLs are expensive on your site. The free version blocks inside WordPress. Pro generates Cloudflare rules from your settings, so the blocking moves to the edge.

= What does "server time saved" mean? =

CrawlBrake measures how long allowed bot requests take to render on your server and multiplies that by the number of requests it blocked. It's an estimate, but it is based on your own server's timings.

== Screenshots ==

1. Dashboard: bot requests, blocked share and server time saved.
2. Per-category policies.
3. Activity log of blocked requests.
4. Pro: Cloudflare / Nginx / Apache rule generator.

== Changelog ==

= 1.0.4 =
* Security: the user agent, request URI and request time are sanitized before use and before being stored in the activity log.

= 1.0.3 =
* Code quality: database queries use identifier placeholders, server values are unslashed and sanitized, and translations load automatically from WordPress.org.

= 1.0.2 =
* Activity log history is now configurable up to 365 days for everyone.

= 1.0.1 =
* Housekeeping for the WordPress.org release.

= 1.0.0 =
* Initial release.
