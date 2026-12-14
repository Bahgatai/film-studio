FilmStudio — static preview
===========================

This is a static snapshot of the running app, rendered once against the seeded
database with the demo account (bahgat@filmstudio.app).

What works here
- The homepage, catalogue, genre pages, film pages, pricing and the customizer.
- The order page for a completed production: the real state machine, the stage
  audit trail, the per-stage budget and the cost ledger from the actual run.
- The studio, library, profile and operations pages, rendered with real data.

What needs the server
- Ordering, payment confirmation, publishing a film and signing in are API
  routes. They are not part of a static snapshot.
- Video playback is a placeholder: providers ran in mock mode, so the delivered
  master is simulated rather than encoded.

How to open it
- Upload the folder to any static host (Netlify drop, GitHub Pages, Cloudflare
  Pages, S3), or run "npx serve ." inside this folder.
