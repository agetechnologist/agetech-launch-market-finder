# AgeTech Launch Market Finder

Which US counties fit your AgeTech company best? Answer a few questions and see how every US county scores, from 0 to 100.

Data: Urban Institute, Metrics Data for the AARP-Urban Institute Aging Opportunity Dashboard (ODC-BY 1.0); U.S. Census Bureau population estimates, Gazetteer, centers of population, County Business Patterns and county boundaries; CMS Medicare Advantage and nursing home files; USDA ERS Rural-Urban Continuum Codes. Data as of November 2026.

## Files

- `index.html`, `config.js`, `calcs.js`, `views.js` and `dash-runtime.js` are the page. Edit them directly; there is no separate build step for the page.
- Whenever you change one of those four `.js` files, raise the number after `?v=` on all four script tags in `index.html` (for example `views.js?v=8` to `views.js?v=9`). Browsers keep each file for about ten minutes, and the number makes a returning visitor's browser fetch the scripts that match the page instead of pairing a new page with an old script.
- `vendor/d3.min.js` is the d3 charting library, version 7.9.0, copied unchanged from the official npm package (`d3@7.9.0`, `dist/d3.min.js`). Its license is in `vendor/d3.LICENSE`. To update d3, replace this file with the same file from a newer release.
- `data/` holds the files the page loads.
- `tools/build_explorer_data.py` rebuilds everything in `data/` from the raw Census, CMS, USDA and Urban Institute files listed at the top of the script. Each data file also carries a copy of this script in its metadata.

## Security policy

`index.html` starts with a Content-Security-Policy tag. The browser runs scripts only from this site, and blocks inline scripts. No script loads from another site: d3 is served from `vendor/`. If you add anything that loads from another site (analytics, an embed, other fonts), add its address to that tag, or the browser will block it. Blocked items show up in the browser console as lines starting with "Refused to".
