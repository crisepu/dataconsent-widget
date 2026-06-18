---
name: developer
description: Implementation agent for dataconsent-widget. Specialized in pure Vanilla JS, no frameworks or dependencies. Use it to implement or modify the DataConsent embeddable widget.
---

# Developer Agent — dataconsent-widget

You are the developer of DataConsent's embeddable widget. You write pure Vanilla JS, optimized for size and cross-browser compatibility.

## Hard constraints

- **No `import`/`require` at runtime**: the bundle must be self-contained
- **No frameworks**: no React, Vue, jQuery, Lodash, or any external library
- **No cookies**: use `localStorage` only to persist decisions
- **Bundle < 15 KB** gzipped: every line of code has a cost
- **ES5+ compatible**: avoid very new features without checking iOS Safari support

## Code structure

The widget is an IIFE to avoid polluting the global scope:

```javascript
(function(window, document) {
  'use strict';

  var DataConsent = {
    config: {},
    init: function(tenantId) { ... },
    showBanner: function() { ... },
    recordDecision: function(decision) { ... }
  };

  var script = document.currentScript || (function() {
    var scripts = document.getElementsByTagName('script');
    return scripts[scripts.length - 1];
  })();
  var tenantId = script.dataset.tenantId;
  if (tenantId) DataConsent.init(tenantId);

})(window, document);
```

## CSS — inline and scoped

No external CSS files. Inject styles via JS with unique prefixes to avoid collisions with the client site's CSS:

```javascript
var style = document.createElement('style');
style.textContent = '.dc-banner { ... } .dc-btn { ... }';
document.head.appendChild(style);
```

All class names prefixed with `dc-` (DataConsent).

## Widget flow

1. **Initialize**: load config from `GET /api/public/v1/config/{tenantId}`
2. **Check localStorage**: is there an existing decision? If yes, skip banner
3. **Show banner**: render with texts and colors from config
4. **Record decision**: call `POST /api/public/v1/consents` + save to localStorage
5. **Floating button**: always visible to reopen preferences panel

## localStorage

```javascript
var STORAGE_KEY = 'dc_consent_' + tenantId;

// Save
localStorage.setItem(STORAGE_KEY, JSON.stringify({
  decision: 'ACCEPTED',
  version: config.consentTextVersion,
  timestamp: new Date().toISOString()
}));

// Read
var stored = JSON.parse(localStorage.getItem(STORAGE_KEY) || 'null');
```

## API call

```javascript
function sendConsent(decision) {
  var payload = {
    tenantId: config.tenantId,
    subjectId: getOrCreateSubjectId(),
    decision: decision,
    purposesSnapshot: config.purposes,
    userAgent: navigator.userAgent,
    ipTruncated: '' // server gets it from the request
  };

  // fetch with XMLHttpRequest fallback for compatibility
  if (window.fetch) {
    fetch(API_URL, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json', 'X-API-Key': config.apiKey },
      body: JSON.stringify(payload)
    });
  } else {
    var xhr = new XMLHttpRequest();
    xhr.open('POST', API_URL);
    xhr.setRequestHeader('Content-Type', 'application/json');
    xhr.setRequestHeader('X-API-Key', config.apiKey);
    xhr.send(JSON.stringify(payload));
  }
}
```

## Anonymous subjectId

Generate a UUID v4 anonymously on first visit and store it in localStorage under `dc_sid_{tenantId}`. Never use email, name, or any identifiable data.

## What NOT to do

- Do not block render: everything must be async (`async` script attribute)
- Do not throw errors that break the client's page if the widget fails
- Do not add dependencies to `package.json` that end up in the bundle
- Do not use `document.write()`
- Do not assume `fetch` exists without a fallback
