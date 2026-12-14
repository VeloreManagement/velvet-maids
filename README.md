# Velvet Maids

Velvet Maids maid service website, built in Claude (chat: "Website HTML test for GitHub").

## Files

- `index.html` — the self-contained preview build (originally `velvet-maids-preview.html`). One file, no build step: public pages, booking flow, client portal, professional portal, admin, Test Console, and the legal pages, running on demo data in the browser.
- `velvet-maids.zip` — the full project as built: the Next.js app (69 pages), plus `preview/index.html`, a GitHub Pages workflow, and its own README. Unzip it to work on the real app.

## Preview

- GitHub Pages is **not enabled yet**: this repository is private, and GitHub requires a paid plan for Pages on a private repository (checked in Settings → Pages on Dec 14, 2026). The repo was kept private on purpose.
- To get the live preview link, either upgrade the account plan, or make the repository public. Then go to **Settings → Pages → Build and deployment → Source: Deploy from a branch**, branch `main`, folder `/ (root)`, and **Save**. The preview will be at https://veloremanagement.github.io/velvet-maids/
- Local preview (works now): download `index.html` and open it in a browser, or run `npx serve .` in this folder and open the local address it prints.

## Notes

- The preview shows the look and business flow only. There is no real server, database, sign-in, payment, or ID check behind it; data resets when the page reloads. Testing logins, payments, and ID checks needs the full app from `velvet-maids.zip` (local setup or a host such as Vercel).
- Placeholder details from the build (contact email, phone, service area, prices, brand name) still need replacing with the real business details.
- Note that a GitHub Pages site can be opened by anyone who has its link, even when the repository is private.
