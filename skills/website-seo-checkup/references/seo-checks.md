# SEO checks

Rank each finding High, Medium or Low. Within a level, list pages with more traffic first (from `traffic_by_page_type`).

| Check | Issue when | Level |
| --- | --- | --- |
| Page title | Empty | High |
| Page title | Same as another page's title | High |
| Page title | Longer than 60 characters, or shorter than 20 | Medium |
| Meta description | Empty | High |
| Meta description | Longer than 160 characters, or shorter than 70 | Medium |
| H1 | `h1Count` is 0 | Medium |
| H1 | `h1Count` is more than 1 | Low |
| Unfilled variable | `title` or `description` still contains a template variable (a name between double curly braces) | High: the variable has no value; fix its source (for example the company name in the CRM), not the page |
| Robots file | Missing, or disallows `/` for all user agents | High |
| Sitemap | Missing, or the robots file does not declare it | Medium |
| Redirect | A `fetchError` starts with "redirected to another domain" | High: report it as a problem in itself |
| Google Search Console | Not connected | Medium |
| Google Business Profile | Not connected, or NAP (name, address, phone) does not match | Medium |

Lengths are counted on the rendered `title` / `description`, the text visitors see.
