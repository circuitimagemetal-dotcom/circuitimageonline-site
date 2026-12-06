# Circuit Image MFG — static site

A clean static copy of [www.circuitimageonline.com.sg](https://www.circuitimageonline.com.sg), converted from the old Joomla 1.5 site on Vodien shared hosting. There is no PHP and no server-side session. Pages, CSS, and images keep the original look.

## Pages

| Page | New path | Old Joomla URL |
|------|----------|----------------|
| Home | `/` or `/index.html` | `/`, also article id=54 |
| About us | `/about/` | `/index.php?option=com_content&view=article&id=56&Itemid=27` |
| Products | `/products/` | `/index.php?option=com_content&view=article&id=57&Itemid=48` |
| Services | `/services/` | `/index.php?option=com_content&view=article&id=58&Itemid=49` |
| Capabilities | `/capabilities/` | `/index.php?option=com_content&view=article&id=59&Itemid=2` |
| Contact us | `/contact/` | `/index.php?option=com_content&view=article&id=61&Itemid=41` (id=60 is an older contact article; also mapped here) |

A `404.html` maps leftover `index.php?…&id=N` query strings to the new paths (this works on GitHub Pages because unknown paths, including `/index.php`, are served as the 404 page and keep the query string). `_redirects` provides the same mappings for Cloudflare Pages / Netlify-style hosts.

## Preview locally

```bash
cd circuitimage-site   # this directory
python3 -m http.server 8080
# open http://127.0.0.1:8080/
```

## Deploy

This repo is ready for **GitHub Pages** (custom domain) or **Cloudflare Pages**.

1. Create a GitHub repository and push this project (the site files are at the repository root).
2. **GitHub Pages:** Settings → Pages → Deploy from the default branch, root `/`. The `CNAME` file is already set to `www.circuitimageonline.com.sg`. In DNS, point `www` as a CNAME to `<user>.github.io` (or use the GitHub/Cloudflare instructions shown in the Pages UI). Apex (`circuitimageonline.com.sg`) usually needs A/ALIAS records or a Cloudflare CNAME flatten.
3. **Cloudflare Pages:** connect the same repo, build command empty, output directory `/`. The `CNAME` and `_redirects` files apply. You can also proxy the GitHub Pages site through Cloudflare and set the domain there.
4. After DNS has switched and you have confirmed the new site, the Vodien/PHP hosting can be cancelled.

Do not publish Joomla `/administrator/` or any `configuration.php` from the old host.

## What was cleaned up

- Removed injected / leftover SEO footer links (hidden and visible) to `breakdiamond.com`, `thietkeweb.tel`, and `e-commerce.com.sg`. The copyright line is unchanged: ©2010 CIRCUIT IMAGE MFG PTE LTD.
- Replaced Joomla email-cloaking JavaScript with ordinary `mailto:` links.
- Replaced `index.php?option=com_content…` menu links with pretty directory paths.
- Dropped Joomla session cookies, MooTools, and `caption.js` (not needed for these pages).
- Fixed banner arrow `<img src="/">` paths so the slideshow controls use the real arrow GIFs (the original markup pointed at the site root and showed broken images; the CSS sprite `images/stories/lr.png` is still used for the thumbnail dots).

## Dynamic features on the old site (not migrated)

- **No contact form.** Contact is addresses, phone/fax, and mailto links only. If a form is wanted later, a service such as Formspree or Cloudflare Forms can post to email without bringing back PHP.
- **Joomla search** (`/index.php?option=com_search`) existed but was not linked from the public menu. Not copied (it needs a backend). A static site can later use a client-side search if needed.
- **Login / registered area** (`/index.php?option=com_user`) existed but was not in the public menu. Not copied. There is no private content on the public pages.
- **Frontpage blog listing** (`/index.php?option=com_content&view=frontpage`) listed Home, Contact, and another unfinished article with pagination. The public “HOME” menu item is the custom homepage, which is what this copy reproduces.

## Notes about the original content

- Product and Services browser titles on the live Joomla site were “Weblinks” and “Newsfeeds” (leftover menu metadata). This copy uses “Products” and “Services”.
- Original typographical quirks were left in the body copy (for example “Capabalities” in a heading, “Jewelery”, “anaylsis”, “Home articale” in old metadata).
- The services photo filename is `images/stories/hk custom .jpg` (spaces preserved).
- Article IDs 1–53, 55, 62, and 64–120 returned 404. There was no sitemap. `robots.txt` on the old host disallowed `/images/` and `/templates/` (not copied).
- A leftover unfinished article (old Joomla id=63) and quality-standard certification wording were removed from the public site. Old links to that article now go to the homepage.

## License / credit

Page content and images belong to Circuit Image MFG Pte Ltd. The visual template is an old Artisteer / BreakDiamond Joomla template; third-party credit links were removed because they were mixed with injected SEO spam.
