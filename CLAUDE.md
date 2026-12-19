# Third Age Technology website: notes for future edits

This repository is the live website at https://thirdage.tech, published by GitHub Pages from the `main` branch, root folder. Anything pushed to `main` is live about a minute later, so check changes before pushing.

The owner is Jordan Dooms, founder of Third Age Technology. He isn't a developer: explain changes in plain language, and show screenshots before publishing anything bigger than a small text fix.

## The business

- **What it does:** in-home technology help for adults 55+ in Richmond, VA: phones, tablets, computers, Wi-Fi, TVs, smart home, scam protection, video calls with family.
- **Individuals and families:** in-home visits, $100 for the first hour (also the visit minimum) and $50 for each additional hour. Shown in the white card on the left of the `#communities` section, which the nav calls "Pricing".
- **Service area (owner confirmed December 19, 2026):** Richmond, Henrico (including Glen Allen and Short Pump), Chesterfield (including Midlothian and Chester) and Hanover (including Mechanicsville). The hero says "Serving Richmond, Henrico, Chesterfield and Hanover"; the contact section, the "What areas do you serve?" FAQ and the senior tech support page give the full list. Keep `areaServed` in both pages' JSON-LD in step. The owner chose not to show days or hours on the page. The JSON-LD carries `areaServed` and its hours (Monday to Saturday, 8:30 AM to 7 PM) in `openingHoursSpecification`.
- **Payment:** cash, check or card, at the end of the visit. Most visits take about an hour. Quick questions by phone between visits are welcome.
- **Promises the owner confirmed (December 2026), shown in `#promise`, `#family` and `#faq`:** loved ones (family, friends or caregivers) can book and pay for a visit and can call in during it; the owner never writes down or keeps clients' passwords and helps them store passwords safely; the owner only works on devices and accounts with the client there and with their OK; the owner never asks for gift cards, crypto, wire transfers or remote access; the owner helps people get back into accounts when they've forgotten a password. A follow-up email after each visit covers what was gone over, and with the client's OK it can also go to the family member who booked (confirmed December 2026). The owner does not promise that a fix is permanent or always possible, so avoid wording like "help that sticks" or "we fix anything". The services section uses `.svc-card` cards with green icons, styled to match How it works. The trust strip (`#trust`) states facts the owner confirmed in December 2026: lifelong Richmond-area resident, Virginia State Police background check, CompTIA A+ and Security+, years of tech experience (no number given, so don't add one), "old-school" customer service. The owner comes to clients, so never say "bring" a device. **Recommendations page** (`recommendations.html`, served at /recommendations): the owner's own product picks, one `.rec-card` per pick, grouped by topic. Only list products the owner actually recommends, in the owner's reasons (December 2026: iPhone for Apple's security and simple, easy-to-use screens; Dashlane for ease of use, easy pricing and years without problems; Microsoft Defender, built into Windows, because it's free and works great. The owner does not recommend third-party antivirus because of sales tactics, price and usability). No prices. Don't say "we don't get paid for these" or add affiliate links unless the owner confirms it. Update the "Updated" month when picks change. The page copies the head styles, scam bar, header, menus and footer from `index.html`, with links written as `/#section`: when the menus, scam bar, footer or shared CSS change, update both files. The desktop menu leaves out "How it works" so it fits on one line; the phone menu lists every section. Add new pages to `sitemap.xml`. Don't add new promises or FAQ facts without asking the owner first.
- **Booking:** call, text or email. There is no online booking, and the Google Business Profile has "online appointments" turned off.
- **Senior living communities:** monthly on-site packages. 16 hours a month for $1,000, 32 hours a month for $1,800 ("save $200 a month"), and larger packages by conversation ("Let's talk").
- **Phone:** (804) 921-6853 (`tel:8049216853`).
- **Email:** the address in the contact section of `index.html`. Keep the visible text and the `mailto:` link in sync.
- **Credentials:** six years in technology, CompTIA A+ and Security+, background checked by Virginia State Police, member of the Richmond Senior Network.
- **Tagline:** "Technology support at your pace." The footer uses the same line. Since December 19, 2026 the homepage H1 reads "Tech support for seniors, at your pace." so the headline carries the search phrase people use.
- **Search phrases (December 2026):** the owner wants to show up for "senior tech support" and "tech support for seniors". The homepage title, meta description, H1, Meet Jordan text and JSON-LD use them, and **`senior-tech-support-richmond.html`** (served at /senior-tech-support-richmond, linked from the services intro) is a landing page for them. It copies the head styles, scam bar, header, menus and footer from `index.html` like the recommendations page does, so update it too when those change. It only repeats facts confirmed elsewhere in this file. Use the phrases naturally; don't stuff them in.
- **Facebook:** the footer on both pages links to the business page, https://www.facebook.com/profile.php?id=61596954100371 ("Follow us on Facebook", opens in a new tab). If the page gets a custom username, update the link in both files.

## Files

| File | Purpose |
|---|---|
| `index.html` | The homepage: one page with inline styles plus a small `<style>` block for mobile breakpoints. |
| `recommendations.html` | The owner's product picks, at /recommendations. |
| `senior-tech-support-richmond.html` | Landing page for "senior tech support" searches, at /senior-tech-support-richmond. |
| `images/` | Logo, hero photo (`jordan-helping-seniors-laptop.jpg`), headshot (`jordan-dooms.jpg`), social share image (1200x630), icons. |
| `favicon.ico` | Browser tab icon, made from the tree mark in the logo. |
| `CNAME` | Contains `thirdage.tech`. **Don't delete it**, or the custom domain breaks. |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are. Keep it. |
| `robots.txt`, `sitemap.xml` | For search engines. Update `<lastmod>` in `sitemap.xml` when content changes; add a `<url>` if a page is added. |

## Design

- **Font:** Atkinson Hyperlegible (Google Fonts), 400 and 700. Chosen for readability by older adults.
- **Body text size:** 20px on desktop and 18px on phones. Don't shrink it.
- **Greens:** primary `#2D6A1F`, dark `#1F4D16`, darkest `#163C0F` (footer), light accent text on green `#C9E7B8` / `#E3F1DA`.
- **Neutrals:** text `#1B1F1D`, muted text `#4A544C` / `#3D4A40`, pale backgrounds `#EFF1E8` / `#F3F5F0`, borders `#E2E6DE`.
- **Shapes:** buttons are pill-shaped (`border-radius: 999px`); cards use 14–20px rounded corners.
- **Width and sections:** content is capped at 1200px. Sections in order: scam alert bar, header, hero, `#trust` (trust strip), `#services`, `#how`, `#communities` (nav: "Pricing"), `#family` ("Helping a loved one?"), `#about`, `#promise` (privacy promise), `#scams`, `#faq`, `#contact`, footer. The order follows a visitor's path: who we are, why trust us, what we help with, how it works, price, booking for a loved one, meet Jordan, promises, then reference material (scam alerts, FAQ) and contact. The top scam bar links straight to `#scams`, so it doesn't need to sit high on the page. Section backgrounds alternate; keep two same-colored sections from touching. At 1100px and below (when JavaScript runs) the header shows a green "Menu" button instead of the links and "Book a visit"; it opens the `#mobile-menu` drop-down with every section link plus "Book a visit" and "Call or text". Keep the word "Menu" beside the icon (older visitors may not know the three-line icon), and add any new section to both the header nav and `#mobile-menu`. Without JavaScript the old behavior remains: links hide at 900px and 800px and "Book a visit" stays.
- **Phone layout:** at 700px and below, the header shows only the logo and the "Menu" button, grids go to one column and headings shrink. At 380px and below, the logo, button and heading shrink further.
- **Tap targets:** keep every link and button at least 44px tall.
- **Scam alerts:** a still yellow `.scam-bar` above the header (the whole bar is one link to `#scams`) shows one short headline, and the `#scams` section after `#services` (also in the nav as "Scam alerts") has three `.scam-card`s, each with a tag ("Holiday warning", "New this week", "Always true"), a plain description and a green "What to do" box, then a "Call or text us" box and a line pointing to ReportFraud.ftc.gov and the National Elder Fraud Hotline (1-833-372-8311). It does not update itself: the owner asks every week or two, and the bar headline, the cards and the "Updated <month year>" line are rewritten together from the latest FTC (consumer.ftc.gov/consumer-alerts), FBI/IC3 or local police warnings. Only use real, current, sourced warnings. It replaced a scrolling ticker in December 2026 because moving text is hard for older readers to follow; keep it still. First published December 18, 2026 with: holiday grandparent scams with AI voice cloning, fake FTC "mail cash in a box" calls, and the payment red flags.
- **Scroll animations:** a script at the end of `index.html` tags elements with `data-reveal` (`up`, `left`, `right`, `zoom` or `pop`) by CSS selector, and an IntersectionObserver adds `.in` when they come into view. A new section won't animate unless you add a `tag(...)` line for it. If you restructure a section, check its selectors still match. Animations are turned off for visitors with "reduce motion" set, and content is never hidden if the script doesn't run. Keep the motion subtle.

## Search, sharing and structured data

The `<head>` holds the title, meta description, canonical URL, Open Graph and Twitter tags (used for text-message and social previews), and a schema.org `LocalBusiness` JSON-LD block. Keep the facts in these in sync with the visible page: phone, prices, services, credentials. Keep the title to about 60 characters and the meta description to about 155, or Google cuts them off. `sameAs` links to the Google Business Profile.

## Checks before pushing

1. Make sure no file still has unfilled placeholders like `{{...}}`.
2. Open the page at 320px, 390px and 1440px wide. There should be no sideways scrolling, and all images should load (the headshot uses `loading="lazy"`, so scroll before checking it).
3. If you change the JSON-LD block, make sure it still parses as JSON.
4. Write commit messages in plain language, for example "Update community package prices".

## Domain, DNS and email (as set up in December 2026)

- **thirdage.tech** is registered at Porkbun in the `thirdagetech` account, with Porkbun nameservers. The A records point to GitHub Pages (185.199.108–111.153) and `www` is a CNAME to `thirdagetech.github.io`. The domain is verified in the GitHub account's Pages settings, and Enforce HTTPS is on.
- **Email for thirdage.tech** runs on Microsoft 365. Never delete the MX, SPF/DKIM/DMARC, autodiscover or Microsoft CNAME records. DMARC is currently `p=none`; the plan is to tighten it to `quarantine` and then `reject`, with the owner's OK.
- **DNSSEC is on** (Porkbun DNSSEC; DS record keyTag 2371, algorithm 13). **Before ever moving thirdage.tech's DNS or nameservers away from Porkbun, turn DNSSEC off first and wait at least a day**, or the website and email can stop working.
- **A leftover `*` wildcard CNAME** points to `pixie.porkbun.com` (Porkbun parking). It's harmless, and the owner was told he can remove it.
- **thirdagetechnology.net**, the old domain, is registered at **Cloudflare** with Cloudflare DNS and expires 2027-09-29. `www` serves the old site from Cloudflare Pages (`thirdagetechnology.pages.dev`); the bare domain still points at Squarespace, which has no site for it. Its email was Google Workspace and is no longer used; the plan is Cloudflare Email Routing to forward everything to the thirdage.tech address. The Cloudflare account was locked by 2FA in December 2026 (support case 02486494). The plan is a permanent (301) redirect of the whole domain to `https://thirdage.tech`, set up in Cloudflare. Ask the owner whether that's done yet.

## History

The site was first designed on a Claude design canvas titled "What residents get" (the "Homepage" artboard). **That canvas is now out of date**: it has a photo placeholder and the old phone header. This repository is the source of truth, so edit here, not the canvas.
