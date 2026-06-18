# dataconsent-widget — Project Context for Claude Code

## What is this repo

Embeddable JavaScript widget for **DataConsent**, MIT licensed. Distributed via CDN (Firebase Hosting). Allows any website to collect and record consents under Chile's Ley 21.719.

## Golden rules — non-negotiable

- **Pure Vanilla JS**: no frameworks, no runtime npm dependencies
- **Bundle < 15 KB** minified and gzipped — verify on every PR
- **Async loading**: must not block the client page render
- **No own cookies**: consent state stored in `localStorage`
- **Compatible with**: Chrome, Firefox, Safari, Edge (last 2 versions) + iOS Safari and Android Chrome

## Integration snippet

```html
<script>
  (function(w,d,s,id){
    var js = d.createElement(s);
    js.src = 'https://cdn.dataconsent.cl/widget.js';
    js.async = true;
    js.dataset.tenantId = id;
    d.head.appendChild(js);
  })(window, document, 'script', 'YOUR_TENANT_ID');
</script>
```

## External API — only integration point

The widget calls exclusively this endpoint from `dataconsent-app`:

```
POST https://app.dataconsent.cl/api/public/v1/consents
Content-Type: application/json
X-API-Key: {tenant apiKey}

{
  "tenantId": "uuid",
  "subjectId": "anonymous-hash",
  "decision": "ACCEPTED" | "REJECTED" | "REVOKED",
  "purposesSnapshot": [...],
  "userAgent": "...",
  "ipTruncated": ""
}
```

In local development: `http://localhost:3000/api/public/v1/consents`.

## Repo structure

```
dataconsent-widget/
├── src/
│   ├── widget.js          # main entry point
│   ├── banner.js          # consent banner component
│   ├── panel.js           # floating preferences panel
│   ├── api.js             # dataconsent-app endpoint call
│   ├── storage.js         # localStorage read/write
│   └── styles.js          # dynamically injected CSS (inline)
├── dist/                  # minified files (generated, do not edit)
├── test/
│   ├── unit/
│   └── integration/       # static HTML with embedded widget
├── docs/
│   └── tasks/             # backlog task prompts
└── .claude/
    └── agents/
```

## Useful commands

```bash
pnpm build          # generates dist/widget.js minified
pnpm dev            # local server with hot reload
pnpm test           # unit tests (Vitest + jsdom)
pnpm test:e2e       # Playwright tests on static HTML page
pnpm size           # verify bundle size (must be < 15 KB gz)
```

## Relationship with dataconsent-app

- Widget **consumes** the public API from `dataconsent-app`
- Widget config (texts, colors, purposes) is **downloaded** from `GET /api/public/v1/config/{tenantId}` on init
- Changes to the API contract must be coordinated across both repos

## UI Language

All text rendered by the widget (banner copy, button labels, etc.) comes from the tenant configuration downloaded from the API — it is not hardcoded in the widget itself. The widget is language-agnostic by design.
