# Project memory

## Product intent & audience

- Production-ready site that includes marketing/analytics instrumentation (Google Analytics `gtag` is present and expected to be available at runtime).
- Site includes `tel:` phone links as conversion points worth tracking.

## Brand personality & voice

- Not yet inferred beyond the global design instructions in `.bolt/prompt` (beautiful, non-templated, production-quality output).

## Visual design & UX direction

- Stack: Vite + React (JSX, Tailwind CSS, lucide-react icons); avoid adding extra UI/icon/theme packages unless required.
- Analytics interactions are part of UX: click events on phone links fire a custom GA `call_click` event with `link_url` and `page_path` (documented in index.html inline script).

## Decisions, constraints & rationale

- Call-click tracking implemented via a global capture-phase `document` click listener injected inline in `index.html` just above `</body>` — chosen so it covers all `tel:` links on any page without wiring per-component handlers.
- Tracker defensively checks for `gtag` availability and uses event delegation (`closest('a[href^="tel:"]')`) to avoid rebinding on route changes.
- Build's prerender step fails in this environment due to missing Chrome; the main build output is valid and this failure is pre-existing/unrelated to feature changes.

## Open questions & assumptions

- Assumes GA is loaded globally on all pages (script no-ops otherwise).
- Untested whether other pages' HTML needs the same script if additional entry HTML files exist.
- No other conversion events (e.g., form submissions, emails) tracked yet — may be desired later.