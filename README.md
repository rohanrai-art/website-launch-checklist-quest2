# Website Launch Checklist & Pre-Launch Audit

- **Prepared for:** Intermediate Track — Quest 2 (Internship)
- **Website Audited:** [Sukoru Specialty Coffee & Concept Store](https://sukoru.coffee/) (Kozhikode, Kerala)
- **Audit Date:** December 19, 2026
- **Overall Status:** Complete — Ready for Review

---

## Section 1: Small Business Website Launch Checklist

This standard operational checklist covers critical technical, operational, and user experience requirements prior to commercial website publication.

### 1. Domain & DNS Configuration
- [ ] Custom domain registered under a dedicated business account with auto-renew active.
- [ ] DNS records (A, CNAME) configured correctly to target host infrastructure.
- [ ] Canonical 301 redirects established (e.g., non-www to www or www to non-www).
- [ ] Business email routing authenticated via DNS (SPF, DKIM, and DMARC records verified).

### 2. SSL & Security
- [ ] Active SSL/TLS certificate installed and functioning.
- [ ] Forced HTTP to HTTPS redirection implemented sitewide.
- [ ] Zero mixed-content warnings across modern browser developer tools.
- [ ] Administrative interfaces secured with complex credentials and Two-Factor Authentication (2FA).

### 3. Backups & Recovery
- [ ] Automated database and filesystem backups scheduled (daily or weekly cadence).
- [ ] Redundant, off-site storage location configured for backup images.
- [ ] Pre-launch snapshot manually triggered, downloaded, and verified for baseline restoration.

### 4. Analytics & Tracking
- [ ] Google Analytics 4 (GA4) measurement tag implemented consistently across all page templates.
- [ ] Real-time visitor logging confirmed in analytics console.
- [ ] Conversion events configured for primary user goals (e.g., inquiry submissions, phone taps, newsletter opt-ins).
- [ ] Google Search Console account property created, ownership verified, and dynamic XML sitemap submitted.

### 5. SEO Basics
- [ ] Unique Title Tags (50–60 characters) and Meta Descriptions (150–160 characters) crafted for each target page.
- [ ] Single H1 element per document with logical descending hierarchy (H2, H3).
- [ ] Descriptive, accessibility-compliant alt attributes populated across all imagery.
- [ ] Human-readable, hyphenated URL slugs implemented without redundant parameter strings.
- [ ] `robots.txt` configuration validated to confirm search crawlers can index public assets.
- [ ] Custom, branded 404 error page published with clear recovery navigation back to primary pages.

### 6. Forms & Functionality
- [ ] All public inquiry, reservation, and newsletter forms transmit successfully without client-side or server errors.
- [ ] Form dispatch endpoints deliver messages reliably to intended business inboxes (verified not flagged as spam).
- [ ] Confirmation notifications or thank-you page redirects trigger appropriately post-submission.
- [ ] Form spam protection (reCAPTCHA, Cloudflare Turnstile, or honeypot fields) active.
- [ ] Site crawl completed to confirm absence of broken internal links, external links, or broken social profiles.

### 7. Mobile Responsiveness
- [ ] Viewport testing verified on compact mobile screens (375px), tablets (768px), and modern desktop resolutions (1440px).
- [ ] Zero unconstrained horizontal overflow or overlapping layout elements across responsive breakpoints.
- [ ] Base body typography maintained at 16px or higher for optimal legibility.
- [ ] Minimum tap target sizing (at least 48x48px) maintained for buttons, navigation links, and inputs.
- [ ] Direct action links (click-to-call `tel:` and click-to-email `mailto:`) verified operational on mobile handsets.

### 8. Site Speed & Performance
- [ ] Image assets compressed and served via modern formats (WebP or AVIF).
- [ ] Browser caching headers configured alongside minified production CSS and JavaScript bundles.
- [ ] Google PageSpeed Insights benchmarks evaluated (targeting scores of 80+ mobile and 90+ desktop).
- [ ] Core Web Vitals targets prioritized: Largest Contentful Paint (LCP) under 2.5s, Cumulative Layout Shift (CLS) under 0.1.

---

## Section 2: Applied Audit Results — Sukoru Specialty Coffee & Concept Store

*Audit Note: External checks were completed via publicly accessible front-end site details at [https://sukoru.coffee/](https://sukoru.coffee/). Internal items such as Backups, Analytics tags, and DNS dashboards are marked "Verify Internally" as standard technical practice when auditing a live storefront without direct backend/administrative credentials.*

| Category | Status | Findings & Observations | Recommended Action / Next Step |
| :--- | :--- | :--- | :--- |
| **Domain & DNS** | Pass | Uses clean branded domain `sukoru.coffee` with matching professional business email (`Info@sukoru.coffee`). | Verify domain auto-renew and confirm SPF/DKIM/DMARC records inside domain DNS dashboard. |
| **SSL & Security** | Pass | Site serves over HTTPS (`https://sukoru.coffee/`) securely with an active, trusted SSL certificate. | Confirm 2FA is enforced on CMS/hosting administrative accounts (requires internal dashboard access). |
| **Backups** | Verify Internally | Cannot confirm scheduled backup automation or off-site redundancy externally from the public storefront. | Verify automated weekly off-site backups are active via the underlying hosting provider. |
| **Analytics** | Verify Internally | Requires internal administrative access to Google Analytics and Search Console to validate operational status. | Confirm GA4 real-time incoming hits and ensure XML sitemap is submitted via Google Search Console. |
| **SEO Basics** | Pass | Structured page title ("Sukoru Specialty Coffee & Concept Store \| Kozhikode, Kerala"), clean heading hierarchy (Specialty Coffee, The Concept Store, The Living Room), and distinct geographic keywords. | Populate unique meta descriptions on secondary views and audit alt text across all photo gallery elements. |
| **Forms & Contact** | Pass | Direct business email (`Info@sukoru.coffee`) and social handle (`@sukoruconceptstore`) are prominent in the footer/connect sections. | Execute a full live test dispatch on any web forms or booking interfaces prior to upcoming marketing campaigns. |
| **Mobile Responsiveness** | Needs Spot-Check | Storefront layouts and architectural branding scale cleanly on modern mobile and desktop viewports. | Validate layout behaviors specifically at 375px mobile viewport widths; audit touch targets on navigation items. |
| **Site Speed** | Needs Spot-Check | Visually rich specialty coffee and concept store presentation contains several high-resolution hero images. | Run the live URL through Google PageSpeed Insights (`pagespeed.web.dev`) and compress static hero images into WebP format. |

---

## Section 3: Overall Summary & Priority Next Steps

### Launch Readiness: Live & Strong Foundation
The public-facing web deployment for [Sukoru Specialty Coffee & Concept Store](https://sukoru.coffee/) shows a secure, brand-aligned foundation. Core external parameters—including SSL implementation, clean domain architecture, local SEO signals, and contact channel clarity—pass initial review. Final operational sign-off requires addressing two front-end spot checks and verifying internal administrative configurations.

### Top 3 Priority Actions
1. **Performance & Asset Compression:** Submit `https://sukoru.coffee/` to Google PageSpeed Insights; evaluate mobile payload sizes and convert large hero media to compressed WebP format to maintain low LCP times.
2. **Hosting & Access Security Verification:** Access the hosting/CMS administrative console to confirm automated off-site backups are enabled and enforce multi-factor authentication (2FA) for all administrative logins.
3. **Analytics & Search Infrastructure Sign-Off:** Log into Google Analytics 4 to verify event processing in real time and verify that the XML sitemap index has been submitted and parsed inside Google Search Console.
