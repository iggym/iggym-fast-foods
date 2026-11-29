# iggym-fast-foods: recovered from live

Baseline recovered by `switchboard` task T-0049 (Sat 2026-11-28 CT) because no repository on GitHub (iggym, jobsiggy; all branches) or on the box matched what this site serves.

- **Live URL:** https://iggym-fast-foods.pages.dev (iggy.mw Cloudflare account, pages)
- **Method:** public files only, fetched with `wget --mirror` plus a fetch of files the pages reference (JSON, JS, CSS, images, articles). No logins, no tokens, no auth bypass.
- **Skipped on purpose:** paid, unlock, download, thanks and API paths (`/p/`, `/u/`, `/unlock*`, `/plus`, `/api/`, `/download*`, `/thanks*`, `/key/`) were never fetched.
- **Files:** 4 (listed by `git ls-files`). `.html` names were saved with the `.html` extension, which Cloudflare Pages serves at the extensionless URL too.
- **Not included:** server code. Any Pages Functions (`functions/`) or Worker the live site uses are not public and are not in this repo. Build tooling is not included either.
- **Headers:** `_headers` was rebuilt from the headers the live site returned (CSP, frame, referrer, permissions). It is a reconstruction, not the original file.
- **Closest GitHub match (byte compare of the live files):** iggym/fast-foods (2/3 files).
- **Contact details** (emails, social links) in the files are exactly what the live site already shows. Nothing was added.

Branch `t0039-pulse` adds only the iggym-pulse tag (and the CSP allowance where the site has one). Merge it only after Iggy says so.
