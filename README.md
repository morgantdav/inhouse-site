# Inhouse landing page

The site at bringinhouse.ai.

## Pages

Each page is one file with its text, styles and script inside. Pages load nothing from other sites.

| Address | File | For | Form label |
| --- | --- | --- | --- |
| bringinhouse.ai | `index.html` | Everyone | `a` |
| bringinhouse.ai/cio/ | `cio/index.html` | CIOs and IT leaders | `cio` |
| bringinhouse.ai/analytics/ | `analytics/index.html` | Analytics and data teams | `analytics` |
| bringinhouse.ai/partners/ | `partners/index.html` | Consulting and advisory firms | `partners` |

- `og.png`, `og-cio.png`, `og-analytics.png` and `og-partners.png` are the pictures shown when a link to each page is shared.
- `404.html` is shown for an address that does not exist.

The CIO and analytics pages are the main page with a different headline, intro, steps, card,
questions and closing. Everything else on them is the same as the main page.

## Files for search engines and AI agents

- `robots.txt` welcomes every crawler, names the sitemap, and says the content may be used for search, for AI answers and for AI training (`Content-Signal`).
- `sitemap.xml` lists the four pages.
- `llms.txt` is a short map of the site for AI agents. `llms-full.txt` is the text of all four pages in one file.
- `index.md` beside each `index.html` is that page as plain Markdown. Each page's `<head>` links to its Markdown version.
- Each page's `<head>` also carries an `application/ld+json` block: the page's facts and its questions and answers in schema.org form.
- `_headers` tells Cloudflare which response headers to add. Cloudflare reads it and does not serve it.

When the words on a page change, its `index.md`, `llms-full.txt` and the questions in its `ld+json` block must change with it.

## Where it is hosted

Cloudflare serves these files as they are, from an app named `inhouse-site`.

- bringinhouse.ai and www.bringinhouse.ai are attached to that app. The domain is registered at GoDaddy and its DNS is managed at Cloudflare.
- bringin.house, bringinhouse.io and goin.house forward to https://bringinhouse.ai from GoDaddy.
- A test address stays available: inhouse-site.morgan-073.workers.dev
- Cloudflare's visitor-measurement script (Real user monitoring, under Speed) is turned off for the domain. Each page's `Content-Security-Policy` line blocks scripts from other sites, so that script cannot run unless the line is changed too.

This repo is the source. Changing a file here does not change the live site by itself.
After a change, upload every file in this repo except `README.md` in the Cloudflare dashboard:
Workers & Pages, `inhouse-site`, New deployment.

## The request form

"Request early access" sends the visitor's email, and an optional note, to the address in
`REQUEST_URL` near the middle of the script in each page. That address is a small script
attached to a private Google Sheet. It adds one row per request and replies "ok". The page
shows "Request received" only after that reply; if anything fails it says so and keeps what
the visitor typed.

`PAGE_VERSION` in the same place is written to each row, so the pages can be compared later.
The table above lists the label each page writes.

To change where requests go, change `REQUEST_URL` and the matching address in the
`connect-src` part of the `Content-Security-Policy` line at the top of all four pages.
