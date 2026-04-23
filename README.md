# Royal Links Audit — Chrome Extension

**Free link auditor for Chrome — find affiliate links, tracking parameters, unsafe target="_blank", nofollow, and every link attribute on any web page in one click.**

[![Download](https://img.shields.io/badge/Download-royalplugins.com-blue?style=for-the-badge)](https://royalplugins.com/royal-links/chrome/)

## About

Royal Links Audit is a free Chrome extension that inspects every link on the current page and reports on the attributes that matter for SEO, security, affiliate disclosure, and performance. Click the toolbar icon and get a categorized breakdown of every `<a>` element — internal vs external, nofollow vs dofollow, sponsored vs UGC, new-tab vs same-tab, and which ones carry tracking parameters.

The tool is useful for content audits, affiliate-disclosure compliance checks, security reviews (finding `target="_blank"` links missing `rel="noopener"`), and SEO link-juice analysis. It runs entirely locally in the browser with no account, no server round-trip, and no data collection.

Every finding is linked back to the specific element in the rendered page and copy-paste-ready for tracking sheet workflows. Export options include CSV for spreadsheet analysis and JSON for programmatic pipelines.

## Features

- Full link inventory on any page
- Internal vs external classification
- `rel="nofollow"` / `sponsored` / `ugc` detection
- `target="_blank"` without `rel="noopener"` security warnings
- Tracking parameter extraction (utm_*, fbclid, gclid, mc_cid, etc.)
- Affiliate link detection from known parameter patterns
- Broken-link candidates (javascript:, empty href, mailto: missing recipient)
- Anchor-text distribution and duplicate detection
- CSV and JSON export
- Runs fully local — no account, no server round-trip, no tracking

## Royal Links for WordPress

For WordPress sites, the [Royal Links plugin](https://royalplugins.com/royal-links/) adds link shortening, click tracking, auto-linking from keyword rules, and cloaked affiliate URLs. A free version is available on [WordPress.org](https://wordpress.org/plugins/royal-links/).

## More Royal Plugins

- [GuardPress](https://royalplugins.com/guardpress/) — WordPress security hardening
- [SiteVault](https://royalplugins.com/sitevault/) — WordPress backups and migration
- [SEObolt](https://royalplugins.com/seobolt/) — SEO toolkit for WordPress
- [Royal Affiliates](https://royalplugins.com/royal-affiliates/) — Affiliate program management
- [Royal Access](https://royalplugins.com/royal-access/) — Accessibility toolbar and WCAG fixes

## Free WordPress Tools

- [SERP Preview](https://royalplugins.com/tools/serp-preview/) — Preview Google search result snippets
- [Meta Tag Checker](https://royalplugins.com/tools/meta-tag-checker/) — Analyze page meta tags
- [Schema Validator](https://royalplugins.com/tools/schema-validator/) — Validate structured data markup
- [HTTP Headers Checker](https://royalplugins.com/tools/http-headers-checker/) — Inspect HTTP response headers

## Disclaimer

Royal Links Audit is provided as-is without warranty of any kind. The tool inspects the DOM at the moment the audit is triggered, so links added dynamically after the initial audit will not appear until a re-run. Affiliate-parameter detection matches known patterns and may miss custom or obfuscated tracking systems.

---
<p align="center">
  <strong>Built by <a href="https://royalplugins.com">Royal Plugins</a></strong><br/>
  Lightweight, security-first WordPress plugins.<br/>
  © 2026 Royal Plugins. All rights reserved.
</p>
