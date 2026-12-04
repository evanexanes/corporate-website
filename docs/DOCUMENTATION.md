# Corporate Website: documentation

This repository is a static export of a WordPress practice site, hosted on GitHub Pages at
<https://evanexanes.github.io/corporate-website/>. It holds generated HTML, CSS and JavaScript only: there is no
PHP, database or `wp-config.php`. See the [README](../README.md) for the overview and licence.

## Stack

| Part | Tool |
|---|---|
| CMS | WordPress |
| Page builder | Elementor |
| Theme | OceanWP |
| Forms | Contact Form 7, sent through Web3Forms in this copy |

## Theme and plugins in the export

- Theme: `oceanwp`
- Plugin folders under `wp-content/plugins/`: `all-in-one-wp-migration`, `contact-form-7`, `elementor`, `ocean-extra`, `pro-elements`, `simply-static`

These are third-party WordPress files under their own GPL licences and are not edited by hand.

## Pages

Every page below opens with a documentation header: program name, description, author and a
history table. 4 pages.

| File | Page title |
|---|---|
| `about/index.html` | About us \| Website Services |
| `contact/index.html` | Contact \| Website Services |
| `index.html` | Web design and SEO \| Website Services |
| `services/index.html` | Services \| Website Services |

## Changing the site

1. Edit the page in WordPress.
2. Export the site again with Simply Static and replace the generated files.
3. A re-export overwrites the pages and removes their headers. Put the header back and add a history
   row with the date, a description of 32 characters or fewer, and `EPPE`.

## Images

The pictures under `wp-content/uploads/` are WebP files named after the original, for example `team3.jpeg.webp`, and every page points at them. This cut the uploaded images from 14.7 MB to 8.7 MB and the pictures on the home page from about 878 KiB to about 390 KiB. Seven images stayed as they were because WebP was not clearly smaller. Files inside `wp-content/plugins/` and the theme are third-party and were left as they were. A re-export from WordPress brings the original PNG and JPEG files back, so convert them again after exporting.

## The `before/` folder

A frozen copy of the site as it was on 4 December 2026, before the speed, mobile and search fixes, with its links pointing inside the copy. It is the "before" in a before-and-after comparison and is not edited. Personal details were removed from the site before the copy was made.

## Change history

| Date | Description | Programmer name |
|---|---|---|
| 09/28/2026 | Initial Implementation | EPPE |
| 11/10/2026 | Added file headers and docs | EPPE |
| 11/10/2026 | Converted images to WebP | EPPE |
| 12/04/2026 | Removed phone and address | EPPE |
| 12/04/2026 | Added frozen before copy | EPPE |
| 12/04/2026 | Speed, mobile and search fixes | EPPE |
| 12/04/2026 | Updated Lighthouse numbers | EPPE |
| 12/04/2026 | Practice site content clean-up | EPPE |
| 12/04/2026 | Updated Lighthouse numbers | EPPE |
| 12/04/2026 | Corrected the page list | EPPE |
