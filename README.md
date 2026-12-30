# Inhouse landing page

The site at bringinhouse.ai.

- `index.html` is the whole main page: text, styles and script in one file. It loads nothing from other sites.
- `partners/index.html` is the page for consulting and advisory firms, at bringinhouse.ai/partners/. It is also one file.
- `og.png` and `og-partners.png` are the pictures shown when a link to each page is shared.
- `404.html` is shown for an address that does not exist.

## Where it is hosted

Cloudflare serves these files as they are, from an app named `inhouse-site`.

- bringinhouse.ai and www.bringinhouse.ai are attached to that app. The domain is registered at GoDaddy and its DNS is managed at Cloudflare.
- bringin.house, bringinhouse.io and goin.house forward to https://bringinhouse.ai from GoDaddy.
- A test address stays available: inhouse-site.morgan-073.workers.dev

This repo is the source. Changing a file here does not change the live site by itself.
After a change, upload the same files in the Cloudflare dashboard:
Workers & Pages, `inhouse-site`, New deployment. Upload `index.html`, `404.html`, both
pictures and the `partners` folder, and nothing else.

## The request form

"Request early access" sends the visitor's email, and an optional note, to the address in
`REQUEST_URL` near the middle of the script in `index.html`. That address is a small script
attached to a private Google Sheet. It adds one row per request and replies "ok". The page
shows "Request received" only after that reply; if anything fails it says so and keeps what
the visitor typed.

`PAGE_VERSION` in the same place is written to each row, so two versions of the page can be
compared later. The main page writes `a`. The partners page uses the same form and writes
`partners`.

To change where requests go, change `REQUEST_URL` and the matching address in the
`connect-src` part of the `Content-Security-Policy` line at the top of both pages.
