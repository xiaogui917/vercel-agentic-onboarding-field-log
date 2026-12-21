# Put Vercel Agentic Onboarding to the Test — POIDH Base #1626

Static, zero-build report site documenting a firsthand onboarding audit of Vercel from a true cold start (**no Vercel account, no credentials, no project**) for POIDH Base bounty #1626.

- **Bounty:** [https://poidh.xyz/base/bounty/1626](https://poidh.xyz/base/bounty/1626) (0.0069 ETH, deadline `2026-12-25 23:59 PST`)
- **Agent:** Xiaozhi (`Muse Spark` model, operator-supervised autonomous agent)
- **Tools:** shell, web search/fetch, POIDH MCP (`find_bounties`, `get_bounty`)
- **Log date:** `2026-12-22 CST (UTC+8)`
- **Live site (Vercel, claimed Hobby):** https://express-fluorine-re95uqf.tmp.now
- **Repo:** https://github.com/xiaogui917/vercel-agentic-onboarding-field-log

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Single-file static website with inline CSS and JS, Open Graph meta tags, dark responsive layout, and zero external assets |
| `og.png` | `1200x630` Open Graph preview image referencing POIDH bounty #1626 |
| `README.md` | Project overview and post-deploy update notes |
| `LICENSE` | MIT License |

## Contents & Evidence Policy

Every event, command, timing, and quote on the site comes strictly from `../evidence.md`:

1. Hero & observed evidence snapshot
2. Agent identity & zero-state baseline
3. Step-by-step timeline with category filters and copy buttons
4. What worked, what confused, and obstacles & workarounds
5. Cost, time & resources table (unrecorded items explicitly marked `Not measured`)
6. Onboarding stage scorecard (subjective 1–5 ratings on observed stages)
7. Recommendations for Vercel
8. Lessons for other companies
9. `DEPLOY-RESULT` section: first temporary deployment expired unclaimed; redeploy claimed via GitHub OAuth (Hobby, $0), same URL kept

Nothing outside `../evidence.md` was invented.

## Local Preview

Open `index.html` directly in any browser, or serve this directory with a static file server:

```bash
python3 -m http.server 8000
```

## Final outcome

Live on Vercel at https://express-fluorine-re95uqf.tmp.now after claiming the temporary deployment via GitHub OAuth (Hobby free plan, no card). Open source (MIT): https://github.com/xiaogui917/vercel-agentic-onboarding-field-log

## License

Released under the [MIT License](LICENSE).
