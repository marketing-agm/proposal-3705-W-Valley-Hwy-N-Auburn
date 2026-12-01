# AGM Real Estate Group Commercial Proposal Micro-Site: 3705 W Valley Hwy N, Auburn

**CONFIDENTIAL: proposal material. Private repository. Do not make public.**

A digital micro-site version of AGM's *Proposal for Management Services · Commercial Property*, prepared
for FONPEE, LLC for 3705 W Valley Hwy N, Auburn, WA 98001. Each proposal slide is its own page in a
single-file static site (`index.html`, no build step, no dependencies). Fonts load from Google Fonts;
everything else is inline.

This repo is a copy of the 838 Seneca Ave SW proposal (`marketing-agm/commercial-seneca-ave-sw`), with the
same design, the same sections and the same house voice, and the copy tailored to this property.

## What this is
A single Cover page (letter, property plate and contents), then nine sections:

1. The Property · 2. Your Team · 3. The First 90 Days · 4. Day-to-Day Management · 5. Reporting &
the Owner Portal · 6. Investment Strategy · 7. Track Record · 8. Management Fees · 9. Agreement &
Contact.

## Sources for the property copy
- **JLL marketing brochure** (2026): four buildings totalling 48,350 SF, 5.59 acres (4.75 usable), M-1
  zoning, building specifications, site features and access. The cover and property photograph
  (`assets/3705-w-valley-hwy-n.jpg`) is the brochure's aerial.
- **King County Assessor**, parcel 022104-9098, 2026 valuation year: legal description, land area,
  zoning, assessed value ($9,660,400) and the 15% wetland note.
- **Papé Material Handling letter of intent**, tenant response dated 2026-10-26, and the **draft Real
  Property Lease** (FONPEE, LLC to Papé Material Handling, Inc., tenant draft v1, effective date
  "November __, 2026"): term, rent, deposit, options, ROFO, the maintenance split, insurance, taxes,
  Landlord's Work, the tenant's initial improvements and the environmental provisions.

The lease was a draft when this proposal was written. Wherever the proposal states a lease term it
says "draft lease" or "drafted", and every lease figure should be checked against the lease as signed.

## Local preview
Open `index.html` in a browser. That's it. Deep-link a section with the URL hash, e.g.
`index.html#strategy`.

## PDF version
`AGM-3705-W-Valley-Hwy-N-Management-Proposal.pdf` is a landscape PDF of the whole proposal, 23 pages, with the
site's design intact: the navy and blue rail repeats on every page and each slide flows onto as many
pages as it needs. It has bookmarks, page numbers, clickable contents and working phone and email links.

The cover has a Download PDF button that links to this file, so the file has to sit in the repo root
under this name.

The PDF is a snapshot, so rebuild it whenever the proposal changes:

```
node scripts/build-pdf.js
```

It needs node, `playwright` with its Chromium, and python3 with `pypdf` and `reportlab`. The script
serves the repo on a private local port, prints each slide on its own at 1440 x 1113 px (the 11 : 8.5
ratio of a landscape Letter page), then `scripts/merge-pdf.py` joins them. Any link in the PDF to a
file on the site is written against `https://proposal-3705-w-valley-hwy-n-auburn.pages.dev` unless
`SITE_URL` is set.

## Deploy to Cloudflare Pages (AGM standard pattern)
1. Cloudflare dashboard → **Workers & Pages → Create → Pages → Connect to Git** → select this repo.
2. Settings: Framework preset **None** · Build command **(empty)** · Build output directory **/**
3. Every push to `main` auto-deploys production; every branch/PR gets its own preview URL.

## Access
The proposal has no password screen. It is a static page, served as is, so anyone with the link can
read it. `_headers` sets `noindex` so search engines skip it.

## Analytics (PostHog)
Analytics is off until a key is pasted in. To turn it on, paste the **Project API Key** (PostHog, Settings, Project, starts with `phc_`) into the
marked block in the `<head>` of `index.html`, replacing `phc_REPLACE_WITH_YOUR_PROJECT_API_KEY`, and
set the host to the US or EU address. The key is a public, client-side key, so it is safe to commit.

Once on, it tracks:
- **Visits**, a virtual `$pageview` per section (the URL carries the `#section` hash).
- **Tab navigation**, a `tab_click` event with `to`, `from` and `method` (`nav_tab`, `pager`,
  `rail_ticker`, `keyboard`, `brand`).
- **Time on each tab**, a `section_time` event with `section`, `section_label` and `seconds`.
- **Everything**, `autocapture`, session replays and click and scroll heatmaps.

All events are tagged with `proposal: commercial-microsite`.

## Operational notes
- `_headers` enforces `noindex` and security headers at the edge.
- Placeholder styles are kept: a value still to be supplied renders as an amber `[bracketed]` chip
  (`<span class="tbd">`) and an unfinished page can carry a dashed amber `.tbd-note`. The proposal ships
  with none. See `CONTENT-TODO.md` for the release check.
- **Agreement button.** No Auburn management agreement PDF exists yet, so the Ready to Proceed button
  ("Request the Agreement") opens an email to Cindy Miller. To publish an agreement instead, add the PDF
  to the repo root and point the button's `href` at it with a `download` name, as the Seneca site does.
- The final management agreement form is to be reviewed by counsel before it is sent for signature.
- **Old links keep working.** `#letter` and `#contents` resolve to the Cover, `#technology` to
  Reporting, `#insurance` to Fees and `#contact` to Agreement, via the `ALIAS` map in the routing script.
- **Printing.** A print stylesheet renders every section in order with the nav, rail, pager and the
  amber placeholder highlights suppressed, so the owner can save or forward a clean PDF.
- Fee figures carry over from the Seneca proposal: $750/month until lease commencement, then 3% of
  gross rents with a $1,500 monthly minimum, and $1,500 one-time onboarding. At $70,000 a month, 3% is
  $2,100. Confirm them before this goes to Ownership.
