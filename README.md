# Plainline

A clean, minimal HubSpot theme for consultants, engineers and small B2B service businesses.

![Plainline homepage](images/01-home-desktop.jpg)

| Warm color scheme | Blue color scheme | Phone |
|---|---|---|
| ![Warm scheme](images/09-home-warm-scheme.jpg) | ![Blue scheme](images/10-home-blue-scheme.jpg) | ![Phone](images/07-home-phone.jpg) |

# User guide

Plainline is a clean, minimal HubSpot theme for consultants, engineers and small B2B service businesses. This guide covers everything you need to build and rebrand a site with it. For every module field, see the [module reference](MODULES.md).

Live demo: https://jyanguas.com/plainline
Support: hello@jyanguas.com
License: MIT

---

## 1. Getting started

1. Install Plainline from the HubSpot Template Marketplace.
2. Go to Content › Website Pages › Create › Website page, choose the Plainline theme, and pick a template.
3. Open the theme settings (from the page editor, or Content › Themes › Plainline) and set your logo and colors. Every page updates.
4. Set up your menu in Settings › Content › Navigation menus, then pick it in the site header.

Every template starts with sample text and sample images so you can see the layout. Replace them with your own content before publishing.

---

## 2. Templates

- **Home:** hero, services, work, credentials, how it works and contact.
- **Work:** a page title and the full, filterable portfolio list.
- **Case study:** key facts, problem, approach, result, tools, gallery, a text and media section and a call to action.
- **Credentials:** every certification, grouped by issuer, with filter buttons and proof links.
- **About:** your story with a photo, how you work, and the tools you use.
- **Contact:** a HubSpot form and an optional meetings calendar, then an FAQ.
- **Landing page:** a campaign page with the minimal header and footer.
- **Page:** a standard page with a title, a text and image section and a call to action.
- **Blog listing and Blog post:** for HubSpot's blog.
- **System pages:** 404, 500, password prompt, search results and the email subscription pages. Assign them in Settings › Content.

---

## 3. Theme settings

All colors, fonts and spacing live here. Changing a setting updates every page.

**Colors**
- Page background, Alternate section background, Text, Muted text, Divider lines, Strong rule, Links.
- Dark section background, Text on dark sections, Muted text on dark sections.
- Use an accent color (off by default) and Accent color: small highlights such as eyebrow text and the current menu item.
- Status colors: used for portfolio status labels.
- Keep text at a contrast of 4.5:1 or more against its background. Each color's help text reminds you.

**Second colors and Third colors**
- Two extra palettes with the same fields (blue and warm by default). A page uses one when its Page settings › Color scheme is "Second colors" or "Third colors". Useful for a separate section, a campaign, or a site that shares the theme with a demo.
- Solid buttons use the Accent color when "Use an accent color" is on, otherwise the Text color.

**Typography**
- Heading font (its weight is the heading weight) and Body font: any Google font.
- Body text size, Heading size (compact, default or large) and Heading letter spacing.

**Layout**
- Maximum content width, Side padding, Section spacing (small, medium or large), Gap between cards, Corner radius.

**Buttons**
- Primary button style (solid or outline), Button corner radius, Button size.

**Logo**
- Logo (for light backgrounds), Logo for dark backgrounds (used in the footer), Logo width.
- If the Logo is empty, your HubSpot brand kit logo is used.

**Options**
- Keep the header visible while scrolling.
- Show "Built on HubSpot" in the footer.

---

## 4. Section backgrounds

Every content module has two shared settings:

- **Background** (Style tab): Page background, Alternate background or Dark. Dark sections switch all colors automatically, including buttons, links and forms. Alternate backgrounds between sections to keep them easy to tell apart.
- **Section ID (for links):** a short word such as `services`. A link to `#services` then jumps to that section.

---

## 5. Header and footer

The theme has three header and footer sets, chosen per page:

- **Main:** your usual header and footer.
- **Alternate:** a second, separate set with its own menu, logo and links. Use it for a microsite, a campaign area or a separate section of your site.
- **Minimal:** logo and button only, with a short footer. The Landing page template uses it by default.

**Color scheme per page:** in the same Page settings, **Color scheme** picks Theme colors, Second colors or Third colors. Header, footer, dark sections, buttons, links and forms all follow.

**To choose the set for a page:** in the page editor, open the sidebar's Contents tab, find **Page settings**, and set **Header and footer**. "Template default" means Main, or Minimal on the Landing page. While editing, a small grey note above the header shows which set the page uses (visitors never see it).

**Header settings:** Menu, Header button (text and link), Logo (optional override), Logo width (optional), Logo link, and labels for screen readers and the mobile menu.

**Footer settings:** Show logo, Logo for this footer (optional override), Logo width, Copyright owner (the year updates itself), Profile links, an optional footer menu, and Search engines (see section 8).

Headers and footers are global: editing one changes it on every page that uses it.

---

## 6. Modules

All modules have help text on every field. The ones worth knowing about:

- **Hero:** headline (the page's only H1), supporting text, two buttons, proof line, optional author line with a round photo, optional image. Size: Large for the homepage, Compact for inner pages.
- **Service cards:** 1 to 4 columns, each card with a lead line, what is included, footer text, a link, and an optional wide image or small icon.
- **Work list:** filter buttons are built from the categories you use. Status labels (Delivered, Building, Planned or your own) are editable. Limit how many show, and add a "See all" link for the homepage.
- **Credentials:** Strip mode shows your top badges with a "See all" link. Full mode shows everything, either as one grid or grouped by issuer, with filter buttons and a "Show all" button for long groups. Add a verification link to each credential: the badge becomes a proof link. Credentials past their expiry date hide themselves.
- **Steps:** numbered automatically, with an optional icon per step.
- **Contact:** pick a HubSpot form and add your HubSpot meetings link. The calendar loads only when visitors reach it. Without a form or calendar, the text spans the full width, and you can add a button such as "Email us".
- **CTA band:** heading, text, two buttons and an optional image.
- **Text and media:** text beside an image or a YouTube or Loom video. Videos load only when a visitor presses play.
- **Case study:** key facts, problem, approach, result with numbers, tools and a gallery.
- **FAQ:** questions open and close without JavaScript and add FAQ structured data. Turn the structured data off if a page has more than one FAQ.
- **Testimonials and Logo strip:** start empty on purpose. Add only real quotes and real logos. They stay hidden on the live page until they have content.
- **Stats row:** a few real numbers with labels.
- **Comparison table:** 2 or 3 options. Type "yes" or "no" for a check mark or a dash. On phones, rows stack.

Sections (Hero, Services, Work, Credentials, How it works, Contact, Call to action) are ready-made combinations you can drop into any page from the editor.

---

## 7. Forms

Plainline styles both kinds of HubSpot forms:

- **Legacy forms:** fully styled by the theme (underline fields, labels above).
- **Forms from HubSpot's new form editor:** the theme sets the fonts, label and text colors and the submit button. HubSpot draws the fields, checkboxes and error messages.

Tips:
- Remove the form's own heading and description in the form editor when the section already has a heading. It also makes the page faster.
- Forms on dark sections switch their text and button colors automatically.

---

## 8. SEO and structured data

- Fill in each page's **meta description** in page settings.
- The **footer › Search engines** setting adds Organization or Person structured data to your homepage, using the footer's Copyright owner as the name and your profile links. Choose "A person" for a personal site.
- **FAQ** modules add FAQPage structured data, and **blog posts** add Article structured data automatically.
- Each page has one H1, from the Hero module.

---

## 9. Performance and accessibility

- Images lazy-load below the fold. SVG images always load immediately because they are tiny.
- Videos and the meetings calendar load only when needed.
- Menus, dropdowns and filters work with a keyboard, and focus is always visible.
- Motion is reduced for visitors who ask for it.
- HubSpot's own scripts (analytics, forms, CAPTCHA) affect Lighthouse scores. CAPTCHA on a form lowers "Best practices" because of third-party cookies.

---

## 10. Free HubSpot plan

Plainline works on HubSpot's free CMS tools. Nothing needs HubDB, memberships, smart content or serverless functions. On the free plan, HubSpot shows its own "Built on HubSpot" badge, and site search may not be available.

---

## 11. Support and license

- Questions and bug reports: hello@jyanguas.com
- License: MIT. You can use, change and redistribute the theme, including on client sites.
