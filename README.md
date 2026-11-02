# December Handover, demo page

Single static HTML file. No build step, no dependencies.

## Deploy

```bash
cd vercel-demo
vercel --prod
```

Then paste the deployed URL into `[DEMO_LINK]` in `proposal.txt` and
`proposal_upwork.txt`.

## Local preview

```bash
npm run dev    # http://localhost:4321
```

## Notes

`vercel.json` sets `X-Robots-Tag: noindex, nofollow` on purpose. The page names
a real company and quotes a real brief, so it should not be indexed. The link
still works for anyone who has it.

The page carries no live data and no fee figures. Hours only, so a change to the
rate never requires a redeploy.
