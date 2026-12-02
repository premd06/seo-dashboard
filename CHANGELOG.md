# changelog

## 1.0.0 — 2026-10-20

First build. The python collector pulls PageSpeed scores and Core Web Vitals for davehomes.ca (mobile + desktop) and audits the live site for the SEO basics, then saves it all to sqlite with a timestamp. The express api serves that data and the react dashboard shows the score cards, the vitals, the checklist, and the scores over time.
