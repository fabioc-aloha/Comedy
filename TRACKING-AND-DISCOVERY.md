# Tracking and Discovery: Comedy

Prepared by the Fleet Tracker chat on 2026-12-19 for the Comedy
repo (fabioc-aloha/Comedy). Add this file to the repo root
alongside the tracker tag; the tracker chat did not push to this
repo because a fact-check and polish branch was in progress.

## Site identity

- **Site:** Comedy, https://fabioc-aloha.github.io/Comedy/
  (GitHub Pages, served from the `docs/` folder on master)
- **siteKey:** `comedy`
- **Consent mode:** `eu-opt-in` (explicit consent required for
  EU-timezone visitors; the timezone gate is a heuristic, not a
  GDPR compliance mechanism)
- **Registry:** `site-registry.json` in fabioc-aloha/analytics-correax

## Shared origin (important)

This site shares the origin `https://fabioc-aloha.github.io` with
Watchface Lab. The tracker's origin binding maps an origin to a
SET of siteKeys, so both sites may send from this origin, each
under its own key; any other key from this origin is rejected.
The browser Origin header carries no path, so the binding cannot
distinguish the two Pages sites beyond the claimed siteKey.

## Client form: hosted client

The page carries three pieces, all in `docs/index.html` plus one
file:

1. In `<head>`:

   ```html
   <script src="https://tracker.correax.com/client/v1/tracker.js" data-site-key="comedy" data-consent-mode="eu-opt-in"></script>
   ```

2. Immediately before `</body>`, the fleet consent aside
   (`#analytics-choice`, fleet-standard markup), and AFTER it:

   ```html
   <script src="client/tracker-bootstrap.js?v=hosted-1"></script>
   ```

   Ordering rule: the bootstrap must run after the aside exists
   in the DOM, or it finds no consent UI to wire and the bar
   never renders (this exact defect shipped on Coffee Origins
   and the Warehouse in December 2026).

3. `docs/client/tracker-bootstrap.js`: the fleet-standard slim
   bootstrap (consent wiring only). Byte-identical copies run on
   Watchface Lab (gh-pages branch, `client/tracker-bootstrap.js`)
   and Coffee Origins; copy it from either.

## Conversion goals

None registered. The page has no outbound-click surface the fleet
counts today; ask the tracker chat before adding one.

## Discovery health

Off (`discoveryHealth: false`), deliberately: the fleet health
checks fetch robots/sitemap/llms/homepage from the site's origin
root, which for a path-hosted site is a different site entirely.
Supporting path-hosted sites needs a registry `healthBaseUrl`
extension, recorded in the analytics repo TODO.

## Shared fleet rules

- Cookieless, first-party only; events go to
  tracker.correax.com. 365-day retention.
- Consent choice is stored per origin in the browser, so a choice
  made on one fabioc-aloha.github.io site does not carry to the
  other in practice (localStorage is shared per origin, and both
  sites use the same consent key name; a stored grant on this
  origin applies to both sites' clients).
