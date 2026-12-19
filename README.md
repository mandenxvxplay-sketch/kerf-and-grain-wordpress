# Kerf & Grain

Self-initiated WordPress block-theme portfolio project for a fictional joinery studio. Built and presented by Alieu Badou Jammeh, independent web developer.

![Kerf & Grain home page rendered in WordPress](01-home.jpg)

## What it demonstrates

- Editable Home and Contact templates using WordPress core blocks, without a page builder.
- Reusable service patterns, responsive layout rules, and design tokens in `theme.json`.
- Client-side validation with associated field errors, keyboard handling, and a local-only enquiry preview. The demo does not deliver messages.

[Contact screenshot](02-contact.jpg) · [Services screenshot](04-services.jpg) · [Browser QA and known limitations](QA.md)

## Review or install

- [Source review package](Kerf-and-Grain-v1.1.0-Code-Review.zip): editable theme files, documentation, screenshots and a short walkthrough.
- [Installable theme ZIP](kerf-and-grain-1.1.0.zip): WordPress 6.8+ and PHP 8.0+. On a disposable site, go to **Appearance → Themes → Add New → Upload Theme** and activate it. Set the title to **Kerf & Grain**. Create Home and Contact, make Home the static front page, assign the Contact page template, set post-name permalinks, and link both pages in the primary navigation. Use fictional form data.

To inspect the implementation, start with `theme.json`, `patterns/service-cards.php`, `templates/page-contact.html`, and `assets/js/enquiry-preview.js` in the source package.

Version 1.1.0. GPL-2.0-or-later. See the [license](LICENSE). The linked QA notes distinguish tested behavior from open mobile layout issues.
