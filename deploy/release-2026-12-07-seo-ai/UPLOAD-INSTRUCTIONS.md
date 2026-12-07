# Release 2026-12-07: SEO and AI answers (customer website only)

## What changes on the site

- **Service page headings** now name the city, for example "Men's Haircut in Pinellas Park".
- **Sitemap dates** for the 8 service pages are updated, so Google and Bing recheck them.
- **Google Maps link in the structured data.** The site's hidden business data now points at the exact Google Maps listing for the shop. This tells Google, Bing and AI tools which "Ali's Barbershop" the website belongs to (there are others in New York, Phoenix and Texas).
- **Holiday hours, ready but empty.** The site can show holiday hours and include them in its business data. No holidays are set, so nothing changes on screen until one is added.

Nothing else changes. Booking, prices, hours and Google Ads tracking stay the same.

| Part | In this release? |
| --- | --- |
| Customer website (`alisbarbershop.com`) | **Yes**, `customer-website.zip` |
| Dashboard | No |
| Laravel API / database | No |

## Before you start

1. **Back up the live site.** In hPanel go to **Websites → Manage → Files → File Manager**, open `public_html`, and download `index.html` and `.htaccess` at minimum.
2. **Check the download** (optional). In PowerShell, from the download folder:
   ```powershell
   Get-FileHash .\customer-website.zip -Algorithm SHA256
   ```
   It should match `SHA256SUMS.txt`.

## Deploy

1. In **File Manager**, open `public_html`.
2. **Upload** `customer-website.zip` into `public_html`.
3. Right-click the zip → **Extract** → extract into `public_html` itself (not a new folder), and allow **overwrite**. You should then see `index.html`, `services/`, `faq/` and the others directly in `public_html`.
   - Don't delete old files in `public_html/assets/`.
4. If you had added custom lines to the live `.htaccess`, put them back near the top of the new one.
5. **Delete** `customer-website.zip` from `public_html`.
6. **Purge the cache:** **Websites → Manage → Performance → CDN → Purge all**, and LiteSpeed Cache too if it's on.

The site stays up the whole time.

## Check it worked

- Open https://alisbarbershop.com/services/mens-haircut-pinellas-park/. The big heading should read **MEN'S HAIRCUT IN PINELLAS PARK**.
- Book a test appointment as usual if you want to double-check booking. Nothing in booking changed.

## After deploying

In Bing Webmaster Tools and Google Search Console, resubmit `https://alisbarbershop.com/sitemap.xml`.
