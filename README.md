# bishopartsneighborhood.org

Website for the Bishop Arts Neighborhood Association (BANA), a 501(c)(3) in Dallas, Texas.

- Hosted free on GitHub Pages; the domain is registered and managed in Cloudflare.
- `index.html` is the home page; `recaps/` holds one page per meeting; `bylaws.html` is the bylaws.
- To add an event, edit the `BANA_EVENTS` list near the bottom of `index.html`.
- To add a meeting recap, copy a file in `recaps/`, edit it, and add a row to the "Past meeting recaps" list in `index.html` (newest first).
  - In the new file's `<head>`, change the title, description, `og:title`, `og:description`, `og:url` and `<link rel="canonical">` so they describe the new page. The last two must be the new page's own address (for example `https://bishopartsneighborhood.org/recaps/2027-01-06.html`). A copied canonical tag tells Google the new page is a duplicate of the old one, and it won't show up in search.
  - Add the new page's address to `sitemap.xml`.
- Every page loads Google Analytics (measurement ID `G-0XEJBXW4G9`) just after `<meta charset>`. A copied recap keeps it; any brand-new page needs the same block.
- `robots.txt` and `sitemap.xml` tell search engines what to read; `404.html` is shown for any address that doesn't exist (its links start with `/` so they work from any folder).

Questions: hello@bishopartsneighborhood.org
