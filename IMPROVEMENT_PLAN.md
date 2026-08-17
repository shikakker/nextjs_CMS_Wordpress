# Completion plan

1. Define actual scope from code: this is a small Pages Router Next.js experiment with one main page, default `api/hello`, CSS and configuration. Verify whether `pages/index.js` truly connects to WordPress before describing it as a CMS integration.
2. Inspect `pages/index.js` and `next.config.js` for WordPress endpoint/domain assumptions, fetch strategy and image configuration; document the exact content fields consumed.
3. Move any endpoint/base URL into documented environment configuration if currently hard-coded. Never place WordPress admin/application passwords in browser-visible `NEXT_PUBLIC_*` variables.
4. Add explicit loading/empty/error behavior for CMS unavailability and malformed/missing post fields so a failed WordPress request does not produce a broken page.
5. Sanitize/render CMS HTML safely. If post content is inserted as HTML, define the trust boundary and avoid blindly rendering untrusted markup.
6. Remove untouched starter artifacts such as `pages/api/hello.js`, Vercel logo/default copy and unused CSS once confirmed unused; keep the repository focused on the CMS experiment.
7. Add basic content semantics and accessibility: article hierarchy, meaningful link labels, image alt text from CMS data where available and responsive typography.
8. Add a small test/mock fixture for the WordPress response shape and verify rendering for success, empty data and API failure without requiring a live CMS in CI.
9. Pin/document the supported Node/Next version and verify a clean install/build. Upgrade dependencies only as far as necessary for a secure reproducible archival demo; do not turn a tiny experiment into an unnecessary migration project.
10. Rewrite README with verified architecture, required WordPress setup/API endpoint, local run/build commands, screenshot/demo if available and clear wording that this is a Next.js + headless WordPress integration experiment rather than a full CMS platform.
