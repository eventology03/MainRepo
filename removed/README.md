# Removed pages

Pages taken off eventology.sa. Nothing in this folder is built or published.

- `legacy.tsx`: the previous homepage. Its "Selected Events" were samples, not real work.
- `tickets.tsx`: the Tickets page, hidden until there is a real event. Its prices are placeholders.
- `payment.tsx`: an unlinked "Payment Details" page with empty bank fields. This repository
  is public, so never write real bank details in it.
- `photos/`: the original service photos and logo mask, replaced on the site by smaller WebP versions.

To bring a page back, move its file to `src/routes/`. For Tickets, also add its links
back to `src/lib/nav-links.ts`, the `nav.links` labels in `src/lib/translations.ts`,
`src/components/site/DrawerNav.tsx` and the footer in `src/routes/index.tsx`.
