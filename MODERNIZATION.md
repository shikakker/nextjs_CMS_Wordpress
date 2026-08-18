# Next.js + WordPress CMS — Modernization Roadmap

This repository contains an actual Next.js application structure (`pages/`, `public/`, `styles/`) with Next.js 12.1.4 and React 18. It is suitable for technical modernization rather than archive-only treatment.

## 10 tasks

1. Audit the existing pages and data-fetching code to document exactly how WordPress content is consumed before changing the architecture.
2. Upgrade Next.js/React incrementally from the historical Next.js 12 stack, checking breaking changes rather than jumping versions blindly.
3. Decide whether the Pages Router should be retained or migrated to the App Router based on actual product needs; migration is not a portfolio goal by itself.
4. Move WordPress base URLs and environment-specific configuration into documented environment variables if any are currently hard-coded.
5. Add robust loading, empty, network-error and malformed-CMS-response states to content views.
6. Add runtime/schema validation around WordPress API responses so UI assumptions fail predictably.
7. Add automated tests for content mapping and the primary page rendering path before major refactoring.
8. Add current CI for lint/test/build and verify the project can produce a clean production build.
9. Audit metadata, semantic HTML, image handling, caching/revalidation and Core Web Vitals for a content-driven site.
10. Rewrite the portfolio documentation around the verified architecture and product behavior, including screenshots and a clear explanation of why headless WordPress + Next.js was used.

## Engineering priorities

The highest-value improvements are reproducibility, API resilience, tests, build verification and a controlled framework upgrade. Cosmetic dependency churn should come after those foundations.

## Portfolio framing

This can credibly demonstrate headless CMS integration and frontend implementation if the repository's page/data code verifies those behaviors. Avoid adding generic claims such as AI, dashboards, admin tooling or search unless they are actually implemented.