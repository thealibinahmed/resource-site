# UofT Medicine Guide — Rebuild

A multi-page rebuild of the original Lovable export, repositioned as a structured, semi-official guide for incoming UofT MD students rather than a casual blog.

## What changed (high level)

- **Tone & framing.** Reworked from "everything I wish I knew" voice to a clear, dependable upper-year guide. Hero copy is welcoming and direct: *Welcome to UofT Medicine — What Comes Next.*
- **Visual identity.** UofT brand-aligned palette: official UofT Blue (`#002A5C`) as primary, with a warm gold accent (`#FFB81C`) for emphasis. Off-white paper background, serif display type, restrained sans for body — feels academic and trustworthy.
- **Housing redesigned.** Replaced the vague "most-used section" treatment with a structured neighborhood-first decision tool: commute time, rent ranges, vibe, trade-offs, and named buildings.
- **Official resources integrated.** Direct links to `applymd.utoronto.ca/accepting-your-offer` (Post-Acceptance) and `md.utoronto.ca/registration-requirements-requests` (with the mid-June refresh note) inline where they matter.
- **Visual content.** Real UofT campus imagery via Unsplash CDN. Clearly-marked `<MediaPlaceholder />` slots throughout for your own 2T9 cohort photos/videos.

## File structure

```
src/
├── pages/
│   ├── Index.tsx              # Home — welcome + section overview + manifesto
│   ├── PostAcceptance.tsx     # Post-acceptance checklist + official links
│   ├── Housing.tsx            # Neighborhood decision tool + buildings
│   ├── Finances.tsx           # LOC, budgeting, bursaries
│   └── Handbook.tsx           # CPC / CBL / CEEs / shadowing decoded
├── components/
│   ├── MediaPlaceholder.tsx   # Drop-in slot for 2T9 photos/videos
│   ├── ResourceCallout.tsx    # Highlighted official-resource link block
│   └── SectionHeader.tsx      # Reusable section heading
├── data/
│   ├── neighborhoods.ts       # Housing data — neighborhoods + buildings
│   └── checklist.ts           # Post-acceptance checklist items
└── styles/
    └── theme.css              # UofT-branded CSS variables (drop into index.css)
```

## To integrate

1. Copy `src/pages/*` over your existing `src/pages/Index.tsx` and add the new pages.
2. Add the new components under `src/components/`.
3. Add `src/data/` files.
4. Merge `src/styles/theme.css` into your existing `src/index.css` (or replace the `:root` block).
5. Confirm your router (likely `App.tsx` from Lovable) has routes for `/`, `/post-acceptance`, `/housing`, `/finances`, `/handbook`. If not, update accordingly.
6. Replace `<MediaPlaceholder />` instances with real cohort media as you collect it.

## Notes on imagery

- Unsplash images are referenced via direct CDN URLs (`images.unsplash.com/...`) — no auth, no bandwidth concerns for typical traffic. Photographer credit is included as `alt` text but you may want to add visible credit lines for production.
- For 2T9-specific shots, swap `<MediaPlaceholder kind="photo" label="..." />` with `<img src="..." />` or a `<video>` element.
