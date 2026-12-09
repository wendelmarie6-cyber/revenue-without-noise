# Sprint 4 project review, 4 Dec 2026

**Reviewer:** Turing College STL (live review call)
**Score:** 100 / 100
**Graded against:** the five criteria of *Ship Your Own Online Shop*: the shop
works end to end (30), deployed and live (30), keys and environments handled
safely (20), documented and built the sprint's way (10), at least one optional
task shown working (10).

## What was done well

- Delayed payment methods (Klarna, Bancontact) are handled:
  `checkout.session.async_payment_succeeded` also turns an order paid. The rule
  lives in one pure file (`src/stripe/fulfilment.ts`) with unit tests, and it
  refuses a session that belongs to another order or pays a different amount.
- Prices live only in Payload and reach Stripe as `price_data` at checkout. The
  browser sends only a slug; the server looks the product up with visitor
  rights, so nobody can buy a draft or change the price.
- Nobody can write an order's status or Stripe fields through the admin panel
  or REST, so even the owner cannot set an order to paid by mistake.
- Development and live run on two Supabase projects; the live schema changes
  only through migrations run with `scripts/with-prod-db.sh`.
- The declined live purchase was proven from Stripe's own API: no
  `checkout.session.completed` arrived, order 15 stayed pending.
- The daily health check posts an unsigned webhook to the live site and expects
  a 400, so a broken signature check would turn the run red.

## What could be improved

All open; they come after the course.

| # | Suggestion | Where |
|---|---|---|
| 1 | Set Checkout `expires_at` to about 30 minutes and mark the order expired on `checkout.session.expired`; close orders whose delayed payment fails (`checkout.session.async_payment_failed`); add a small rate limit per visitor on Book. | `src/stripe/`, webhook route, Stripe endpoint events |
| 2 | Make the product photo required; the seed uploads the photo before it creates the product. | `src/collections/Products.ts`, `scripts/seed-offering.ts` |
| 3 | Allow deleting only pending orders (delete access returns a query on `status`); the checkout clean-up keeps working because the Local API skips access rules. | `src/collections/Orders.ts` |
| 4 | Run typecheck, lint and tests in GitHub Actions on every push; add a Playwright test that clicks Book and lands on `checkout.stripe.com`. GitHub turns scheduled workflows off after 60 days without activity in a public repository. | `.github/workflows/` |
| 5 | `/shop` is blank without JavaScript because the template's theme script hides the page until it runs. Remove the theme code (one palette for both themes), which also removes most manual `useCallback` hooks; then turn on the React Compiler. | template theme provider |
| 6 | On `/apply`, the email field is a text input and every error says "This field is required". Use an email input with its own message for a wrong address; remove the unused state and country fields. | form builder fields |
| 7 | Screen readers hear seven buttons that only say "Book" or "Become a member". Add the product name as hidden text in each button. | shop product cards |
| 8 | Nobody is told about a paid order or a new application until someone opens `/admin`, while the paid page promises an email. Add Payload's email adapter with Resend, called from the webhook and a form-submission hook; then a honeypot or Cloudflare Turnstile against bots. | webhook, form submissions |
| 9 | Claude Code reads `AGENTS.md` directly now: move the shop description into `AGENTS.md` and drop `CLAUDE.md` with its import. | repo root |
