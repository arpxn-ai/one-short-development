# Browser, payment and launch verification

Use the agreed PDR and latest founder decisions as the acceptance criteria. For every material claim retain the version or commit, environment, date, expected behavior, observed behavior and a safe evidence link or artifact. Fix and retest failures as you find them.

## Review the rendered product

1. Open the real entry point in a browser. Walk every required page and transition at representative phone and desktop widths. Include a slow load or first tap, refresh, back navigation, interruption, repeat visit and existing-customer path where relevant. Verify the intended restart/resume policy with realistic browser behavior.
2. Compare screenshots against the approved reference at matching widths and states. Check actual text, alignment, spacing, line wraps, font family/weight, rendered colors, logo, image crop/load, mobile overflow, focus, contrast and tap targets. Check transition order, duration, and reduced-motion behavior where relevant. Scroll through each section. A screenshot of the hero cannot establish the rest of the site.
3. Use the real form, CTA, links and download controls. Confirm the buyer sees the correct price and currency from landing page through provider checkout and receipt. Check that earlier inputs carry through, and that missing or empty data has an honest display.
4. Open the delivered file from the customer's receipt or account in a fresh session. Check its content, branding, identity, readability and reuse permissions. Play an exported video with audio through the end and verify the exact final edit, format, dimensions and duration. Check generated assets for exact logo, claims and language. Hand over a clickable final artifact.
5. For claims central to the product, run a separate validity check. Consistent arithmetic across the UI and PDF establishes consistency. A promised measurement, certification or outcome needs its own evidence. Use original, supportable copy. A screenshot can specify presentation without substantiating review totals, demand or customer outcomes.

## Verify commerce and delivery

Trace one order from the customer action to the provider's authoritative confirmation, stored order/entitlement, fulfillment, email/receipt, later access, and analytics if in scope. Test cancellation, failed or delayed confirmation, duplicate notifications, refunded access and recovery. Use provider test mode for failure and replay cases. For subscriptions verify renewals and cancellation semantics. For a service, verify scheduling, operator notification, handoff and the delivered service artifact. For a free product use its actual activation/value event.

In production, use an authorized purchase, a provider-supported live verification, or a consented matching real order with version and timestamps. Never silently charge a card. State which steps a test transaction or earlier order proves. If the final live charge or delivery cannot be verified, mark that path open and report what the production evidence does establish. Separately reconcile gross charge, fees, ledger availability and bank payout only to the stage evidenced.

## Verify the release and its operation

- Verify deployment completion for the intended version on the public domain, DNS/TLS, working deep links and database-backed health. Inspect redacted logs, migrations, production settings and only the secrets' presence. Rewalk the critical customer flow from the public URL.
- Check measurement at the destination as well as the site. Follow a permitted event, with stable ID, consent, deduplication, actual value/currency and the right acquisition tag. A configured pixel or green build does not prove the provider received a purchase. For campaigns record activation, approval, schedule, actual delivery and spend separately.
- For scheduled fulfillment, observe a scheduled run on the selected plan if that behavior is required. A manual invocation proves a different step. Keep queued renders, deploys and exports open until the promised file or release exists. When waiting on a genuine external dependency, do safe independent work and give the smallest actionable blocker.
- Hand over the public URL, product or download link, evidence for the agreed customer path, operating instructions for support/refunds and recovery as relevant, and any unresolved items with owner and next check. If “launched” would conceal an unverified required capability, give the precise status, e.g. “Public site deployed. Live paid fulfillment awaits the provider's production credential.” A successful launch establishes availability. Revenue, ad return and sustained demand require later observations.
