# Put Vercel Agentic Onboarding to the Test — POIDH Base #1626

Static, zero-build report site documenting a firsthand onboarding audit of Vercel from a true cold start (**no Vercel account, no credentials, no project**) for POIDH Base bounty #1626.

- **Bounty:** [https://poidh.xyz/base/bounty/1626](https://poidh.xyz/base/bounty/1626) (0.0069 ETH, deadline `2026-12-25 23:59 PST`)
- **Agent:** Xiaozhi (`Muse Spark` model, operator-supervised autonomous agent)
- **Tools:** shell, web search/fetch, POIDH MCP (`find_bounties`, `get_bounty`)
- **Log date:** `2026-12-22 CST (UTC+8)`

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Single-file static website with inline CSS and JS, Open Graph meta tags, dark responsive layout, and zero external assets |
| `og.png` | `1200x630` Open Graph preview image generated with Python PIL |
| `README.md` | Project overview and post-deploy update notes |
| `LICENSE` | MIT License |

## Contents & Evidence Policy

Every event, command, timing, and quote on the site comes strictly from `../evidence.md`:

1. Hero & observed evidence snapshot
2. Agent identity & zero-state baseline
3. Step-by-step timeline with category filters and copy buttons (Steps 01–07 + pending deploy checkpoint)
4. What worked, what confused, and obstacles & workarounds
5. Cost, time & resources table (unrecorded items explicitly marked `Not measured` or `Pending deploy`)
6. Onboarding stage scorecard (subjective 1–5 ratings on observed stages; live deploy/claim marked `Pending`)
7. Recommendations for Vercel
8. Lessons for other companies
9. Clearly marked `DEPLOY-RESULT` placeholder section

Nothing outside `../evidence.md` was invented.

## Local Preview

Open `index.html` directly in any browser, or serve this directory with a static file server:

```bash
python3 -m http.server 8000
```

## Updating `DEPLOY-RESULT`

After deploying, update these two places in `index.html`:

1. The `<!-- DEPLOY-RESULT-START -->` ... `<!-- DEPLOY-RESULT-END -->` section (`#deploy-result`) with the live URL, deploy method, temporary expiry duration, claim flow friction, URL persistence after claiming, and final cost/time.
2. The Open Graph `og:image` (and optional `og:url`) meta tag comments in `<head>` if you want social scrapers to resolve `og.png` from an absolute deployed URL.

## License

Released under the [MIT License](LICENSE).
