# What It Costs to Run

The plugin itself is free. The AI behind it may not be. This page is about working out the bill before you find out the expensive way.

## The arithmetic

**One widget that loads = one API call.** There is no caching of questions, by design — the whole point is that every visitor gets a fresh one.

So:

```
calls per day  =  page views per day  ×  widgets on the page
```

A single widget on a page getting 1,000 views a day makes 1,000 calls a day, roughly 30,000 a month. Multiply that by your provider's per-request price to get a real figure. Rates change, so check your provider's current pricing rather than trusting a number from anywhere else, including here.

Two things inflate that count more than people expect:

- **Crawlers and bots.** The widget fetches on page load, so anything that renders your page — search crawlers, uptime monitors, preview bots, link scanners — triggers a generation.
- **"Next Question".** An engaged visitor might pull five or ten questions in one sitting, each a separate call.

## Keeping it down

**Self-host with Ollama.** The marginal cost per question is zero. You pay for hardware and electricity, not per request. If you want the widget on a high-traffic page, this is the answer. See **[[Set up Ollama]]**.

**Use a small, cheap model.** The jokes are a few dozen words. A large frontier model is not obviously funnier here than a small fast one, and can be an order of magnitude dearer.

**Put it on the right pages.** A 404 page, a thank-you page or a coming-soon page gets a fraction of the traffic of a home page, and the widget arguably fits better there anyway.

**Lower the rate limits.** They cap the worst case per visitor. They do not cap your total spend, but they stop one person burning through your budget. See **[[Rate Limits Explained]]**.

**Load on click instead of on load.** The widget currently fetches as soon as the page renders. If you want it to wait for a deliberate click, that is a code change rather than a setting — but it is the single biggest reduction available on a high-traffic page, because bots never click.

## What the rate limits do and do not protect

The limits are per visitor and per IP, not global. They stop one machine making thousands of calls. They do not stop a thousand machines making five each.

There is no built-in daily spend cap. If you need a hard ceiling, set one at your provider — most offer usage limits or budget alerts — rather than relying on the plugin.

## Caching does not reduce calls

A page-caching plugin or CDN caches your HTML, which saves PHP execution but does not save API calls: the widget fetches its question over a REST request at runtime, from every visitor, cached page or not.

That is deliberate. Cached questions would mean visitors seeing the same joke, which is the thing this plugin exists to avoid.

## A sensible way to start

Put the widget on one lower-traffic page. Leave it a week. Look at your provider's usage dashboard and at the page's view count, and work out the real cost per thousand views for your model and your audience.

Then decide whether it belongs on a busier page, or whether it is time to stand up Ollama.
