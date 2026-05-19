---
title: Astro Server Islands
excerpt: Astro Server Islands allow specific parts of a page to be rendered on the server
date: 2026-05-17
author: Jane Doe
---

Astro Server Islands allow specific parts of a page to be rendered on the server at request time while the rest of the page stays static. This makes it possible to combine fast static pages with dynamic, server-rendered components.

They are useful for content that changes frequently or depends on the user, such as dashboards, authentication states, or live data. Unlike client-side hydration, Server Islands do not send extra JavaScript to the browser for those parts.

This approach keeps Astro’s static-first performance benefits while still supporting dynamic server rendering only where it is needed.
