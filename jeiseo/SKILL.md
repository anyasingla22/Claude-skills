---
name: jeiseo
description: Use when helping a user configure, troubleshoot, or extend the JeiSEO WordPress plugin (SEO audits + AI content generation) — e.g. "set up JeiSEO", "why is my JeiSEO audit failing", "help me write a JeiSEO blog post prompt", "add a new audit check to JeiSEO".
---

# JeiSEO

Reference skill for working with [JeiSEO](https://github.com/Richardmsbr/jeiseo), a WordPress
plugin by Richard Sakaguchi that combines technical SEO auditing with AI-assisted content
generation ("Turn your WordPress into a complete marketing agency").

This skill does **not** vendor the plugin's source. JeiSEO is installed the normal WordPress
way (upload the plugin zip, or clone the repo into `wp-content/plugins/jeiseo`, then activate
it from the WordPress admin). Use this skill to help the user configure and use it once
installed, or to navigate its source if they're extending it.

## What the plugin does

- **SEO Audit Engine** — SSL check, XML sitemap, robots.txt, meta tags, heading structure,
  image alt-text, internal linking, mobile responsiveness, page speed, canonical URLs.
  Produces a 0–100 health score and tracks issues found vs. fixed. Works with **no API key**.
- **AI Content Generator** — drafts blog posts from a keyword (configurable length/tone),
  and auto-generates meta descriptions and image alt-text. Requires an API key (OpenAI or
  Anthropic/Claude) — configured under **JeiSEO → Settings**.
- **Dashboard** — health score, issues found/fixed, one-click quick actions.
- **Tiers** — Free: 4 audits + 3 AI generations/month. PRO: unlimited usage, auto-fix, weekly
  reports.

Requirements: WordPress 6.0+, PHP 8.1+. Framework-free, typed PHP properties.

## Source layout (for extending or debugging)

```
jeiseo.php              main plugin bootstrap
index.php               silence-only stub (WP convention)
uninstall.php           cleanup on uninstall
admin/                  dashboard, audit report, content generator, and settings views
includes/
  class-jeiseo-api.php       AI provider abstraction (OpenAI / Anthropic)
  class-jeiseo-license.php   free/PRO plan gating
  class-jeiseo-helpers.php   shared utilities
modules/
  audit/                     individual SEO checks + scoring
  content/                   AI generation, draft saving, history
assets/                      CSS/JS for admin screens
```

## Common tasks

- **"Set up JeiSEO"** — walk through installing the plugin (upload/clone to
  `wp-content/plugins/jeiseo`, activate), then point them to Settings to add an API key if
  they want AI content generation. Audits work without one.
- **"An audit check is wrong / failing"** — look in `modules/audit/` for the specific check
  (SSL, sitemap, robots.txt, meta tags, headings, alt-text, internal links, mobile, page
  speed, canonical) and trace its scoring logic.
- **"Add a new audit check"** — follow the existing pattern in `modules/audit/`; each check
  should contribute to the 0–100 health score and report pass/fail plus a fix suggestion.
- **"AI content generation isn't working"** — check `includes/class-jeiseo-api.php` for the
  provider abstraction and confirm an API key is set under JeiSEO → Settings; note the
  free-tier cap (3 generations/month) in `includes/class-jeiseo-license.php`.
- **"Write me a good prompt for the content generator"** — the tool accepts a keyword plus
  length/tone options; help the user phrase a keyword + tone combination that will yield a
  usable draft, keeping in mind it also auto-fills meta description and alt-text.

## Notes

- Third-party plugin, not maintained by Anthropic — verify current behavior against the
  live repo (https://github.com/Richardmsbr/jeiseo) before relying on details here, since the
  plugin can change.
- No WP-CLI commands, shortcodes, or REST endpoints are documented for this plugin as of this
  writing — all interaction is through the WordPress admin UI.
