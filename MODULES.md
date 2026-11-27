# Plainline modules

Every field of every Plainline module, with the help text shown in the HubSpot editor. Back to the [user guide](README.md).

Every content module has two shared controls: **Section ID (for links)**, so `#id` links jump to it, and **Background** on the Style tab (page, alternate or dark). Dark sections invert colors automatically. All colors and fonts come from the theme settings.

| Module | Purpose |
|---|---|
| [Case study](#pl-case-study) | Case study: key facts, then problem → approach → result (with numbers) → stack, then a gallery. |
| [Comparison table](#pl-comparison) | Comparison table: 2–3 options. On phones each row becomes a stacked block with labels. |
| [Contact](#pl-contact) | Contact: heading, intro, response note, optional button, and an optional HubSpot meetings calendar beside a HubSpot form. Without a form or calendar the text spans the full width. |
| [Credentials](#pl-credentials) | Credentials. Strip: top badges in a row with a See all link. Full: every credential as one grid or grouped by issuer, with filter buttons, a Show all button per long group, dates and proof links. |
| [CTA band](#pl-cta-band) | CTA band: heading, text, up to two actions and an optional image, on a light, alternate or dark background. |
| [FAQ](#pl-faq) | FAQ: questions open with <details>, no JavaScript. Outputs FAQPage JSON-LD when enabled. |
| [Site footer](#pl-footer) | Site footer: dark band with logo, copyright, profile links, optional menu and optional HubSpot credit. |
| [Site header](#pl-header) | Site header: logo from theme settings, menu, optional button, accessible mobile menu. |
| [Hero](#pl-hero) | Hero: author line, eyebrow, H1, supporting text, two actions, proof line. Optional image. |
| [Logo strip](#pl-logo-strip) | Logo strip: real clients or tools only. Empty by default; nothing renders on the live page until a logo exists. |
| [Text and media](#pl-media) | Text and media: text beside an image or a click-to-load YouTube/Loom video. |
| [Page settings](#pl-page-settings) | Page settings: no visible output. The base layout reads these values (export_to_template_context) to pick the header and footer for this page. |
| [Service cards](#pl-service-cards) | Service cards: heading, optional intro, 1–4 columns of cards with an optional wide image or icon, optional note below. |
| [Stats row](#pl-stats) | Stats row: a few real numbers with labels. Optional; not placed on any template by default. |
| [Steps](#pl-steps) | Steps: numbered process with an optional icon per step. The numbers come from the list order. |
| [Testimonials](#pl-testimonials) | Testimonials: real quotes only. Empty by default; nothing renders on the live page until a quote exists. |
| [Work list](#pl-work-list) | Work list: filterable portfolio rows. Filter buttons come from the categories used. |

## Case study

<a id="pl-case-study"></a>Folder: `theme/modules/pl-case-study.module`

Case study: key facts, then problem → approach → result (with numbers) → stack, then a gallery.

Placed by default in: `templates/case-study.html`

| Field | Type | What it does |
|---|---|---|
| Key facts | list | Short facts shown at the top of the case study. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Label | text | Such as "Client", "Industry", "Timeline" or "Role". |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Value | text | The answer for this label. |
| Problem | group |  |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Heading | text | Heading for this part. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Text | rich text | Describe the situation before the work. |
| Approach | group |  |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Heading | text | Heading for this part. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Text | rich text | Explain the decisions, not every task. |
| Result | group |  |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Heading | text | Heading for this part. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Text | rich text | Lead with the outcome. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Result numbers | list | Optional numbers that show the result. Use the breadcrumb at the top of the sidebar to go back. |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;↳ Number | text | Such as "-40%" or "3 days". Use real numbers only. |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;↳ Label | text | What the number measures. |
| Tools used | group |  |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Heading | text | Heading for the tools list. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Tools | list | Shown as small labels. Use the breadcrumb at the top of the sidebar to go back. |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;↳ Tool | text | One tool or technology. |
| Gallery | group |  |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Heading | text | Heading for the gallery. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Images | list | Optional screenshots. Click an image to open it full size. Use the breadcrumb at the top of the sidebar to go back. |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;↳ Image | image | A screenshot or photo from the project. Add alt text that describes it. |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;↳ Caption | text | Optional short caption. |
| Section ID (for links) | text | Optional. A short word without spaces, such as "services". Links to #services then jump to this section. |
| Section style *(Style tab)* | group |  |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Background | choice | Pick a different background from the sections around it so sections stay easy to tell apart. Options: Page background, Alternate background, Dark. |

## Comparison table

<a id="pl-comparison"></a>Folder: `theme/modules/pl-comparison.module`

Comparison table: 2–3 options. On phones each row becomes a stacked block with labels.

| Field | Type | What it does |
|---|---|---|
| Heading | text | Main heading of this section. Keep it short. |
| Intro text | rich text | Optional text under the heading. |
| First column heading | text | Optional heading above the row labels. |
| Columns | list | Two or three options to compare. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Column heading | text | Name of the option. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Highlight this column | on/off | Marks one recommended option. |
| Rows | list | One row per feature or attribute. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Row label | text | What is being compared in this row. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ First column | text | Value for the first option. Use "yes" or "no" for a check or a dash. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Second column | text | Value for the second option. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Third column | text | Value for the third option, if there is one. |
| Labels | group | Words used for check marks and dashes. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Yes | text | Read out by screen readers for "yes". |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ No | text | Read out by screen readers for "no". |
| Section ID (for links) | text | Optional. A short word without spaces, such as "services". Links to #services then jump to this section. |
| Section style *(Style tab)* | group |  |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Background | choice | Pick a different background from the sections around it so sections stay easy to tell apart. Options: Page background, Alternate background, Dark. |

## Contact

<a id="pl-contact"></a>Folder: `theme/modules/pl-contact.module`

Contact: heading, intro, response note, optional button, and an optional HubSpot meetings calendar beside a HubSpot form. Without a form or calendar the text spans the full width.

Placed by default in: `sections/contact.html`, `templates/contact.html`, `templates/landing.html`

| Field | Type | What it does |
|---|---|---|
| Heading | text | Main heading of this section. Keep it short. |
| Intro text | rich text | Short text under the heading. |
| Response time note | text | Optional, such as "Reply within one business day." |
| Form | HubSpot form | Pick the HubSpot form visitors fill in. Both older forms and forms from the new form editor can be picked. Create forms in Marketing > Forms. |
| Meetings link | link | Optional. Your HubSpot meetings link, such as https://meetings.hubspot.com/your-name. The calendar loads when visitors reach this section. |
| Calendar title | text | Heading above the calendar. Hidden if there is no meetings link. |
| Button (optional) | group | An optional button under the text, for example "Email us" with a mailto link. Useful when there is no form or calendar. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Button text | text | Leave empty to hide this button. Keep it short, two to five words. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Button link | link | Where the button goes. Use #section-id to jump to a section on the same page. |
| Section ID (for links) | text | Optional. A short word without spaces, such as "services". Links to #services then jump to this section. |
| Section style *(Style tab)* | group |  |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Background | choice | Pick a different background from the sections around it so sections stay easy to tell apart. Options: Page background, Alternate background, Dark. |

## Credentials

<a id="pl-credentials"></a>Folder: `theme/modules/pl-credentials.module`

Credentials. Strip: top badges in a row with a See all link. Full: every credential as one grid or grouped by issuer, with filter buttons, a Show all button per long group, dates and proof links.

Placed by default in: `sections/credentials.html`, `templates/credentials.html`

| Field | Type | What it does |
|---|---|---|
| Display | choice | Strip suits the homepage. Full suits a dedicated credentials page. Options: Strip (a row of top badges), Full (every credential). |
| Full display layout | choice | How the Full display organizes credentials. Groups come from each credential's "Filter group", or its issuer if that is empty. Filter buttons work with both layouts. Options: One grid, Grouped, with a heading per group. |
| Badges per group before "Show all" | number | In the grouped layout, each group first shows this many badges and a "Show all" button for the rest. 0 shows every badge. |
| Heading | text | Main heading of this section. Keep it short. |
| "See all" link | group | Optional link beside the heading, for example to the full credentials page. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Button text | text | Leave empty to hide this button. Keep it short, two to five words. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Button link | link | Where the button goes. Use #section-id to jump to a section on the same page. |
| Number of badges in the strip | number | How many badges the strip shows. The first ones in the list are used. |
| Hide expired credentials | on/off | Credentials whose expiry date has passed are hidden automatically. |
| Filter | group | Filter buttons for the Full display. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Show filter buttons | on/off | Adds buttons to filter by issuer group. Only used in Full display. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ "All" button text | text | Text on the button that shows every credential. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Filter name for screen readers | text | Describes the filter buttons to screen reader users. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Result count text | text | Read out by screen readers after filtering. [count] is replaced by the number shown. |
| Labels | group | Small words used next to the credentials. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Issued label | text | Shown before the issue date in Full display. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Expires label | text | Shown before the expiry date in Full display. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Verify link text | text | Small underlined text under each credential that has a verification link. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ New tab notice | text | Read out by screen readers, because verification links open in a new tab. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ "Show all" button text | text | Button under a long group. [count] is replaced by the number of badges in the group. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ "Show fewer" button text | text | Same button after the group is opened. |
| Credentials | list | One entry per certification or badge. Put the most important first; the strip shows the first ones. Up to 120. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Badge image | image | The official badge, ideally square and at least 192 x 192 pixels. Alt text: the credential name. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Name | text | Full name of the certification or badge. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Issuer | text | Who issued it. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Filter group | text | Optional. Groups credentials under one filter button or group heading, such as the platform name. Uses the issuer if empty. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Date earned | date | Optional. Shown in Full display. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Expiry date | date | Optional. After this date the credential is hidden if "Hide expired credentials" is on. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Verification link (proof) | link | Recommended. Link to the official verification page, such as Credly, Trailblazer or HubSpot Academy. The badge and name become a link to it, which opens in a new tab. |
| Summary line | rich text | Optional small text under the badges, for example totals and links to verify on other sites. |
| Section ID (for links) | text | Optional. A short word without spaces, such as "services". Links to #services then jump to this section. |
| Section style *(Style tab)* | group |  |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Background | choice | Pick a different background from the sections around it so sections stay easy to tell apart. Options: Page background, Alternate background, Dark. |

## CTA band

<a id="pl-cta-band"></a>Folder: `theme/modules/pl-cta-band.module`

CTA band: heading, text, up to two actions and an optional image, on a light, alternate or dark background.

Placed by default in: `sections/cta.html`, `templates/about.html`, `templates/case-study.html`, `templates/credentials.html`, `templates/page.html`, `templates/work.html`

| Field | Type | What it does |
|---|---|---|
| Heading | text | Short heading for the call to action. |
| Text | text (multi-line) | Optional supporting sentence. |
| Main button | group | The main action, shown as a filled button. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Button text | text | Leave empty to hide this button. Keep it short, two to five words. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Button link | link | Where the button goes. Use #section-id to jump to a section on the same page. |
| Second link | group | Optional second action, shown as an underlined link. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Button text | text | Leave empty to hide this button. Keep it short, two to five words. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Button link | link | Where the button goes. Use #section-id to jump to a section on the same page. |
| Alignment | choice | Where the text sits. Ignored when there is an image. Options: Left, Center. |
| Image (optional) | image | A photo or illustration beside the text on large screens. Leave empty for a text-only band. |
| Section ID (for links) | text | Optional. A short word without spaces, such as "services". Links to #services then jump to this section. |
| Section style *(Style tab)* | group |  |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Background | choice | Pick a different background from the sections around it so sections stay easy to tell apart. Options: Page background, Alternate background, Dark. |

## FAQ

<a id="pl-faq"></a>Folder: `theme/modules/pl-faq.module`

FAQ: questions open with <details>, no JavaScript. Outputs FAQPage JSON-LD when enabled.

Placed by default in: `templates/contact.html`, `templates/landing.html`

| Field | Type | What it does |
|---|---|---|
| Heading | text | Main heading of this section. Keep it short. |
| Questions | list | Each question opens to show its answer. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Question | text | Write it the way a visitor would ask it. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Answer | rich text | Keep answers short. Links are fine. |
| Add FAQ structured data | on/off | Helps search engines understand the questions. Use it on one FAQ section per page only. |
| Section ID (for links) | text | Optional. A short word without spaces, such as "services". Links to #services then jump to this section. |
| Section style *(Style tab)* | group |  |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Background | choice | Pick a different background from the sections around it so sections stay easy to tell apart. Options: Page background, Alternate background, Dark. |

## Site footer

<a id="pl-footer"></a>Folder: `theme/modules/pl-footer.module` (used in the global header/footer only, not in the module picker)

Site footer: dark band with logo, copyright, profile links, optional menu and optional HubSpot credit.

Placed by default in: `templates/partials/footer-alt.html`, `templates/partials/footer-landing.html`, `templates/partials/footer.html`

| Field | Type | What it does |
|---|---|---|
| Show logo | on/off | Shows the "Logo for dark backgrounds" from the theme settings next to the copyright line. |
| Logo for this footer (optional) | image | Leave empty to use the "Logo for dark backgrounds" from the theme settings. Use a light logo; the footer is dark. |
| Logo width | number | Display width of the footer logo. 40 suits a square logo; use about 120 for a wide wordmark. |
| Copyright owner | text | Your name or company name. The footer shows "© [current year] [this text]". The year updates by itself. |
| Profile links | list | Links to your profiles elsewhere, such as LinkedIn. Shown as plain text links. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Link text | text | The site name, for example "LinkedIn". |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Link | link | The full address of your profile. |
| Profile links label | text | Name of the profile links list for screen readers. |
| Show a footer menu | on/off | Adds a second menu, for example for privacy and legal pages. |
| Footer menu | menu | Pick the menu to show. Manage menus in Settings > Content > Navigation menus. Only top-level items are shown. |
| Footer menu label | text | Name of the footer menu for screen readers. |
| Search engines | group | Adds structured data to the homepage so search engines know who runs the site. It uses the Copyright owner as the name and the Profile links as official profiles. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Who is behind the site | choice | Pick "A person" for a personal or consultant site. Nothing is added while Copyright owner is empty. Options: A company or organization, A person (freelancer, consultant), Don't add this information. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Job title | text | Only used for a person, such as "Senior software engineer". |

## Site header

<a id="pl-header"></a>Folder: `theme/modules/pl-header.module` (used in the global header/footer only, not in the module picker)

Site header: logo from theme settings, menu, optional button, accessible mobile menu.

Placed by default in: `templates/partials/header-alt.html`, `templates/partials/header-landing.html`, `templates/partials/header.html`

| Field | Type | What it does |
|---|---|---|
| Logo (optional) | image | Leave empty to use the logo from the theme settings. Set it only when this header needs a different logo, for example an alternate header for a separate section. |
| Logo width (optional) | number | Display width of the logo in this header. 0 uses the Logo width from the theme settings. Useful when this header has its own, wider logo. |
| Logo link | text | Where the logo goes when clicked. Usually / (the homepage). For a separate section, use its start page, such as /demo. |
| Show menu | on/off | Turn off for landing pages where visitors should only see the logo and the call to action. |
| Menu | menu | Pick the menu to show in the header. Manage menus in Settings > Content > Navigation menus. If empty, your default menu is used. |
| Header button | group | Optional button at the right end of the header, for your main action such as booking a call. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Show button | on/off | Turn off to hide the header button. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Button text | text | Keep it short, two to four words. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Button link | link | Where the button goes. Use #contact to jump to a contact section on the same page. |
| Labels for screen readers and phones | group | Words used by the mobile menu button and assistive technology. Change them if your site is not in English. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Logo link label | text | Read out when the logo has no alt text. Usually your company name. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Menu label | text | Name of the menu for screen readers, for example "Main". |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Mobile menu button text | text | Text on the button that opens the menu on phones. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Mobile close button text | text | Text on the same button while the menu is open. |

## Hero

<a id="pl-hero"></a>Folder: `theme/modules/pl-hero.module`

Hero: author line, eyebrow, H1, supporting text, two actions, proof line. Optional image.

Placed by default in: `sections/hero.html`, `templates/about.html`, `templates/case-study.html`, `templates/contact.html`, `templates/credentials.html`, `templates/landing.html`, `templates/page.html`, `templates/work.html`

| Field | Type | What it does |
|---|---|---|
| Layout | choice | Text only puts the message first. Text with image adds a picture beside the text on large screens. Options: Text only, Text with image. |
| Size | choice | Large suits the homepage. Compact gives inner pages a smaller page title and less space. Options: Large (homepage), Compact (inner pages). |
| Author line | group | Optional line that tells visitors who is behind the site. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Show author line | on/off | Shows a small round photo, name and role above the headline. Turn on for personal or consultant sites. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Photo | image | Small round photo above the headline. Use a square photo, at least 104 x 104 pixels, and put the person's name in the alt text. Shown when "Show author line" is on. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Name | text | The person's full name. Shown when "Show author line" is on. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Role | text | One short line, such as job title and specialty. Shown when "Show author line" is on. |
| Eyebrow | text | Optional short line above the headline, such as a category. Leave empty to hide. |
| Headline | text | The main message of the page. This is the page's only H1 heading. |
| Supporting text | text (multi-line) | One or two sentences under the headline. |
| Main button | group | The most important action, shown as a filled button. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Button text | text | Leave empty to hide this button. Keep it short, two to five words. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Button link | link | Where the button goes. Use #section-id to jump to a section on the same page. |
| Second link | group | An optional second action, shown as an underlined link. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Button text | text | Leave empty to hide this button. Keep it short, two to five words. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Button link | link | Where the button goes. Use #section-id to jump to a section on the same page. |
| Proof line | text | Optional facts that back up the headline, such as ratings or certifications. Shown in small text under a thin line. |
| Image | image | Shown beside the text when the layout is "Text with image". Use a real photo or product image, not a stock photo. |
| Section ID (for links) | text | Optional. A short word without spaces, such as "services". Links to #services then jump to this section. |
| Section style *(Style tab)* | group |  |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Background | choice | Pick a different background from the sections around it so sections stay easy to tell apart. Options: Page background, Alternate background, Dark. |

## Logo strip

<a id="pl-logo-strip"></a>Folder: `theme/modules/pl-logo-strip.module`

Logo strip: real clients or tools only. Empty by default; nothing renders on the live page until a logo exists.

Placed by default in: `templates/about.html`

| Field | Type | What it does |
|---|---|---|
| Heading | text | Optional heading, such as "Clients" or "Tools I use". |
| Logos | list | Starts empty on purpose: add only real clients or tools. The section is hidden on the live page until it has a logo. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Logo | image | Logo file, ideally SVG or a PNG with a transparent background. Alt text: the company or tool name. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Link | link | Optional link to the company or tool website. |
| Show logos in grayscale | on/off | Keeps mixed logo colors calm. Logos show their own colors on hover. |
| Section ID (for links) | text | Optional. A short word without spaces, such as "services". Links to #services then jump to this section. |
| Section style *(Style tab)* | group |  |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Background | choice | Pick a different background from the sections around it so sections stay easy to tell apart. Options: Page background, Alternate background, Dark. |

## Text and media

<a id="pl-media"></a>Folder: `theme/modules/pl-media.module`

Text and media: text beside an image or a click-to-load YouTube/Loom video.

Placed by default in: `templates/about.html`, `templates/case-study.html`, `templates/page.html`

| Field | Type | What it does |
|---|---|---|
| Eyebrow | text | Optional short line above the heading. |
| Heading | text | Main heading of this section. Keep it short. |
| Text | rich text | Main text beside the image or video. |
| Tags | list | Optional small labels under the text, for example the tools you use. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Tag | text | One word or short phrase, such as a tool name. |
| Link | group | Optional link under the text. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Button text | text | Leave empty to hide this button. Keep it short, two to five words. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Button link | link | Where the button goes. Use #section-id to jump to a section on the same page. |
| Media | choice | What sits beside the text. Options: Image, Video (YouTube or Loom), None. |
| Image | image | A real photo or screenshot. Add alt text that describes it. |
| Video link | text | Paste the YouTube or Loom share link. The video loads only when a visitor presses play, which keeps the page fast. |
| Video title | text | Describes the video for the play button and screen readers. |
| Video cover image | image | Optional. Shown before the video plays. YouTube videos use their own thumbnail if empty. |
| Media position | choice | Where the image or video sits on large screens. On phones it always goes below the text. Options: Right of the text, Left of the text. |
| Section ID (for links) | text | Optional. A short word without spaces, such as "services". Links to #services then jump to this section. |
| Section style *(Style tab)* | group |  |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Background | choice | Pick a different background from the sections around it so sections stay easy to tell apart. Options: Page background, Alternate background, Dark. |

## Page settings

<a id="pl-page-settings"></a>Folder: `theme/modules/pl-page-settings.module` (used in the global header/footer only, not in the module picker)

Page settings: no visible output. The base layout reads these values (export_to_template_context) to pick the header and footer for this page.

Placed by default in: `templates/layouts/base.html`

| Field | Type | What it does |
|---|---|---|
| Header and footer | choice | Which header and footer this page uses. Main is your site's usual one. Alternate has its own menu, logo and footer, for a separate section such as a microsite, a campaign or a theme demo. Minimal suits landing pages. Template default uses Main, or Minimal on the Landing page template. Options: Template default, Main header and footer, Alternate header and footer, Minimal (logo and button only). |
| Color scheme | choice | Which colors this page uses. Theme colors are the main Colors in the theme settings. Second and Third colors are extra palettes (theme settings › Second colors, Third colors), for a separate section, a campaign or a different look on some pages. Every color can be changed in the theme settings. Options: Theme colors, Second colors (blue by default), Third colors (warm by default). |

## Service cards

<a id="pl-service-cards"></a>Folder: `theme/modules/pl-service-cards.module`

Service cards: heading, optional intro, 1–4 columns of cards with an optional wide image or icon, optional note below.

Placed by default in: `sections/services.html`, `templates/landing.html`

| Field | Type | What it does |
|---|---|---|
| Heading | text | Main heading of this section. Keep it short. |
| Intro text | rich text | Optional text under the heading. |
| Cards per row | choice | How many cards sit side by side on large screens. Phones always show one per row. Options: 1, 2, 3, 4. |
| Card image style | choice | How card images show. Only cards with an image are affected. Options: Wide image across the top, Small icon above the title. |
| Cards | list | One card per service. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Image (optional) | image | A photo, screenshot or icon for this card. Leave empty for a text-only card. Wide images suit "Wide image"; square SVG or PNG suits "Small icon". |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Title | text | Name of the service. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Lead line | text | One sentence about the result, not the tasks. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ What is included | list | Short lines listing what the service includes. Tip: use the breadcrumb at the top of the sidebar to go back to the card. |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;↳ Item | text | One short line. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Footer text | text | Optional small text at the bottom of the card, such as proof or a related project. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Card link | group | Optional link at the bottom of the card. |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;↳ Link text | text | Leave empty for no link. |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;↳ Link | link | Where the link goes. |
| Text below the cards | rich text | Optional note under the cards, for example how to start if visitors are unsure. |
| Section ID (for links) | text | Optional. A short word without spaces, such as "services". Links to #services then jump to this section. |
| Section style *(Style tab)* | group |  |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Background | choice | Pick a different background from the sections around it so sections stay easy to tell apart. Options: Page background, Alternate background, Dark. |

## Stats row

<a id="pl-stats"></a>Folder: `theme/modules/pl-stats.module`

Stats row: a few real numbers with labels. Optional; not placed on any template by default.

| Field | Type | What it does |
|---|---|---|
| Heading | text | Optional heading above the numbers. |
| Numbers | list | Two to four numbers work best. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Number | text | The figure, such as "98%" or "40+". Use real numbers only. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Label | text | Short description of the number. |
| Section ID (for links) | text | Optional. A short word without spaces, such as "services". Links to #services then jump to this section. |
| Section style *(Style tab)* | group |  |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Background | choice | Pick a different background from the sections around it so sections stay easy to tell apart. Options: Page background, Alternate background, Dark. |

## Steps

<a id="pl-steps"></a>Folder: `theme/modules/pl-steps.module`

Steps: numbered process with an optional icon per step. The numbers come from the list order.

Placed by default in: `sections/process.html`, `templates/about.html`, `templates/landing.html`

| Field | Type | What it does |
|---|---|---|
| Heading | text | Main heading of this section. Keep it short. |
| Intro text | rich text | Optional text under the heading. |
| Steps | list | Steps are numbered automatically in the order shown. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Icon or image (optional) | image | A small square icon or illustration shown above the step, about 48 x 48 pixels. Leave empty to show only the line and number. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Step title | text | One or two words. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Description | text (multi-line) | One short sentence. |
| Section ID (for links) | text | Optional. A short word without spaces, such as "services". Links to #services then jump to this section. |
| Section style *(Style tab)* | group |  |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Background | choice | Pick a different background from the sections around it so sections stay easy to tell apart. Options: Page background, Alternate background, Dark. |

## Testimonials

<a id="pl-testimonials"></a>Folder: `theme/modules/pl-testimonials.module`

Testimonials: real quotes only. Empty by default; nothing renders on the live page until a quote exists.

Placed by default in: `templates/landing.html`

| Field | Type | What it does |
|---|---|---|
| Heading | text | Main heading of this section. Keep it short. |
| Testimonials | list | Starts empty on purpose: add only real testimonials. The section is hidden on the live page until it has one. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Quote | text (multi-line) | The client's words, unedited apart from length. Only use real testimonials you have permission to publish. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Name | text | Full name of the person quoted. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Role | text | Optional job title. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Company | text | Optional company name. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Photo | image | Optional square photo of the person, at least 96 x 96 pixels. |
| Section ID (for links) | text | Optional. A short word without spaces, such as "services". Links to #services then jump to this section. |
| Section style *(Style tab)* | group |  |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Background | choice | Pick a different background from the sections around it so sections stay easy to tell apart. Options: Page background, Alternate background, Dark. |

## Work list

<a id="pl-work-list"></a>Folder: `theme/modules/pl-work-list.module`

Work list: filterable portfolio rows. Filter buttons come from the categories used.

Placed by default in: `sections/work.html`, `templates/work.html`

| Field | Type | What it does |
|---|---|---|
| Heading | text | Main heading of this section. Keep it short. |
| Intro text | rich text | Optional text under the heading. |
| Filter | group | Filter buttons above the list. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Show filter buttons | on/off | Adds buttons that filter the list by category. Buttons are built from the categories you use below. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ "All" button text | text | Text on the button that shows every item. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Filter name for screen readers | text | Describes the filter buttons to screen reader users. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Result count text | text | Read out by screen readers after filtering. [count] is replaced by the number shown. |
| Items | list | One entry per project. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Title | text | Name of the project or product. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Result | text (multi-line) | What changed for the client. Lead with the result. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Category | text | Used for the filter buttons. Items with the same category are grouped under one button. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Kind | text | Optional, such as "Client project", "Product" or "Open source". |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Status | choice | Shown with a colored dot. Pick Custom to write your own. Options: Delivered, Building, Planned, Custom. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Custom status text | text | Your own status label. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Custom status color | choice | Which status color the custom label uses. Options: Done color, In progress color, Neutral color. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Tools used | text | Optional, such as "HubSpot · Salesforce". |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Link | link | Optional. Usually the case study page. The whole row becomes a link. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Thumbnail | image | Optional small image shown beside the item on large screens. |
| Status labels | group | Words shown for each status. Change them to match your wording or language. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Delivered | text | Label for the Delivered status. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Building | text | Label for the Building status. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Planned | text | Label for the Planned status. |
| Number of items to show | number | 0 shows every item. Use a number to show only the first items, for example on the homepage. |
| "See all" link | group | Optional link under the list, for example to the full work page. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Button text | text | Leave empty to hide this button. Keep it short, two to five words. |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Button link | link | Where the button goes. Use #section-id to jump to a section on the same page. |
| Section ID (for links) | text | Optional. A short word without spaces, such as "services". Links to #services then jump to this section. |
| Section style *(Style tab)* | group |  |
| &nbsp;&nbsp;&nbsp;&nbsp;↳ Background | choice | Pick a different background from the sections around it so sections stay easy to tell apart. Options: Page background, Alternate background, Dark. |
