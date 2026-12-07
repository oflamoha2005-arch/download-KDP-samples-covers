# Chrome Web Store Listing — KDP Samples Exporter

> Last Updated: 2026-12-07

## Store Listing

**Extension Name** [REQUIRED]
KDP Samples Exporter

**Short Description** [REQUIRED]
Export Amazon book preview pages as a merged PDF or PNG ZIP, and download high-resolution book covers in one click.

**Detailed Description** [REQUIRED]
KDP Samples Exporter lets authors, designers, and researchers save Amazon book preview samples and high-resolution book covers directly to their computer in seconds.

Key Features
Export inside book preview pages ("Read Sample") into a single, clean PDF document or a ZIP archive of individual PNG images.
Auto-load all preview pages with smooth automatic scrolling so no pages are missed.
Choose a custom page range (e.g., pages 1 to 15) or export the entire available sample.
Download full-resolution front and back book covers from any Amazon book product page without ads or unrelated images.
Bulk-download all book covers from Amazon search results pages into an organized ZIP file named after your search keyword.
Move, minimize, or hide the floating toolbar anywhere on the screen, or control everything directly from the extension popup.

How to Use
1. Open any book page or search results page on Amazon.
2. To export sample pages, click "Read sample" on the book, click "Load All" to load every page, then click "Sample PDF" or "Sample PNG".
3. To save a book's cover, click "Covers" on the book page.
4. To save covers from search results, click "Download All Covers (ZIP)" in the search toolbar or extension popup.

Privacy & Security
All files are created locally on your device and saved straight to your Downloads folder. No personal data, browsing history, or account information is ever collected or sent to external servers.

Support
For questions or bug reports, visit our GitHub repository or email oflamoha2005@gmail.com.

**Category** [REQUIRED]
Productivity

**Single Purpose** [REQUIRED]
Exports Amazon book preview samples and high-resolution book covers locally into PDF or ZIP files.

**Primary Language** [REQUIRED]
English

---

## Graphics & Assets

| Asset | Dimensions | Status | Filename |
|-------|-----------|--------|----------|
| Store Icon [REQUIRED] | 128×128 PNG | ✅ Ready | `icons/icon128.png` |
| Screenshot 1 [REQUIRED] | 1280×800 or 640×400 | ⬜ Not created | |
| Screenshot 2 [RECOMMENDED] | 1280×800 or 640×400 | ⬜ Not created | |
| Screenshot 3 [RECOMMENDED] | 1280×800 or 640×400 | ⬜ Not created | |
| Small Promo Tile [RECOMMENDED] | 440×280 | ⬜ Not created | |

### Screenshot Notes
- **Screenshot 1:** Show the extension popup open on an Amazon book page with "Read Sample" active and the floating export toolbar visible.
- **Screenshot 2:** Show the bulk search covers toolbar on an Amazon search results page (e.g., searching a book niche).
- **Screenshot 3:** Show a generated PDF or ZIP file downloaded cleanly into Chrome's Downloads.

---

## Permissions Justification

| Permission | Type | Justification |
|------------|------|---------------|
| `activeTab` | permissions | Allows the extension popup to inspect the currently open Amazon tab when the user clicks the extension icon, detect whether a book preview or search page is open, and trigger exports. |
| `scripting` | permissions | Used when the user clicks an export button in the popup to check page counts and trigger the export or auto-scroll action inside the active Amazon tab and its book reader frame. |
| `downloads` | permissions | Required to save the generated PDF or ZIP files directly into the user's Downloads folder reliably, even when initiated from inside the embedded book reader frame. |
| `https://*.amazon.com/*` (and regional Amazon domains `.co.uk`, `.ca`, `.de`, `.fr`, `.es`, `.it`, `.co.jp`) | host_permissions | Needed to detect book covers on Amazon product pages, collect book covers on Amazon search results pages, and display the floating export toolbar when the user opens a book preview. |
| `https://read.amazon.com/*` | host_permissions | Needed to access the embedded Amazon Kindle preview reader frame where the sample book pages are displayed so the user can auto-scroll and export those pages. |
| `https://*.cloudfront.net/*`, `https://*.images-amazon.com/*`, `https://*.media-amazon.com/*`, `https://*.ssl-images-amazon.com/*`, `https://images-na.ssl-images-amazon.com/*` | host_permissions | Amazon hosts book cover images and sample page images on these CDN domains. Access is required so the background worker can fetch the high-resolution cover/page images for packaging into the user's local PDF or ZIP file. |

---

## Privacy & Data Use

### Data Collection

**Does the extension collect user data?** No

### Data Use Certification
- [x] Data is NOT sold to third parties
- [x] Data is NOT used for purposes unrelated to the extension's core functionality
- [x] Data is NOT used for creditworthiness or lending purposes

---

## Privacy Policy

**Privacy Policy URL** [REQUIRED]
https://github.com/oflamoha2005-arch/download-KDP-samples-covers/blob/main/PRIVACY_POLICY.md

---

## Distribution

**Visibility**: Public
**Regions**: All regions

## Developer Info

**Publisher Name** [REQUIRED]
oufella mohamed

**Contact Email** [REQUIRED]
oflamoha2005@gmail.com

**Support URL / Email** [RECOMMENDED]
https://github.com/oflamoha2005-arch/download-KDP-samples-covers/issues

**Homepage URL** [RECOMMENDED]
https://github.com/oflamoha2005-arch/download-KDP-samples-covers

---

## Version History

| Version | Date | Changes | Status |
|---------|------|---------|--------|
| 7.3.0 | 2026-10-31 | Added Bulk Search Results Covers Downloader with auto-scroll; strict ad-filtering for covers; native `chrome.downloads` export. | Draft |

---

## Review Notes

### Known Issues / Limitations
- Only exports sample pages that are already available in Amazon's public "Read Sample" preview and high-resolution covers displayed on Amazon product/search pages.
- Note on trademark: Ensure store screenshots and description make clear this is an independent tool for Amazon KDP authors/researchers and not an official Amazon product.
