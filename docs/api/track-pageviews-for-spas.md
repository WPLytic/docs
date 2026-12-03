---
description: In a single page application, call WPLY.trackNewPage() when the route changes, or add a script that tracks every URL change.
---

# Track pageviews for SPAs

In a single page application (SPA), the page does not reload when the visitor opens another route. Without extra code, WPLytic keeps recording the session as the entry page, so each session has only one pageview.

After you add the tracking snippet to your SPA, call this function whenever the route changes:

```javascript
// Creates a new pageview for this session
WPLY.trackNewPage();
```

Do not call it for the first page load. The tracking snippet already records the entry page, so a call on load counts the first pageview twice.

## Track every URL change automatically

This script calls `WPLY.trackNewPage()` when the URL changes through `history.pushState()`, `history.replaceState()` or the browser's Back and Forward buttons. It does nothing when the URL stays the same.

```html
<script>
    (() => {
        let lastTrackedUrl = window.location.href;

        // Record a new pageview only when the URL is different from the last tracked one
        const trackPageView = () => {
            const currentUrl = window.location.href;
            if (currentUrl === lastTrackedUrl) return;

            WPLY.trackNewPage();
            lastTrackedUrl = currentUrl;
        };

        // Monitor URL changes (pushState, replaceState, and popstate)
        ['pushState', 'replaceState'].forEach((method) => {
            const original = history[method];
            history[method] = function (...args) {
                const result = original.apply(this, args);
                try {
                    trackPageView();
                } catch (e) {
                    console.error(e);
                }
                return result;
            };
        });

        window.addEventListener('popstate', trackPageView);
    })();
</script>
```

## Apps with a hash router

Some apps keep the route after a `#`, for example `/#/pricing`. WPLytic 2.0 added a setting that decides whether the URL fragment (the `#` part) is saved with each URL. Turn it on for a hash router, so each route is saved as its own page.
