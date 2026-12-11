# MaksCo Cabinet Refacing

Website for MaksCo Cabinet Refacing, cabinet spray refinishing in Morden, Winkler and the Pembina Valley, Manitoba.

- `site/` is the whole website: a static page (`index.html`), photos and logo in `assets/img/`, and the shared animation engine in `_shared/`.
- `research/` holds the customer-language notes and the verified Google and Facebook reviews used in the copy.

## Run locally

```bash
python3 -m http.server 8765 --directory site
```

Then open http://localhost:8765.

## Deploy

Vercel is connected to this repository. Every push to `main` deploys to production automatically.

## Quote form

Set `FORM_ENDPOINT` near the bottom of `site/index.html` to a webhook URL (for example a HighLevel inbound webhook) to capture leads. Until then the form falls back to opening a text message to Maks on phones, or showing his number on desktop.
